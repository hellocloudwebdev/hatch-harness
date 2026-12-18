# HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md

**DeepSeek Harness (`dsh`) vs ZCode — Comparative Engineering Audit & Best-of-Both Integration Report**

Date: 2026-10-25 · Auditor role: Principal Software Architect / AI-Infra / Dev-Tooling / Security
Status: **Reference audits complete; original-harness-dependent sections marked PENDING** (original repository was not provided — see §2.4 and §18).

---

## 1. Executive summary

Two reference harnesses were audited by direct source inspection:

- **Reference A — DeepSeek Harness** (`dsh`, `deepseek-ai/deepseek-harness` @ `22ddee3`, v0.2.1-rc.3, MIT): a maximally decomposed, **event-sourced** harness built on the Cordis plugin kernel. Its standout engineering is the durability and correctness spine: every turn/step boundary, pending input, request header, and tool result is an append-only session event; failures are structured and recovered (tool-call result recovery, sticky max-tokens, bounded overflow-retry compaction); concurrency is fail-closed; a dedicated repeat-call guard breaks model loops; and a real sandbox service fails closed (`SANDBOX_UNAVAILABLE`) with explicit escalation to the user.
- **Reference B — ZCode** (`zai-org/ZCode` @ `3c5b227`, v3.16.2, Apache-2.0): a product-grade, port-based hexagonal harness (CLI runtime + server + desktop/web clients). Its standout engineering is the **permission and safety UX layer** (risk-typed capabilities, plan/guarded/yolo modes, non-overridable `alwaysAsk`, parser + generated-registry bash command analysis), **context budgeting** (provider-usage-based auto-compact with circuit breaker, microcompact of old tool results, prompt-cache-aware section assembly), a guarded **turn state machine** with first-class permission state, and **workspace checkpoints with previewed file rewind**.

Neither dominates. dsh is the stronger *engine-room* reference (durability, recovery, loop prevention, sandboxing, cost metering); ZCode is the stronger *cockpit* reference (permissions, approval UX, context budgeting, checkpoints, product surface). The highest-value adoptions are enumerated in §15 with evidence and go/no-go calls in §20.

**The original harness was not provided**, so no baseline exists against which to score "already better", compatibility, or final priorities. All priorities below are therefore **provisional**, and every original-harness section is a fill-in template awaiting the repo (§3).

---

## 2. Scope, repositories, commits, and methodology

### 2.1 Repositories

| Item | Reference A | Reference B |
|---|---|---|
| Name | DeepSeek Harness (`dsh`) | ZCode |
| Local path | `D:\packages desk\New folder\deepseek-harness` | `D:\packages desk\New folder\ZCode` |
| Remote | `git@github.com:deepseek-ai/deepseek-harness.git` | `git@github.com:zai-org/ZCode.git` |
| Commit | `22ddee3792402c3e70ec5f86a63c3e3e895a2f60` (master, clean tree) | `3c5b227649371507ddc4eb46ac5133afe6db1cab` (main, clean tree) |
| Version | `@deepseek-ai/dsh-root` 0.2.1-rc.3 (developer preview) | 3.16.2 (CLI workspace `zcode-cli` 0.17.0) |
| Language/runtime | TypeScript ESM, Node ≥ 24.9.0, pnpm 11.28.5 | TypeScript, Node 24.14.0, pnpm 10.33.2 (`mise.toml`) |
| Layout | Two-level packages `packages/*/*` + `vendor/*`, `native/system`, `apps/*`, `website` | `packages/*` + `apps/*`; `apps/zcode-cli` is its own pnpm+turbo workspace (~30 packages) |
| License | **MIT** (Copyright 2026 DeepSeek) — permissive; code ports straightforward with attribution | **Apache-2.0** — permissive; keep NOTICE attribution on ports |
| Tests | Vitest; very large spec files (e.g. `agent-instructions.spec.ts` 6581 lines, `compaction-basic.spec.ts` 2557, `retry.spec.ts` 1074, `compaction-loop-repro.spec.ts`) | Vitest incl. snapshot/web/e2e/bench configs, desktop-e2e Dockerfile |

### 2.2 Method

Read-only static analysis. For both repos: identified the agent-loop implementation and read it (dsh `agent-loop/src/agent.ts` 738 lines and `inbox.ts` 232 lines in full; ZCode `turn-machine.ts` in full, `agent-runtime.ts`, `permission/service.ts`, `edit.ts`, `path-policy.ts`, `compact/policy.ts`, `microcompact.ts` substantially), then traced supporting subsystems (tools pipeline, guards, sandbox, session format, provider layer) via targeted reads and greps. Every load-bearing claim below carries a `file:line` citation. Evidence labels: **Verified** (read in source), **Partially verified** (source indicates; edge cases unread), **Documented only** (README/doc claim), **Unknown**.

### 2.3 Execution limitations (recorded honestly)

- Parallel sub-agent dispatch was attempted five times and blocked at the provider level ("request has been blocked due to unusual activity"), including a reduced-concurrency retry; the audit was completed by direct sequential reading instead.
- **No live model runs were performed** (analysis-only phase; also no harness was executed). Runtime behaviors (latency, token spend, flakiness) are therefore **Unknown**, and the dynamic test workflows in §10 of the mission are deferred to the implementation phase (§17 test plan specifies them).
- Neither harness was built or installed; no dependencies were added anywhere; no file inside either reference repo was modified.

### 2.4 Original harness — PENDING

