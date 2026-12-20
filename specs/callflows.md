# mushin call flows

How a request moves through the code. Names are real functions and modules (`mushin/...`).

## 0. Entry points

```
mushin <cmd>  ─► interfaces/cli.py main() ─► commands/<plugin>.py ─► core.harness(args) ─► Harness(Config.load(--set ...))
mushin chat   ─► interfaces/chat  (LLM intent router → handlers)  ─┐
mushin web    ─► interfaces/web.py (127.0.0.1) → WebChat → ChatSession ┤
mushin mcp    ─► interfaces/mcpserver.py (MCP tools)               ├─► StagedBuild / Harness / RunStore
mushin agents serve ─► multiagent/a2a_server.py (A2A)             ─┘
launchd ─► mushin daemon run ─► triggers.build_daemon() ─► Daemon.run_forever()      (see §4)
```

`Harness.__init__` wires everything once:

```
Config.load()            defaults < ~/.mushin/config.yaml < automation mushin.yaml < --set; models.default from RAM
models.from_config()     Router{ollama, endpoints…, paid backends only if models.allow_paid} (+ Recorder in evals)
tools.builtin.default_registry()   Registry(adapters: files, shell, web, mail, notes, notify, code, agent(Claude Code),
                                   browser, calendar, reminders, shortcuts, native, mcp servers, registry entries…)
AutomationStore(~/.mushin/automations)   one git repo per automation (plan versions = commits)
RunStore(~/.mushin/mushin.db)            runs, task checkpoints, approvals, repairs
telemetry.configure(~/.mushin/telemetry.db)
Engine(config, registry, models, automations, runs, home, world, compiler=Harness.compiler())
```

## 1. Build: task definition → plan

```
Harness.build(source, name)
 ├─ ingest.ingest(source, models, config)                       → Ingested{text, kind, meta}
 │     text/md/pdf/docx/html/mermaid/agent-json/skills/n8n/zapier: parsed directly
 │     image  → vision model → steps/decisions (+ Mermaid)
 │     video  → ffmpeg audio → whisper transcript │ keyframes → vision captions │ LLM fuse → observed procedure
 ├─ sop.refiner_from_config(...).refine(ingested)               → CanonicalSOP{trigger, inputs, steps, gaps…}
 │     (build-i / chat: GapResolver asks open questions once; revise(sop, feedback))
 ├─ Harness._shortlist(sop)        auto: all tools if catalog ≤ toolmap.k, else LLMShortlister (lexical prefilter + LLM)
 ├─ [compiler.explore = light | claude_code]  explore.run(sop, tools) → trace of real tool calls (risky ones skipped)
 ├─ multiagent.decompose  (only via `mushin build` with multiagent.decompose=auto → build_decomposed: parts + parent)
 └─ Compiler.compile(sop, tools, trace, automations, feedback)
       ├─ memory.lookup_steps(...) / suggest_subplans(...)       hints (or splice) from past builds
       ├─ toolmap.score(...)                                     top-3 tool hints per SOP step
       ├─ LLMPlanner.plan()   Router.complete(Request{schema = PlanSpec with tool enum})  → PlanSpec
       ├─ normalize(spec, sop)     trigger + inputs (path/name/stem/ext/dir) from the SOP, fill missing fields
       ├─ check_refs + _check_tools  → problems?  → repair round(s) back to the planner
       ├─ CodeGenerator.generate()  per `code` step → lint (fs-only writes, no ${ }, fs.output) → retry
       │     └─ verify: run script once in MUSHIN_MODE=plan on synthetic inputs → errors back to codegen
       ├─ classify each step  (rules | llm | rules+llm)  → risk per step
       ├─ lower()   PlanSpec → Serverless Workflow 1.0.3 + metadata.mushin
       │     risky step → insert `listen` approval task before it;  `when` → task `if`;
       │     foreach → `for`;  parallel → `fork`;  kind automation → `run.workflow`; tool_resolution.alternatives
       └─ ir.validate()   pass 1: SW schema   pass 2: overlay (node_kind↔type, approvals, provenance)
 └─ Harness.verify_build() → verify.dryrun.verify_build()                                   (VERIFY-02..04)
       ├─ verify.derive_checks(sop, spec, tools)  one schema-constrained LLM pass: success criteria → checks
       │     (validated: kind, params, ${ } refs, literal text) │ heuristics fallback │ else "unverifiable"
       │     + structural_checks(spec): written files exist, moved sources gone + destinations exist, notes, mail
       │     → document.metadata.mushin.checks
       └─ dry run (lever verify.dry_run): new temp World + synthesized inputs (sample file for the watched folder;
             samples in fixed folders the plan lists/reads) → Engine(world mode, approvals auto-granted inside
             the dry run only, repair off) → verify.evaluate
             failed_check? → Compiler.compile(feedback=violations, previous, codegen_feedback) → repeat
             (verify.build_rounds, default 2); keep the best plan.  Can't synthesize / unsafe step → "skipped: why"
 └─ interfaces/buildfiles.write_build()  → AutomationStore.save(): source.md, sop.md/json, plan.json, plan.yaml,
       toolset.json, scripts/*.py, build.json (checks, unverifiable, dry_run)  → git commit (= plan version)
 └─ memory: ExperienceStore.record_build(), cache.remember() (not when the dry run failed, VERIFY-08)
```

## 2. Run: plan → actions

```
Harness.run(name, inputs, trigger)
 └─ Engine.start()   derive_file_inputs(path → name/stem/ext/dir);  RunStore.create(plan snapshot)  → run_id
     └─ Engine.execute(run_id)  →  _execute_once(run)
          ToolContext{run_id, workspace=~/.mushin/work/<auto>/<run>, safety_mode, allowlist, approved keys, world}
          span "run" (trace_id = run_id)
          _do(plan.do):  for each task, key = "/do/<name>[i]/…"
            ├─ checkpoint done?        → reuse saved output (RUN-02), restore foreach aggregates
            ├─ `if` false?             → skip (output null)
            ├─ started, not idempotent, no rerun approval?  → Paused(approval "may have partially run")  (RUN-04)
            ├─ for / fork / do         → recurse (fork: threads, per-branch checkpoints)
            └─ task_started → _task():
                 listen (approval)  → approved? continue : request_approval + Paused
                 wait               → Paused(timer, deadline kept across resumes)
                 set                → resolve expressions
                 call mcp           → _tool(ToolCall(name, resolved args))
                 call mushin.llm    → model lock → budget check → Router.complete → text/JSON
                 call mushin.code   → _tool("code.run", frozen script, plan_then_apply)
                 call mushin.agent  → _tool("agent.run")  (Claude Code, headless, local model)
                 run.workflow       → _sub(): child run (parent waits; child approvals in inbox)
               → task_done(output)           failure → _recover() (§5)
          end of the last task: verify.evaluate(plan checks, state, ctx)                    (VERIFY-01/05)
               world-aware paths (tools.paths.expand); notes/mail from ctx.world, else notes.get (read-only)
               → RunStore.save_checks (table `checks`: per check ok/observed/criterion)
               → succeeded (+ regression case) │ failed_check │ completed_unverified (no evaluable check)
          failed_check → notify + issue (telemetry.issues) + _verify_repair: Compiler.compile(feedback=violations)
               → dry run → AutomationStore.save("verify-repair: <criteria>") for the NEXT run (VERIFY-06;
               lever verify.repair; this run's steps are never re-executed)
          otherwise: waiting (Paused → notify) │ failed │ denied
 └─ memory.record_run(), cache.remember() only on succeeded (VERIFY-08);  browser.close_run()
```

### 2a. Every tool call goes through one choke point

```
Engine._tool(call) ─► Registry.invoke(call, ctx, node_risk, task)
   ├─ spec = catalog lookup;  declared risk (static, or adapter.declared_risk(args))
   ├─ Guard.check(): classify action args (data args like body/content/inputs ignored)
   │       risk = max(declared, plan node risk, detected)
   │       low → allow │ trust mode → allow │ approved key / allowlisted task → allow │ else → pause
   ├─ pause → raise ApprovalRequired  ─► Engine: RunStore.request_approval + Paused("approval")
   └─ allow → span "tool.invoke" → adapter.call(tool, args, ctx) → ToolResult
         world mode: files/mail/notes/web… read/write the simulated World; shell/code sandboxed to it
```

### 2b. Code steps (dry run, then apply)

```
code.run(script, inputs, paths, mode=plan_then_apply)
  1. sandbox-exec (writes only to declared paths + workspace, no network, no app automation)
     MUSHIN_MODE=plan  → fs.move/write/delete only *record* a change plan
  2. change plan has undeclared paths → fail;  deletes outside workspace → "approval_required" (key = plan hash)
  3. MUSHIN_MODE=apply → perform; compare applied ops to the plan
  → step output = the script's fs.output(...) value
```

## 3. Approvals

```
run pauses ─► notify.show("needs approval") ─► `mushin inbox` (or chat "what's waiting?", or MCP mushin_inbox)
mushin approve <run> [--key k] ─► Engine.approve() ─► RunStore.decide(granted) ─► Engine.execute(run)
      granted keys → ctx.approved;  granted tasks → allowlist  → the paused step now passes the guard
mushin deny <run>   ─► run status denied
no answer by max_wait (default 24h) ─► Engine.tick_waiting() ─► expired + one notification
```

## 4. Background: triggers and the daemon

```
launchd (dev.mushin.daemon) ─► Daemon.tick() every triggers.poll_s
   ├─ wake/sleep detected (clock jump, kern.waketime) ─► HarnessLauncher.resume_incomplete() ─► Engine.resume_incomplete()
   ├─ AutomationTriggerSource.list_triggers()  (plan.schedule.cron, metadata.mushin.triggers file_watch)
   ├─ CronSchedule.due(now)      missed slots → one catch_up request
   ├─ FolderWatcher.poll()       new file, stable across two polls → RunRequest(inputs={path})
   ├─ webhook POST /trigger/<name> (127.0.0.1, bearer token) → RunRequest
   ├─ policy: on battery / low power / user busy and needs a model → defer (persisted queue); urgent → go
   ├─ HarnessLauncher.launch(req) ─► Harness.run(name, inputs, trigger)          (§2)
   └─ HarnessLauncher.tick_waiting(now) ─► timers resume, overdue waits expire
```