Not present in the workspace (`D:\packages desk\New folder` contains only the two reference checkouts and this audit's notes). Requested; no answer received. **Do not implement anything from this report until the baseline exists and §3 is completed.**

---

## 3. Original harness baseline — PENDING (template)

Fill in when the repository is provided:

- Architecture & major modules: …
- Lifecycle/execution flow: …
- Model/provider abstraction: …
- Prompt construction & context assembly: …
- Tool calling/execution, agent loop, orchestration: …
- Editing/patching, terminal execution: …
- Indexing/search, sessions, memory: …
- Streaming/cancellation/retries: …
- Git integration, checkpoints: …
- UI/UX, security boundaries, tests, tech debt: …

Until then, every "compatibility with my architecture" and "integration point" field in §15 reads **TBD — pending original repo**, and §10 (what the original does better) is intentionally left empty rather than guessed.

---

## 4. DeepSeek Harness — architecture and findings

### 4.1 Architecture (Verified)

Plugin composition on Cordis: each capability is a package that registers services/listeners on a scoped `Context`; per-agent scopes are created and disposed with the agent (`packages/core/agent-loop/src/agent.ts:110-147`). The package surface is fine-grained: `core/{agent,agent-loop,session,system-prompt,tool-executor-native,tool-executor-ptc,tools,scope}`, `llm/{llm,llm-deepseek*,llm-pi-ai,llm-retry,token-meter}`, `fs/*`, `shell/*`, `sandbox/*`, `guard/*`, `context/*`, `compaction/*`, `session/*` (13 sub-packages), `subagent/*` (8), plus `plan/plan-mode`, `goal/*`, `todo`, `mcp`, `lsp`, `acp`, `interaction/user-approval`, `credentials`, `identity`, `telemetry`, `ptc-runtime`, `typert`. Deployments compose YAML plugin bundles (sandbox README shows the composition model).

### 4.2 Agent loop (`packages/core/agent-loop/src/agent.ts`) — Verified

- **Event-sourced session log is the single source of truth**: `turn/start`, `step/start`, `assistant/message`, `tool/result`, `request/header`, `request/context`, `turn/end` are appended; every request is derived from the log (agent.ts:329, 354, 452-470, 566-576, 670-736, 415).
- **Turn/step model with structured endings**: `TurnEndReason` = completed | max-tokens | blocked | aborted | error (agent.ts:45-55, 405-410).
- **Three-channel durable inbox** (`inbox.ts`): `followup` (next turn + wake), `steer` (next step + wake — mid-turn steering), `inject` (next step, no wake) (agent.ts:163-182). Inbox mutations are **durable session events** (`agent/inbox/spliced`) folded back by a validated projection that rejects duplicate pending IDs and corrupt splice history with the offending seq in the error (inbox.ts:26-64, 186-231).
- **Tool-call recovery on step failure**: a session-event observer (`ToolCallRecovery`) collects pending tool results; if the step throws, recovered `tool/result` events (with `sourceEventSeqs`) are appended before rethrowing; if recovery itself fails → `AggregateError` (agent.ts:356-378).
- **Sticky max-tokens**: a step hitting the ceiling pins the turn outcome; later normal steps cannot downgrade it (agent.ts:361-366).
- **Streaming durability**: partial assistant streams are settled durably on abort (`assistant/message` with `interrupted: true` + usage) or logged as `assistant/attempt` on error; settlement failure raises `AggregateError` (agent.ts:473-533).
- **Middleware waterfalls** (`agent/pre-step`, `agent/request`, `agent/request-error`, `agent/turn-stopping`) with strict validation that a plugin proposal cannot change provider/model/reasoning-effort after step preparation fixed them (agent.ts:289-299, 623-633, 541-556).
- **Immutability discipline**: `deepFreeze`d configs/messages, WeakSet dedup of frozen messages, `Object.freeze` on derived request messages (agent.ts:622, 719-727).
- **Maintenance phase** between turns with its own AbortController and wake latching (agent.ts:192-244); race-safe `whenIdle` (agent.ts:246-251).

### 4.3 Tool execution (`packages/core/tools/src/pipeline.ts`) — Verified

- **Fail-closed concurrency**: parallel only when `tool.isConcurrencySafe(args)` returns exactly `true`; unknown/hidden/undeclared/invalid/throwing classifiers → exclusive (pipeline.ts:105-114).
- Pre/post-execute policy hooks (`PreToolDecision`/`PostToolDecision`), user-approval integration, fused abort signals with listener cleanup, deferred additional contexts, tools may declare the turn concluded, per-execution WeakMap state (pipeline.ts:27-96). Own JSON-Schema validator (656 lines). `ToolBatchExecutionError` carries partial results so partial failures are never lost (agent.ts:591-597).

### 4.4 Loop prevention (`packages/guard/repeat-tool-reminder`) — Verified

Consecutive identical calls tracked per agent with deep-key-sorted canonical-JSON argument keys; escalating reminders at thresholds `[3,5,8]` (gentle → detailed with capped 500-char arg preview); injected as `additionalContexts` even when a later listener blocks the call; chain resets on user interjection; counting happens in post-execute so **denied calls also count**; fail-loud config validation (index.ts:96-148, 186-239).

### 4.5 Context & compaction — Verified (structure + key files)

- `compaction/compaction-basic`: replay-aware region compaction; triggers include `CONTEXT_WINDOW_EXCEEDED_CODE` with bounded `maxOverflowRetries`; per-model policy overrides; retention by ratio/tokens; **separate summarization provider/model** (summarize with a cheaper model); compaction retries; a regression test for compaction loops (`compaction-loop-repro.spec.ts`) (index.ts:19-31, 48-88; region.ts 600 lines).
- `compaction/tool-pairing` keeps tool-call/result pairs intact; `compaction-image-offload` moves images out of history.
- `context/agent-instructions` (602+513+456 lines) discovers/renders AGENTS.md-style instruction files; `file-reference-local/search.ts`, `session-reference`, `time-context`, `tmux-context` supply auxiliary sections.
- System prompt assembly is a projection: `assemble()` → `renderPrompt` → dynamic runtime-context sections appended as user message at step time (agent.ts:287-299, 438-470).

### 4.6 LLM layer — Verified (structure) / Partially verified (internals)

`llm` core (messages, content blocks, call config, adapter failure, retry policy, assistant stream, API keys), `llm-deepseek*` adapters, `llm-pi-ai`, `llm-retry` (retry + transport-recovery suites, 1400+ test lines), `token-meter` (route pricing, estimation, usage/surface/breakdown projections — real cost accounting). Streaming, tool-call parsing and malformed-response recovery were verified at the loop level (§4.2); per-adapter internals were not exhaustively read.

### 4.7 Sessions, subagents, plan mode, PTC — Verified (structure + READMEs, spot-verified)

- Session format is **versioned with a migration chain v0→v1→v2→v3→v4** plus JSONL persistence, projections + cache, LLM-generated session titles, turn outline, checkpoint policy, working-directory tracking, OTEL telemetry.
- Subagent backends include `subagent-acp`, **`subagent-claude-code`**, **`subagent-codex`** (interop with rival CLIs), in-process fork/spawn, and model-facing `tool-subagent`/`tool-subagent-control`.
- Plan mode (`/plan` … `exit_plan_mode`): all tools stay available during planning (enforcement via sandbox+approvals, not tool removal); state survives resume and forks.
- PTC runtime executes model-written programs against host async functions under the sandbox policy (Node backend; experimental CPython), with an opt-in persistent-in-memory mode per state owner.

### 4.8 Sandbox & shell — Verified

`sandbox` contract with modes `read-only | workspace-write | danger-full-access`; **fails closed** — an unenforceable mode returns `SANDBOX_UNAVAILABLE` instead of running unconfined; after denial the model may request exactly one strictly wider mode for human approval (sandbox README + `escalation.ts` 206 lines). Backends: `sandbox-local` per platform and **`sandbox-windows-acl` implementing real Windows ACL confinement via FFI** (acl.ts 448, ffi.ts 314, token.ts 243, runner.ts 229). Shell tooling: bash/pwsh with persistent variants, sandboxed backends, and a managed `DSH_*` env registry where duplicate/undeclared env-key ownership fails loudly (`shell-env` README).

---

## 5. ZCode — architecture and findings

### 5.1 Architecture (Verified via structure + imports)

Hexagonal runtime: `apps/zcode-cli/packages/core/src/runtime/agent-runtime.ts` composes injected ports (SessionStorePort, ModelCatalogPort, McpPort, SkillPort, SubagentPort, PermissionBrokerPort, FileSystemPort, ToolArtifactStorePort, DynamicWorkflowRunPort, …; agent-runtime.ts:20-74). Runtime behaviors are methods: `turn.ts` (1155), `turn-model-step.ts` (884), `session-fork.ts` (1498), `steering.ts` (1445), `rewind-message.ts` (740), `file-rewind.ts` (717), `compact-active.ts` (783), `background.ts`, `subagent.ts` (1022) — plus a runtime command queue and a foreground promotion lease. A server + RPC layer (`packages/server`, `packages/rpc`) feeds desktop/web/mobile clients. Hooks from workspace files pass through a trust coordinator/evaluation/admission pipeline (`hooks/workspace-hook-trust-*.ts`).

### 5.2 Agent loop — Verified

- Explicit guarded **turn state machine**: ProcessingInput → AwaitingModelResponse → Streaming → SchedulingTools → (AwaitingPermission) → ExecutingTools → AggregatingResults → Completing | Error; illegal transitions throw `InvalidTurnPhase` (`agent/turn-machine.ts:92-104`); `getNextPhase()` decides continuation (failed/denied tools → Completing; otherwise → AwaitingModelResponse) (turn-machine.ts:308-339).
- **Permission is first-class turn state** with `modifiedInput` — the user can edit a tool's input while approving (turn-machine.ts:251-283).
- Steering at turn boundaries with structured reject reasons (`runtime/methods/steering.ts:63-74`); per-turn pending-input queue (turn-machine.ts:221-236).
- Context-refill loop detection at the model-error level (`consecutiveRapidRefills`, `runtime/helpers/model-errors.ts:46,56`).
- **No repeat-tool-call loop detector equivalent to dsh's was found** (greps for consecutive/repeat/loop detection across `core/src` surface only the compaction circuit breaker and rapid refills).

### 5.3 Permissions — Verified

`permission/service.ts` (732): risk-typed tool capabilities (`readOnly`, `destructive`, `sideEffectScope`, `requiresUserInteraction`, `permissionCapabilityGroup`, `alwaysAsk`); collaboration modes plan/guarded/yolo(+build/edit); **`alwaysAsk` is a structural flag that downstream hook allow-overrides cannot erase** (service.ts:76-81); session-scoped vs project rulesets with wildcard matching; **Guarded mode = YOLO base + `user-once` approval specifically for dangerous commands** (service.ts:134-146); plan-mode transition policy; preapproved exceptions (workflow draft paths, `webfetch-preapproved.ts`).

Bash safety: command parser + **generated bash-command registry** (`tool/handlers/generated/bash-command-registry.ts`), `analyzeBashCommand`, `HIGH_RISK_ROOT_COMMANDS` (bash/chmod/chown/rm/mkfs/mount/sudo/powershell/…), wrapper-option awareness (`env -C/-S/-u`, `sudo` flags) (`bash-command-permission-policy.ts:16-40`), rule evaluator, and read-only command semantics classification.

### 5.4 Editing & paths — Verified

- `tool/handlers/edit.ts` (656): exact string replacement with **read-before-edit enforced via a read-file-state map with mtime staleness** ("File has been modified since read, either by the user or by a linter", edit.ts:62-65); no-op rejection of `old_string === new_string` (edit.ts:104); non-unique old_string failure + `replace_all`; structured patch output; 1 GiB cap; **user-modified-input feedback** returned to the model (edit.ts:72-75).
- `tool/path-policy.ts` (76): normalizes but **intentionally does not hard-block paths outside the workspace root** — documented rationale at path-policy.ts:36-39 ("subagents may need to inspect user-requested sibling repos … before the filesystem permission adapter grows explicit ask/deny rules"). Workspace escape is governed by permission rules, not the path layer — a deliberate, documented gap (§12).

### 5.5 Checkpoints & rollback — Verified

`runtime/methods/file-rewind.ts` (717): workspace checkpoint artifacts, `RewindScope`/`RewindStrategy`, patch-based rewind via `diff.applyPatch`, and a **preview that classifies files as safe/unsafe/ignored** before applying; `rewind-message.ts` (740) rewinds the conversation; checkpoints are created per turn (`CheckpointCreatedPayload`); `session-fork.ts` forks conversations.

### 5.6 Context engineering — Verified

- `context/builder.ts` (381): sectioned system-prompt assembly with per-section token estimates, `injectionTarget`, and **`cacheHint` incl. ephemeral prompt-cache control** (builder.ts:32, 66-79); sections for identity, env+git, skills, memory (with a project-memory retrieval branch), current date, desktop, and dynamic behavior sections.
- Auto-compact (`compact/policy.ts`, 160): token source **prefers provider-reported usage over estimates**; effective window = contextWindow − output reserve (32K default, 21K preflight cap); 13K buffer; **circuit breaker after 3 consecutive compaction failures**; structured decision reasons (policy.ts:6-14, 67-88, 136-144).
- Microcompact (`compact/microcompact.ts`, 291): clears old tool results ("[Old tool result content cleared]") for compactable tools (Read/Bash/Grep/Glob/WebFetch/WebSearch/Edit/Write/ApplyPatch), keeps the 5 most recent, requires ≥ 256-token savings, triggers at min(0.9×autoCompactThreshold, autoCompactThreshold−2000).
- Manual compaction, dedicated compaction prompt, and compaction rounds round out the stack.

### 5.7 Model/provider — Partially verified

`packages/provider` (registry, resolver, config overlay, effective model selection, account provider service) + `packages/provider-node` (builtin model source with remote sync/download, personal provider config → BYOK, legacy reasoning-level renames). Retry/backoff/fallback evidence in the provider layer is thin; error-driven retry/recovery appears centered in `runtime/helpers/model-errors.ts` and the turn model step (not exhaustively read — provisional).

### 5.8 Extensibility — Verified (structure)

~30 CLI workspace packages including `dynamic-workflow`/`dynamic-workflow-runtime` (model-driven orchestrated workflows with holes/escalations), `node-repl-host`, `skill-creator`/`bundled-skills`/`superpowers` plugins, device plugins (android-emulator, ios-simulator, browser-use, documents/office/pdf/presentations/spreadsheets, image-search, visualize), `telemetry`, `swift-bridge`. Skills are pinned by `skills-lock.json`; UI plugins documented in `UI_PLUGIN.md` (48KB).

---

## 6. Side-by-side capability comparison

Legend: ✅ strong implementation (cited) · 🟡 partial/thin evidence found · ❌ not found in inspected code. "Original" column is **pending baseline**.

| # | Capability | DeepSeek (`dsh`) | ZCode | Original |
|---|---|---|---|---|
| 1 | Loop durability | ✅ event-sourced log; durable inbox incl. pending input (agent.ts; inbox.ts:26-64) | 🟡 turn state machine + session store ports; pending-input durability not verified | TBD |
| 2 | Mid-run steering | ✅ three channels: followup/steer/inject (agent.ts:163-182) | ✅ steerTurn with reject reasons (steering.ts:63-74) | TBD |
| 3 | Loop prevention | ✅ repeat-tool-reminder w/ escalation (§4.4) | 🟡 only rapid-refill detection (model-errors.ts:46) | TBD |
| 4 | Failed-call recovery | ✅ ToolCallRecovery persists pending results on crash (agent.ts:356-378) | 🟡 turn error states; per-call recovery not verified | TBD |
| 5 | Parallel tools | ✅ fail-closed concurrency classification (pipeline.ts:105-114) | 🟡 ToolScheduler exists; classifier semantics unread | TBD |
| 6 | Permission model | 🟡 plugin pre/post decisions + user-approval package | ✅ risk-typed capabilities, modes, alwaysAsk, session/project rules (service.ts) | TBD |
| 7 | Shell command analysis | 🟡 sandbox fences modes; no command parser found | ✅ parser + generated registry + high-risk set (§5.3) | TBD |
| 8 | OS sandbox | ✅ fail-closed modes + Windows ACL FFI backend (§4.8) | ❌ OS-level confinement not found (permission-gated only) | TBD |
| 9 | Path confinement | ✅ fs-sandbox + sandbox fence | ❌ documented no-hard-block decision (path-policy.ts:36-39) | TBD |
| 10 | Editing guardrails | ✅ read-before-edit via policy plugins (README/§4.7) | ✅ read-before-edit + mtime staleness + no-op rejection (edit.ts) | TBD |
| 11 | Context compaction | ✅ region compaction, tool pairing, image offload, separate summarizer model | ✅ provider-usage-driven auto-compact + microcompact + circuit breaker (§5.6) | TBD |
| 12 | Token/cost metering | ✅ token-meter (pricing, projections) (§4.6) | 🟡 usage-based budget inputs; no pricing meter found | TBD |
| 13 | Checkpoints/rollback | 🟡 session checkpoint policy package | ✅ checkpoints + previewed file rewind (§5.5) | TBD |
| 14 | Session format evolution | ✅ 4-generation migration chain (§4.7) | 🟡 session ports; legacy-session restore plugin exists | TBD |
| 15 | Plan mode | ✅ /plan + exit_plan_mode, state survives resume/fork (§4.7) | ✅ plan mode transitions in permission policy (plan-mode-policy.ts) | TBD |
| 16 | Subagents | ✅ 8 backends incl. Claude-Code/Codex interop (§4.7) | ✅ runner (2162 lines) + dynamic workflows | TBD |
| 17 | Extensibility | ✅ YAML plugin bundles, everything-a-plugin | ✅ plugin packages, skills, hooks w/ trust gating, dynamic workflows | TBD |
| 18 | Retry/transport recovery | ✅ llm-retry + transport-recovery suites (§4.6) | 🟡 model-errors helpers; thin provider-layer evidence (§5.7) | TBD |
| 19 | Untrusted-content handling | 🟡 scattered (acp, session-reference) | 🟡 hook trust gating, webfetch redaction; no global taint discipline found in either | TBD |
| 20 | UI/UX depth | 🟡 web/desktop apps present (not deeply audited) | ✅ product-grade desktop/web/TUI + design system (not deeply audited either) | TBD |

Neither harness received preferential treatment; both are strong in different layers.

---

## 7. Evidence-backed scoring

**Criteria (defined before scoring):** each dimension scored 1–10 against concrete, cited evidence; 8–10 requires multiple verified mechanisms, 5–7 requires at least one verified mechanism, ≤4 means thin or absent evidence. Dimensions whose code was not deeply read (UI internals, provider adapters, runtime performance) are capped and marked **provisional**.

| Dimension | dsh | ZCode | Basis (strongest evidence each way) |
|---|---|---|---|
| Architecture & modularity | 9 | 8 | dsh: 2-level plugin packages, per-agent scopes, YAML bundles. ZCode: port-based hexagonal runtime, clean core/plugins split. |
| Agent-loop correctness | 9 | 8 | dsh: structured endings, recovery, sticky max-tokens, freeze discipline (§4.2). ZCode: guarded state machine (§5.2). |
| Planning & task completion | 7 | 7 | Both have plan modes; neither independently verifies completion. dsh goal/round-driver unread; ZCode task/todo UI not audited. **Provisional.** |
| Context management | 8 | 9 | ZCode: usage-driven auto-compact + microcompact + cache hints (§5.6). dsh: region compaction + tool pairing + offload (§4.5). |
| Tool execution | 9 | 8 | dsh: fail-closed concurrency, policy hooks, batch partials (§4.3). ZCode: scheduler + typed handlers (partially read). |
| Editing reliability | 8 | 9 | ZCode: mtime staleness + user-modified feedback (§5.4). dsh: policy-enforced read-before-edit + two editor families (§4.7). |
| Testing & validation | 9 | 7 | dsh: enormous spec files incl. compaction-loop repro. ZCode: broad vitest configs; core specs less centralized. |
| Security & isolation | 9 | 6 | dsh: fail-closed sandbox + Windows ACL + managed env (§4.8). ZCode: strong permission layer but documented path-escape gap (§12). |
| Error recovery | 9 | 7 | dsh: tool-result recovery, AggregateError discipline, retry suites (§4.2). ZCode: model-error helpers, rewind. |
| Performance & resource efficiency | 6 | 6 | **Provisional** — no runtime measurement (§2.3); both show efficiency-conscious code (WeakMaps, fused dispatch; token budgets). |
| Extensibility | 9 | 9 | dsh plugin bundles; ZCode plugin packages/skills/hooks/workflows. |
| Developer experience | 7 | 9 | ZCode: product UI, mise/turbo tooling, e2e harness. dsh: developer-preview docs; UX not deeply audited. **Provisional.** |
| Maintainability | 8 | 8 | dsh: versioned session migrations, migration tests. ZCode: contracts package, generated registries. |
| Cost efficiency | 8 | 7 | dsh: token-meter pricing/estimates + cheaper-summarizer compaction (§4.5-4.6). ZCode: output-reserve budgeting. |

**Overall:** dsh is the stronger *reliability/isolation* reference; ZCode the stronger *permission/context/product* reference. No single-number total is meaningful without weighting; capability winners are named per-row in §6.

---

## 8. Best features from DeepSeek

1. **Event-sourced agent loop** — the session log is the source of truth for everything, including pending input and request headers (§4.2). Makes resume, audit, and recovery principled rather than bolted on.
2. **Durable three-channel inbox** — `followup/steer/inject` semantics with validated durable splices (§4.2).
3. **Tool-call result recovery on step failure** — pending tool results are persisted even when the step crashes (§4.2).
4. **Repeat-tool-call guard** — escalating, non-vetoing loop breaker that counts denied calls too (§4.4).
5. **Fail-closed sandbox + escalation** — `SANDBOX_UNAVAILABLE` instead of silent unconfined execution; one strictly-wider mode via human approval; real Windows ACL backend (§4.8).
6. **Fail-closed parallelism classifier** — only provably concurrency-safe calls run in parallel (§4.3).
7. **Region compaction with tool-pairing, image offload, and a separate (cheaper) summarizer model** (§4.5).
8. **Cost metering (token-meter)** with route pricing and usage projections (§4.6).
9. **Versioned session format with a 4-generation migration chain** (§4.7).
10. **Structured error taxonomy + immutability discipline** in the loop (§4.2).

## 9. Best features from ZCode

1. **Risk-typed permission service** with plan/guarded/yolo modes and a non-overridable `alwaysAsk` flag (§5.3).
2. **Bash command parser + generated command registry** for evidence-based risk classification (§5.3).
3. **Provider-usage-driven auto-compact + microcompact + failure circuit breaker** (§5.6).
4. **Edit-tool guardrails**: read-before-edit, mtime staleness detection (catches external modifications incl. linters), no-op rejection, user-modified-input feedback (§5.4).
5. **Workspace checkpoints with previewed file rewind** (safe/unsafe/ignored classification) (§5.5).
6. **Guarded turn state machine** with permission as first-class state and `modifiedInput` approval (§5.2).
7. **Prompt-cache-aware sectioned context builder** with per-section token accounting (§5.6).
8. **Hook trust gating** for workspace-provided hooks (§5.1).
9. **Dynamic workflow runtime** for orchestrated multi-agent runs with escalation holes (§5.8).
10. **Product-grade multi-surface UI** with a disciplined design system (§5.8; provisional — not deeply audited).

## 10. Features the original harness already implements better

**PENDING — original repository not provided.** This section must be completed from the baseline before any adoption decision, per the mission rule "do not recommend features that already work well."

## 11. High-value improvements missing from all three

- **No global untrusted-content taint discipline**: neither harness systematically marks/restricts content originating from repo files, web fetches, or tool output as untrusted at the model-request level (grep evidence: scattered `untrusted` handling only — §6 row 19). A taint-tagged message envelope (origin: user / repo / web / tool) would make injection resistance structural.
- **No cost-budget enforcement mid-run** in either: dsh *measures* cost (token-meter) and ZCode *budgets tokens* for compaction, but neither stops/degrades a run when a user-set dollar budget is exhausted.
- **No independent completion verification pass** wired into the loop in either harness (planning exists; a "verify-against-acceptance-criteria" phase does not, beyond tool-level checks).
- **No cross-harness reproducible benchmark** of harness behavior itself (dsh's `benchmarks/` exists but measures engine internals, not end-to-end task success).
- **No replay-based regression testing of model interactions** in ZCode (dsh has partial replay state on assistant messages, `replayState`, agent.ts:496-512, but neither has a golden-trajectory test suite).

## 12. Security and reliability findings

**dsh**
- Fail-closed sandboxing with explicit mode semantics and one-step escalation (§4.8) — the strongest isolation story of the two. Same-world confinement honestly documented as insufficient for full isolation (sandbox README).
- Managed `DSH_*` shell env prevents env-key spoofing between plugins (fail-loud duplicate ownership).
- Credential packages (`credentials`, `identity`, `api-key.ts`) exist; no plaintext-secret handling issues surfaced in the inspected code; no deep secret-store audit performed (limitation).
- Reliability: recovery + AggregateError discipline ensures failures never silently drop tool results (§4.2).

**ZCode**
- **Documented workspace-escape gap**: file tools do not hard-block paths outside `workspaceRoot` (`path-policy.ts:36-39`). Mitigation today is the permission layer, not the path layer; until the "filesystem permission adapter grows explicit ask/deny rules", a malicious or confused model instruction can read/write outside the workspace. **P0-style finding for any adopter of this pattern.**
- Strong approval ergonomics reduce accidental damage: `alwaysAsk` cannot be erased by hooks; Guarded mode adds user-once approval for high-risk roots (§5.3).
- Hook trust gating prevents workspace-hook abuse; webfetch redaction present (§5.1, §5.7 coverage note).
- `MAX_EDIT_FILE_SIZE_BYTES` 1 GiB cap prevents pathological edits (edit.ts:61).

**Both**
- No systematic secret-redaction of *tool output* streams was found in either (webfetch redaction exists in ZCode; dsh credential handling exists) — flagged as a joint gap (§11).
- Prompt-injection resistance in both is advisory (framing/reminders), not structural (§11).

## 13. Performance and cost analysis

Static only (no runtime measurement — §2.3):
- **dsh**: efficiency-conscious hot path (fused dispatcher avoids per-event allocation, agent.ts:114-115; WeakMap-based per-execution state, pipeline.ts:84-96; frozen message reuse). Compaction can route summarization to a cheaper model (§4.5). Token-meter enables cost observability (§4.6). Overflow-retry loop is bounded (`maxOverflowRetries`, §4.5).
- **ZCode**: budget-first design — output reserve (32K/21K) subtracted from the window so requests don't overrun (policy.ts:67-88); microcompact keeps compaction cheap by clearing only old tool results with a 256-token minimum saving (microcompact.ts:14-18); circuit breaker prevents compaction thrash (policy.ts:136-144); ephemeral cache hints leverage provider prompt caching (builder.ts:32).
- **Net**: ZCode is the better *budget behavior* reference; dsh the better *cost observability* reference. Any performance claims beyond these code-level observations would be fabrication and are not made.

## 14. Code reuse vs reimplementation decisions

| Idea | Decision | Rationale |
|---|---|---|
| repeat-tool-reminder guard | **Port the algorithm** (~240 lines, MIT, zero deps beyond zod/schemastery → reimplement against original's config system) | Small, self-contained, pure logic |
| Durable inbox splice semantics | **Reimplement the algorithm** (splice events + validation fold) | Depends on dsh session event types; concept ports cleanly |
| ToolCallRecovery | **Reimplement** | Needs original's session event bus |
| Fail-closed concurrency classifier | **Adapt concept** (3-line rule) | Trivial |
| Sandbox mode contract + `SANDBOX_UNAVAILABLE` + escalation | **Adapt the contract**; reuse `sandbox-windows-acl` (MIT, FFI-based, ~1.5K lines) only if Windows confinement is needed and license/attribution acceptable | Backends are OS-specific and heavy |
| Region compaction + tool pairing + image offload | **Reimplement** concepts; do not port | Deeply tied to dsh session log types |
| token-meter | **Port selectively** (route-pricing/estimate modules) if original lacks cost tracking | Mostly pure functions |
| Session format migration chain | **Adopt the pattern** | Engineering practice, not code |
| ZCode risk-typed permission service | **Adapt the schema/semantics** (riskLevel, alwaysAsk, modes, rulesets) | Apache-2.0 fine; service is coupled to ZCode contracts |
| Bash parser + generated registry | **Adopt the approach**; regenerate from own corpus; do not copy the generated table wholesale (large, product-specific) | Generation pipeline matters more than data |
| Microcompact + auto-compact policy constants/logic | **Port the policy functions** (~450 lines total, mostly pure) | Clean, testable |
| Edit guardrails (staleness map, no-op rejection) | **Reimplement** | Small; mtime-staleness pattern is the transferable part |
| Checkpoint/rewind preview classification | **Adopt pattern** | Coupled to ZCode runtime |
| Turn state machine | **Adopt pattern** if original lacks explicit loop phases | ZCode's is contracts-coupled |
| Cordis kernel, dsh session log implementation, ZCode RPC/UI, PTC runtime | **Do not copy** | Wholesale subsystem replacement violates minimal-change rule; concept-level inspiration only |

License note: MIT (dsh) and Apache-2.0 (ZCode) both permit porting with attribution; Apache-2.0 requires NOTICE preservation. No GPL/AGPL encountered in either root license file. `vendor/` and `patches/` dirs were not audited for third-party license conflicts — check before any port (§18).

## 15. Prioritized adoption roadmap

Priorities are **provisional** — they assume the original harness lacks the capability in question; §10/§3 must confirm before implementation. Integration points are TBD pending the original repo.

| Priority | Improvement | Source | Evidence | Benefit | Confidence | Effort | Risk | Dependencies | Integration point | Validation | Decision |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **P0** | Workspace path confinement for file tools (deny/ask outside workspaceRoot) + symlink-aware resolution | Pattern fix (informed by ZCode gap) | ZCode `path-policy.ts:36-39` shows the failure mode to avoid | Blocks out-of-workspace read/write/execute | High | M | Low | Permission layer exists | File tool layer (TBD) | Unit tests: `../` escapes, absolute outside paths, symlinked dirs | **Adopt (as hardening)** — conditional: P0 only if original lacks confinement |
| **P0→P1** | Fail-closed execution sandbox (read-only/workspace-write/danger-full-access; `SANDBOX_UNAVAILABLE`; 1-step escalation) | dsh | `packages/sandbox/*` (§4.8) | Safe autonomy without silent unconfined runs | High | L | Medium | OS backend per platform | Shell/proc execution (TBD) | Cross-platform tests incl. enforced-mode failure injection | **Adapt** |
| **P1** | Repeat-tool-call loop guard (canonicalized args, thresholds [3,5,8], escalating reminder, resets on user input, counts denied calls) | dsh | `guard/repeat-tool-reminder/src/index.ts` (§4.4) | Stops runaway loops; big token/cost saver | High | S | Low | Tool post-execute hook | Tool pipeline (TBD) | Unit tests incl. denied-call counting, arg-order canonicalization, user-reset | **Port algorithm** |
| **P1** | Tool-result recovery on step failure | dsh | `agent.ts:356-378` (§4.2) | No lost tool results on crashes; cleaner resumes | High | M | Low | Session event log | Agent loop error path (TBD) | Fault-injection test: throw mid-tool-batch, assert results persisted | **Reimplement** |
| **P1** | Edit guardrails: read-before-edit, mtime staleness, no-op rejection, non-unique rejection, user-modified feedback | ZCode | `edit.ts:62-65,104` (§5.4) | Editing correctness + linter/user race safety | High | S | Low | Read-state map | Edit tool (TBD) | Unit tests: stale mtime, external modification, no-op, ambiguous match | **Reimplement** |
| **P1** | Auto-compact policy: provider-usage token source, output-reserve window, circuit breaker; + microcompact of old tool results | ZCode | `compact/policy.ts`, `compact/microcompact.ts` (§5.6) | Prevents context overflow + compaction thrash; cheaper compaction | High | M | Medium | Token estimation | Context assembly (TBD) | Property tests on thresholds; breaker after 3 failures; savings ≥ 256 | **Port policy functions** |
| **P1** | Risk-typed permission service (riskLevel, alwaysAsk non-overridable, plan/guarded/yolo modes, session+project rules) | ZCode | `permission/service.ts` (§5.3) | Safer autonomy with predictable approval UX | High | L | Medium | Ruleset persistence | Permission layer (TBD) | Table-driven tests per mode/capability; hook-override cannot erase alwaysAsk | **Adapt schema + semantics** |
| **P1** | Bash command risk analysis (parser, high-risk root set, wrapper-option awareness, read-only semantics) | ZCode | `bash-command-permission-policy.ts:16-40` (§5.3) | Evidence-based command gating instead of regex guesswork | Medium-High | L | Medium | Command corpus generation | Shell tool (TBD) | Corpus snapshots; parser fuzzing on metacharacters | **Adopt approach, regenerate data** |
| **P2** | Durable inbox w/ followup/steer/inject + splice validation | dsh | `inbox.ts:26-64,186-231` (§4.2) | Mid-task steering + crash-safe pending input | High | M | Medium | Session events | Input handling (TBD) | Projection fold tests incl. corrupt-splice rejection | **Reimplement** |
| **P2** | Sticky max-tokens + structured turn endings | dsh | `agent.ts:45-55,361-366,405-410` (§4.2) | Correct turn outcomes; better observability | High | S | Low | Turn model | Loop (TBD) | Unit tests: max-tokens stickiness across steps | **Reimplement** |
| **P2** | Compaction tool-pairing + image offload + cheaper-summarizer model | dsh | `compaction/*` (§4.5) | Context integrity + cost | High | M | Low | Compaction engine | Compaction (TBD) | Pairing invariant tests; offload round-trip | **Reimplement** |
| **P2** | Token/cost meter (route pricing, estimates, usage projections) | dsh | `token-meter/src/*` (§4.6) | Cost observability → enables budgets | Medium-High | M | Low | Usage events | Telemetry (TBD) | Projection tests vs known pricing fixtures | **Port selectively** |
| **P2** | Workspace checkpoints + previewed file rewind (safe/unsafe/ignored) | ZCode | `file-rewind.ts` (§5.5) | Safe rollback of bad edits | High | L | Medium | Diff engine, session | Persistence layer (TBD) | Rewind preview tests incl. unsafe-file classification | **Adopt pattern** |
| **P2** | Session format versioning + migration chain | dsh | `session/session-format-v*` (§4.7) | Long-term session compat | High | M | Low | Persistence | Storage (TBD) | Round-trip + migration tests v(n)→v(n+1) | **Adopt pattern** |
| **P2** | Plan mode (`/plan` → explore w/ all tools → `exit_plan_mode` review; survives resume) | both | dsh plan-mode README; ZCode `plan-mode-policy.ts` (§4.7, §5.3) | User-controlled autonomy | High | M | Low | Permission modes | Command layer (TBD) | E2E: enter/approve/reject/resume flows | **Adapt** |
| **P3** | Fail-closed parallel-tool classifier | dsh | `pipeline.ts:105-114` | Deadlock-free parallelism | High | S | Low | Tool scheduler | Tool pipeline (TBD) | Classifier unit tests (throw→exclusive) | **Adapt concept** |
| **P3** | Windows ACL sandbox backend | dsh | `sandbox-windows-acl/*` (§4.8) | Real Windows confinement | Medium | L | Medium | Sandbox contract | Sandbox backend (TBD) | ACL denial tests on Win32 | **Adapt** (if needed) |
| **P3** | Subagent interop with external CLIs (claude-code/codex/acp) | dsh | `subagent/*` (§4.7) | Ecosystem reach | Medium | L | Medium | Subagent abstraction | Orchestration (TBD) | Contract tests vs external CLIs | **Investigate** |
| **P3** | PTC (programmatic tool calling) runtime | dsh | `ptc-runtime/*` (§4.7) | Token-efficient multi-tool ops | Medium | XL | High | Sandbox + tool bridge | Tool runtime (TBD) | Sandbox confinement tests for generated programs | **Investigate** |
| **P3** | Prompt-cache-aware section assembly (cacheHint) | ZCode | `builder.ts:32,66-79` (§5.6) | Latency + cost on cached prefixes | Medium | S | Low | Request builder | Context assembly (TBD) | Cache-hit assertions via provider stubs | **Adapt concept** |
| **Reject / do-not-import** | Workspace-escape-by-default path policy; Cordis kernel as a dependency; whole UI/RPC subsystems; ZCode generated registry table verbatim | — | §12; §14 | — | — | — | — | — | — | — | **Reject** |

Roadmap ordering follows dependencies (sandbox contract before PTC; permission layer before bash analysis; session events before durable inbox), not section numbers.

---

## 16. Proposed target architecture (generic — reconcile with §3)

```mermaid
flowchart LR
  subgraph Client["Surfaces (TBD per original)"]
    UI[CLI / Desktop / Web]
  end
  subgraph Core["Agent Core"]
    TM[Turn state machine\nphases + structured endings]
    INBOX[Durable input inbox\nfollowup / steer / inject]
    LOOP[Model step driver\nretry + sticky max-tokens]
    RECOV[Tool-result recovery]
    GUARD[Repeat-call guard]
  end
  subgraph Ctx["Context pipeline"]
    BUILD[Sectioned builder\ntoken estimates + cache hints]
    AUTO[Auto-compact\nusage-driven + circuit breaker]
    MICRO[Microcompact\nold tool results]
  end
  subgraph Tools["Tool layer"]
    REG[Typed tool registry\nfail-closed concurrency]
    PERM[Permission service\nrisk-typed + modes + alwaysAsk]
    BASH[Bash risk analyzer]
    EDIT[Edit guardrails\nread-state + staleness]
  end
  subgraph Iso["Isolation"]
    SANDBOX[Sandbox contract\nfail-closed modes + escalation]
    PATH[Path confinement]
  end
  subgraph Store["Durability"]
    LOG[(Event-sourced session log)]
    MIG[Format migrations]
    CKPT[Checkpoints + rewind]
    METER[Token/cost meter]
  end
  UI --> TM
  TM --> INBOX --> LOOP
  LOOP <--> BUILD
  BUILD --> AUTO --> MICRO
  LOOP --> REG --> PERM --> BASH
  REG --> EDIT
  REG --> SANDBOX
  PATH --> EDIT
  TM --> RECOV
  GUARD --> REG
  LOOP --> LOG
  INBOX --> LOG
  LOG --> MIG
  LOG --> CKPT
  LOOP --> METER
```

Essential (first): turn machine with structured endings, path confinement, repeat guard, edit guardrails, permission service, compaction stack. Optional (later): sandbox backends, PTC, subagent interop, checkpoint/rewind, session migrations. Boundary rule: **model-invisible durability (log) and model-visible behavior (prompts/tools) stay in separate modules** — dsh's key separation.

## 17. Test plan and acceptance criteria (for the implementation phase, after approval)

1. **Loop correctness**: unit tests for structured endings, sticky max-tokens, phase-guard violations; fault injection mid-tool-batch asserts recovered `tool/result` events.
2. **Loop prevention**: property test — N identical calls produce reminders at exactly the configured thresholds; denied calls counted; user interjection resets.
3. **Compaction**: golden tests of region selection, tool-pairing invariant (no orphaned call/result), image offload round-trip, breaker after 3 failures, microcompact savings ≥ threshold and recent-5 retention.
4. **Editing**: stale-mtime rejection, external-modification detection, no-op rejection, non-unique match, replace_all semantics, user-modified-input feedback text.
5. **Permissions**: mode × capability × rule matrix tests; `alwaysAsk` survives hook allow-override; Guarded mode asks once for high-risk roots.
6. **Path/sandbox**: escape attempts (`../`, absolute, symlinked dirs, UNC/Drive-letter variants on Windows) rejected or asked; sandbox unenforceable mode returns `SANDBOX_UNAVAILABLE`; escalation widens exactly one step.
7. **Cost**: meter projections against pricing fixtures; budget telemetry emitted per turn.
8. **Migration**: session round-trip across all format versions.
9. **Dynamic end-to-end runs** (deferred from §10 of the mission — requires the original harness + live credentials): the 10 mission workflows run N≥3 times each on identical models/settings; record tokens, wall time, tool calls, failure modes. **No performance claim in this report rests on these (not yet run).**

## 18. Risks, unresolved questions, and limitations

1. **Original harness unknown** — the single largest limitation; §3/§10/§15 integration points are templates. Implementation before baseline = guesswork.
2. **No runtime evidence** — all findings are static; performance/reliability scores are provisional (§2.3, §7).
3. **Coverage asymmetry** — dsh agent loop read nearly completely; ZCode's 1155-line `turn.ts`, 2162-line `subagent/runner.ts`, server/RPC, UI, and provider adapters were only partially read; their scores carry wider error bars.
4. **Unread supply-chain surfaces** — `vendor/`, `patches/`, and ZCode's `third-party/` were not audited for license conflicts or suspicious code; check before porting anything.
5. **dsh is a developer preview** — APIs may break; port algorithms, not interfaces.
6. **Windows-first user environment** — ZCode's permission layer was verified on code, not on a Windows host; dsh's Windows ACL backend is real code but untested here.
7. **Unanswered question**: whether the original harness is intended as a CLI, server+client, or plugin platform — this decides which reference's *architecture shape* (dsh's kernel, ZCode's ports) fits.

## 19. Source-code evidence index

Primary files read (path → role):
- dsh: `packages/core/agent-loop/src/agent.ts` (738) · `…/agent-loop/src/inbox.ts` (232) · `…/tools/src/pipeline.ts` (1-120 of 771) · `…/guard/repeat-tool-reminder/src/index.ts` (240) · `…/compaction/compaction-basic/src/index.ts` (1-90 of 476) · `packages/fs/tool-str-replace-editor/README.md` · `packages/sandbox/sandbox/README.md` · `packages/plan/plan-mode/README.md` · `packages/ptc-runtime/README.md` · root `package.json`, `LICENSE` · package listings of `core/llm/fs/shell/sandbox/guard/session/subagent/plan/goal/todo`.
- ZCode: `apps/zcode-cli/packages/core/src/agent/turn-machine.ts` (344, full) · `…/runtime/agent-runtime.ts` (1-110 of 743) · `…/permission/service.ts` (1-150 of 732) · `…/tool/handlers/edit.ts` (1-120 of 656) · `…/tool/path-policy.ts` (76, full) · `…/compact/policy.ts` (160, full) · `…/compact/microcompact.ts` (1-80 of 291) · `…/context/builder.ts` (1-70 of 381) · `…/runtime/methods/file-rewind.ts` (1-30) · `…/runtime/methods/steering.ts` (grep) · `bash-command-permission-policy.ts` (1-55) · root `package.json`, `LICENSE`, `mise.toml` · workspace listings.
- Working notes with full citation detail: [audit-notes/dsh-core.md](audit-notes/dsh-core.md), [audit-notes/zcode-core.md](audit-notes/zcode-core.md).

## 20. Final recommendations — decision brief

1. **Strongest architecture**: dsh — the event-sourced session log + per-agent plugin scopes give it verifiable correctness properties (resume, recovery, audit) that ZCode achieves only partially via ports and stores. ZCode's architecture is the better *product* shape (core runtime + server + clients).
2. **Strongest agent loop**: dsh (`agent.ts`): structured endings, tool-result recovery, sticky max-tokens, middleware waterfalls with strict proposal validation. ZCode's turn machine is cleaner to read but thinner on failure recovery.
3. **Context & large repos**: ZCode — usage-driven auto-compact, microcompact, budget-first window math, cache-aware assembly. dsh wins on compaction *integrity* (tool pairing, image offload, loop regression tests).
4. **Safest tool execution**: dsh by a wide margin (fail-closed sandbox + escalation + fail-closed parallelism), despite ZCode's superior *permission ergonomics*.
5. **Best editing workflow**: ZCode — staleness detection, no-op/ambiguity rejection, user-modified feedback; dsh's dual editor families are well designed but the observed guardrail depth is lower.
6. **What the original does better**: **unknown — pending §3.** Do not treat either reference as the default winner.
7. **Ten highest-value improvements** (provisional order): (1) workspace path confinement; (2) repeat-call guard; (3) edit guardrails (staleness map); (4) auto-compact policy stack w/ breaker + microcompact; (5) risk-typed permission service; (6) tool-result recovery; (7) fail-closed sandbox contract; (8) structured turn endings + sticky max-tokens; (9) compaction tool-pairing/image offload; (10) token/cost meter.
8. **Adopt conceptually, don't copy**: event-sourced session log, session format migrations, bash command registry generation, turn state machine phases, plan-mode UX, checkpoint preview classification, prompt-cache hints.
9. **Explicitly NOT to import**: Cordis as a hard dependency; ZCode's documented workspace-escape path policy (`path-policy.ts:36-39`); any whole UI/RPC/desktop subsystem; the PTC runtime (until sandboxing is proven); the verbatim generated bash registry table.
10. **Recommended implementation order**: hardening (paths, edit guardrails, endings) → loop reliability (recovery, repeat guard, sticky max-tokens) → context (compaction stack, meter) → permissions (risk model, bash analyzer) → isolation (sandbox contract, then backends) → advanced (checkpoints, plan mode, PTC, interop).
11. **Still needed before implementing**: the original repository + its baseline audit (§3); a decision on the original's architecture shape; runtime test runs (§17.9) with credentials; license audit of `vendor/`/`patches/` for any ported module.
12. **Target architecture**: §16 — model-visible behavior and durability separated; every capability above attached at a named seam.

### Go/No-Go per P0 and P1 (conditional on baseline confirmation)

| Item | Call |
|---|---|
| P0 — workspace path confinement | **GO** (if original lacks it; trivially justified by the documented failure mode) |
| P0→P1 — fail-closed sandbox contract | **GO** for the contract + policy; **HOLD** OS backends until platform matrix is chosen |
| P1 — repeat-call guard | **GO** |
| P1 — tool-result recovery | **GO** (requires event-log seam; if original has no event log, do a lighter in-memory recovery first) |
| P1 — edit guardrails | **GO** |
| P1 — auto-compact + microcompact policy | **GO** |
| P1 — risk-typed permission service | **GO** (largest of the P1s; schedule after the loop work) |
| P1 — bash command analyzer | **CONDITIONAL GO** — only if the original gates shell commands; otherwise defer with the permission service |

---

*Analysis only. Nothing was implemented, modified, installed, or committed in any repository. Implementation awaits the original harness baseline and explicit approval.*