## 5. Self-repair when a frozen step fails

```
_do: task fails ─► Engine._recover(step, failure)
   1. tool_resolution.alternatives (adapter → native → browser): retry the same intent with the next tool
   2. Compiler.repair(plan_spec, step, failure): re-plan only this step (regenerate its script if code)
   3. validate + replay regression cases (evals/regression.jsonl; scripts in plan mode, args vs tool schema)
   4. AutomationStore.save("repair <step>: <failure>")  → new plan version;  RunStore repairs row
   5. raise Replanned → Engine.execute continues the same run on the new version (checkpoints kept)
   safety denials are never repaired around;  lever runtime.repair / repair_attempts
```

## 6. Chat and MCP

```
mushin chat:  user text ─► intent router (local LLM, JSON schema: create, revise_sop, revise_plan, run, inbox,
              approve, explain_run, set_lever, …; keyword fallback) ─► handler
                create      → StagedBuild: ingest → refine → ask gaps → show SOP → feedback loop
                              → compile → show plan table → feedback (Compiler feedback/previous) → commit
                run/status  → Harness.run / RunStore;   explain_run → run logs + LLM summary
                approve, trust mode, allow_paid → explicit "yes" confirmation first
                expect ("it should …", /expect) → verify.expect.add_expectation (VERIFY-07)
              session state → ~/.mushin/chat/<session>.json  (mushin chat --resume)
mushin mcp:   MCP tools mushin_build / _build_revise / _run / _inbox / _approve(confirm=true) / _expect / … → same calls
mushin expect <automation> "<criterion>" → SOP success_criteria += criterion → derive checks → commit "expect: …"
```

## 7. Telemetry, along the way

```
span(): run ─ task ─ tool.invoke ─ model.complete (load/prompt/generate seconds, tokens) ─ wait.* (approval, timer,
        model lock, power) ;  build ─ build.ingest/sop/toolmap/compile ─ compiler.plan/codegen/classify
Claude Code steps: TRACEPARENT + OTLP env → telemetry.receiver (localhost) → spans under the task
read with: mushin trace <run> │ mushin stats │ mushin issues │ mushin ui
```

## 8. Web chat (`mushin web`)

```
browser (127.0.0.1:8780) ─► interfaces/web.py Handler
   every request: Host must be a loopback name (DNS-rebinding guard) else 403
   POST: Origin must be http://<loopback>:<same port> and Content-Type application/json, else 403 / 415
   GET  /                       the page (interfaces/web_page.py; no external assets)
   GET  /api/sessions | /api/session?session=…   chat list · one chat's history + context chips
   GET  /api/automations | /api/inbox            telemetry.ui.Api (read-only)
   POST /api/session            new chat
   POST /api/chat {session,text}                 WebChat.chat ─► ChatSession.handle(text)   (§6)
   POST /api/upload {session,filename,data,note} WebChat.upload: safe name · supported suffix · ≤ 20 MB
        → ~/.mushin/uploads/<chat>/<time>-<name> (0600) ─► ChatSession.handle_file(path, note)
             StagedBuild(source=path).refine() → [revise_sop(note)] → SOP summary + gap questions / plan (§6)
   one lock per chat: its messages are handled one at a time; chat state is shared with `mushin chat --resume`
```

## 9. Research steps: web search, and web tools for Claude Code

```
plan step  call mcp web.search {query, source: web|arxiv, sort}   DuckDuckGo HTML results, or the arXiv API (no keys)
           call mcp web.fetch  {url}                                one page
plan step  call mushin.agent (agent.run, allowed_tools: [web.fetch, shell.run, …])
  claude_code.map_tools: mushin names → CC built-ins (shell.run → Bash, files.read → Read, …);
                         web.search / web.fetch / WebFetch / WebSearch → the bridge (fetch alone also gets search);
                         world mode: web tools dropped (no network); nothing usable → the step fails, never runs toolless
  CC --strict-mcp-config {"mcpServers":{"mushin": python cc_bridge.py web.search,web.fetch}}
     --tools …,mcp__mushin__web_search,mcp__mushin__web_fetch  --append-system-prompt "use the tools; cite links"
     each bridged call: PreToolUse hook (rule classifier) → cc_bridge → WebAdapter → JSONL log
  adapter meta.bridge_calls → tool.invoke span: mushin.agent.web_calls / .web_queries
```

## 10. Inputs a run needs

```
chat "run it" ─► ChatSession._run ─► _ask_inputs: plan.inputs (required) − given − saved
     missing → pending {action: input} → "To run it, I need your email address. What should I use?"
     answer  → runtime.inputs.remember(home, automation, {name: value}) → next missing, or run
commit of a scheduled automation → the same questions right after "Saved …" (it will run with nobody to ask)
Engine._create: inputs = {**saved(home, automation), **given}   (scheduled and triggered runs too)
failed run → ChatSession._why: "The run stopped at step N (<description>): <plain_error>"; raw error stays in the trace
```

