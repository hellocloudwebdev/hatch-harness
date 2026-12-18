# AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md

**Minimal, dependency-aware implementation sequence for the AI Desktop repository, derived from the evidence-backed adoption matrix**

**Rev 2 — 2026-10-31.** Status: PROPOSED — execution requires explicit user approval per the audit prompt's Phase 4 rules. Nothing in this plan has been implemented.
Baseline: `AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md` rev 2 (2026-10-31, 6-agent verified) — every change below cites its matrix item.
Repo: `D:\SCAN\wp plugin\ai-desktop` @ `3c648cef` (main, clean tree). All paths relative to repo root unless absolute.
Rev-2 deltas from rev 1: new **CS-1.1b** (dead-code permission matchers), CS-2.2 gains atomic-rename requirement, CS-2.5 explicitly names the `respond()` input-drop fix, new **Gate 5** for the subagent decision (matrix row 15), Gate 4 items unblocked (rev-1 left them "pending classification").

---

## 0. Ground rules (from the audit prompt's Phase 4)

1. One small, reviewable change set (CS) at a time; one commit/PR per CS; never mix security and feature changes.
2. Tests are added or fixed **before** broad refactoring; no "fixed" claim without a reproduced test run.
3. Additive event-schema changes only, with an upcaster path, so existing journals stay readable.
4. Behavior switches that change product semantics (execution posture, steering queue, subagents) ship behind explicit user decisions (Plan 46 proposal).
5. Every CS ends with the standard gate: `pnpm test && pnpm typecheck && pnpm lint && pnpm architecture:check && pnpm security:check` (root `package.json`). Per-package iteration: `pnpm --filter @ai-desktop/<pkg> test`. This is a Windows-first machine — the symlink tests currently skipped on win32 (`path-policy.test.ts:59-60`) finally run here; keep them running.

---

## 1. Prerequisite decision (does not block Gates 1–2)

**Decision #0 — stack ratification** (Matrix §5). Gates 1–2 harden existing TS code and are valid under either outcome. Gates 3–5's *new subsystems* (steering inbox, Context Engine, metering, subagents) start only after the user picks Option 1 (ratify Electron/TS — recommended) or Option 2 (Rust/Tauri rebuild, where this plan becomes the port backlog). Nothing below assumes Rust.

---

## 2. Gate 1 — P0 security invariants (smallest first)

### CS-1.1 Fix the session-policy project leak (Matrix §3.2, P0) — verified by two independent auditors
- **Change:** `packages/permissions/src/core/default-permission-manager.ts` — `listActivePolicies(projectId)` (`:453-481`) must filter `_sessionPolicies` by the same projectId the check is evaluated for (~1 line + types). Defense in depth: `matchesPolicy` (`permission-policy.ts:102-145`) also honors `policy.projectId` when present.
- **Tests (before fix, red):** in `permission-manager.test.ts` add `"session policy granted in project A does not authorize project B"`; keep `"evaluates session policies in-memory without database hit"` green with matching projectIds.
- **Rollback:** revert one commit. **Gate:** permissions suite green; matrix §3.2 P0 closed.

### CS-1.1b Fix the dead-code capability matchers (Matrix §3.2, new rev-2 P1)
- **Change:** make the real agent path and the matcher agree — either (a) `coding-tools.ts:229-245` passes capability `"execution"` / `"filesystem"` with the command/path in `resource` (restoring `matchesExecutionCommand`/`matchesFilesystemPath`), or (b) `permission-policy.ts:120-136` branches on the actual capability IDs (`"execution.run"`, `"filesystem.read"`, …). Prefer (a) — it keeps one matching surface. Add a regression test that asserts structured matching runs **through the real `CodingToolExecutor` path**, not a synthetic `check()` (the existing unit tests cover dead code — that is how this survived).
- **Tests:** route a `builtin:execution.run` and a `builtin:filesystem.read` through `CodingToolExecutor` with crafted policies; assert the structured matcher branches execute; assert a command-scoped deny beats a broad allow on the real path.
- **Rollback:** trivial revert. **Gate:** permissions + desktop agent suites green.

### CS-1.2 Wire untrusted-content framing + stop memory→systemPrompt elevation (Matrix §3.14, rev-2 Critical)
- **Change (5 files):**
  1. `packages/mcp/src/core/mcp-tool-executor.ts:250-258` — call the already-existing `frameMcpContent()` (`ai-core/src/mcp-capabilities.ts`) on returned content before surfacing.
  2. `apps/desktop/src/main/agent/coding-tools.ts` (`:338, 393`) — wrap `builtin:filesystem.*` and `builtin:execution.run` outputs with the same untrusted framing.
  3. `packages/ai-core/src/content.ts` — additive optional `provenance` field on content parts (`user | repo | web | tool | memory | system`); old journals stay valid (zod optional).
  4. `apps/desktop/src/main/chat/chat-service.ts:341-348` — stop appending memory text to `systemPrompt`; inject as a data-tier content part carrying `provenance: "memory"`.
  5. `packages/agent-runtime/src/runtime/agent-runtime.ts:554-557` — same change on the agent path.
- **Tests:** extend `pr46-prompt-injection.test.ts` from the unit helper to the real executor path; framing assertions in `coding-tools.test.ts`; a structural boundary test in `pr46-agent-tool-boundary.test.ts` asserting memory text is *not* concatenated into the system prompt.
- **Rollback:** additive; revert per commit. **Gate:** mcp, agent-runtime, chat suites green.

### CS-1.3 Path hardening: TOCTOU, Windows matrix, provider cwd containment (Matrix §3.1)
- **Change (3 files):**
  1. `path-policy.ts` — revalidate-at-use: after `resolveWorkspacePath`, re-`realpathSync` the nearest existing ancestor and re-check `isWithin` immediately before `readFileSync`/`writeFileSync`; prefer fd-pinned access where Node allows; keep the `ResolvedWorkspacePath` signature so callers don't change.
  2. `local-sandbox-provider.ts:81-94` — enforce `request.workingDirectory` containment inside `session.workspacePath` at the provider boundary (defense in depth; upstream check at `coding-tools.ts:360` stays).
  3. New `path-policy.windows.test.ts` — junctions (`mklink /J`), UNC forms (`\\localhost\c$\...`), device paths (`\\?\`), drive-relative paths, 8.3 short names, case variations; enable the skipped symlink cases on this machine.
- **Rollback:** revalidation is additive. **Gate:** filesystem + execution suites green on win32.

### CS-1.4 Execution posture (Matrix §3.2(f), §4-D7) — **user decision required before code**
The default `LocalProcessSandboxProvider` executes approved commands directly on the host with no OS confinement (rev-2: confirmed `isAvailable()` returns true unconditionally and discards `networkAllowed`/`readOnlyWorkspace`); `DockerProvider` exists but is unwired (`index.ts:488-490`). Options:
- **(a) Recommended:** wire `DockerProvider` for `builtin:execution.run` when Docker is reachable (non-root, read-only mounts, restricted network — already implemented in `docker-provider.ts`), fail **closed** to `requires_user` when unavailable; keep `LocalProcessSandboxProvider` for explicitly approved interactive sessions only. Add a `SANDBOX_UNAVAILABLE`-style explicit state (dsh's fail-closed contract is the reference).
- **(b)** Keep host spawn as default and document it as the explicit product posture (Plan 16 requires the posture be explicit either way).
- **Change if (a):** `index.ts:488-490` (provider selection), `default-execution-manager.ts` (availability probe + fail-closed routing), `sandbox-provider.ts` (capability declaration). Tests with a fake provider for both routes + an explicit "Docker unavailable → requires_user, zero host spawn" test.

---

## 3. Gate 2 — P1 execution correctness

### CS-2.1 Honest, sticky terminal outcomes (Matrix §3.7) — smallest, highest trust payoff; converged finding of 3 rev-2 auditors
- **Change:** `agent-runtime/src/runtime/types.ts` (`AgentTaskResult` gains sticky `budget_exhausted`) and `agent-runtime.ts:507-511` — iteration-budget exhaustion (default cap 12, `:100`) resolves `budget_exhausted`, never `completed`; `_driveGraph:325` and `_settleTask:196-201` propagate it; `ai-core/src/events.ts` terminal payloads gain additive `code?: string`.
- **Also fix the broken test:** `react-loop.test.ts:78-94` ("marks the node failed when a non-transient tool error occurs") never injects the error and asserts `completed` — make it inject and assert `failed`.
- **Tests (new):** sticky test — node exhausts budget after earlier transient-retry steps; later healthy step must not downgrade; assert final status `budget_exhausted` and exactly one terminal event.
- **Rollback:** trivial revert. **Gate:** agent-runtime suite green.

### CS-2.2 Edit guardrails: targeted-replace tool + staleness gate + atomic writes (Matrix §3.4)
- **Change (4 files):**
  1. `filesystem-tool-backend.ts` — new `editFile(root, path, {oldString, newString, replaceAll?})`: no-op rejection, zero/multi-match rejection (unless `replaceAll`), unified diff hunks in the result; reuse `resolveWorkspacePath`.
  2. Read-state map + freshness: record (mtimeMs, size, sha-256) at every successful `filesystem.read`/`editFile`/`writeFile` per conversation; before any mutation compare against current stat — mismatch → structured `STALE_FILE` error ("modified since read — re-read before editing").
  3. **All model-path writes become atomic**: write temp file in the same directory → fsync → rename (today `:152` is a direct `writeFileSync` that can truncate on crash).
  4. `ai-core/src/coding.ts` declare `builtin:filesystem.edit` (risk `medium`); `coding-tools.ts` register + route it; correct `pr-41-advanced-coding-workspace.md` (the `EXTERNAL_MODIFIED` claim protects UI saves only — until this CS).
- **Tests:** stale write rejected after external modification; same-size/same-mtime/different-content (hash catches it); no-op rejected; ambiguous rejected; `replaceAll` honored; hunk output; edit without prior read → structured error; crash-during-write leaves no truncated file.
- **Rollback:** new tool additive; staleness gate behind flag `agent.edit.stalenessGate` default on. **Gate:** agent + ai-core suites green.

### CS-2.3 Repeat-call loop guard (Matrix §3.5)
- **Change:** new `agent-runtime/src/runtime/guards/repeat-call-guard.ts` — dsh algorithm reimplemented (MIT): key = tool name + deep-key-sorted canonical JSON of args; thresholds `[3, 5, 8]`; escalating reminders; counts in post-execute so **denied calls count**; reset on user-sourced input (full semantics with CS-2.5; until then reset on task start). Fail-loud config validation. Wire into `_runNode` around `:441-505`; threshold 8 terminates `failed` with code `LOOP_DETECTED` (pairs with CS-2.1).
- **Tests:** reminders fire at exactly [3,5,8]; arg-order canonicalization; denied calls counted; different-args don't chain; user input resets; config validation throws on empty/duplicate thresholds.
- **Rollback:** additive, config-gated. **Gate:** agent-runtime suite green.

### CS-2.4 Tool-batch partial results, unknown outcomes, class-aware retry (Matrix §3.6)
- **Change (5 files):**
  1. `agent-runtime.ts:441-505` — continue the batch after a non-transient tool failure: persist each result/failure, feed **successes + the failure** back for another model turn; fail the node only if the recovery turn also fails or budget exhausts.
  2. Structured tool history: stop stringifying results into the transcript (`:501-503, 540-547`) — emit canonical `tool_call`/`tool_result` content parts (prerequisite for CS-3.3 pairing; reduces CS-1.2 injection surface).
  3. `ai-core/src/projections/task-graph.ts` — fold `tool.call.started/completed/failed`: last-started-without-terminal projects **`interrupted`** (additive to `TaskNodeStatus`) — never silently `active`, never fabricated `completed`.
  4. `types.ts` — node status gains `unknown_outcome` for may-or-may-not-have-completed operations; reconcile, don't re-run.
  5. Idempotency classes: `ToolDefinitionSchema` gains `idempotency: "idempotent" | "non-idempotent" | "unknown"` (default `unknown`); retry at `:620-645` auto-reruns only `idempotent` tools. Declare builtins honestly: filesystem read/search/git stage = idempotent; write/edit/execution = non-idempotent.
- **Tests:** fault-injection — throw inside `FakeToolInvoker` after tool A succeeded; assert A's result reaches the model and B's failure is visible; kill-replay — journal with `tool.call.started` and no terminal event projects `interrupted` and never auto-retries a non-idempotent call.
- **Rollback:** batch continuation behind `agent.batch.continueOnFailure` (default on after review). **Gate:** agent-runtime + ai-core suites green.

### CS-2.5 Durable steering inbox & sequential turns (Matrix §3.8) — split in two
- **CS-2.5a Queued follow-ups (fixes the `DuplicateSequenceError` race):** `chat-service.ts:282-406` — while a stream is active, persist the incoming message as durable event `message.queued` **before** acknowledging; dequeue in order on terminal event; no concurrent provider calls per conversation. Projection folds `message.queued`. Tests: N messages during an active fake stream → zero duplicate-sequence errors, strict FIFO, all survive simulated crash before consumption.
- **CS-2.5b Steer/inject channels + the input-drop fix:** channel metadata (`followup` = next turn + wake; `steer` = next step + wake; `inject` = next step, no wake); **`AgentRuntime.resumeTask(taskId)` gains an input payload and `background-task-service.ts:528-530` stops dropping the user's answer** — today the input is validated, persisted, announced, then discarded before reaching the agent. Validated fold on replay (duplicate pending-ID rejection, corrupt splice history rejected with offending seq). Tests: steering mid-task changes the next step; inject while idle does not wake; corrupt-splice rejection; **background-task answer reaches the node transcript**.
- **Rollback:** flag `chat.sequentialTurns` (default on). **Gate:** chat + agent-runtime + projections suites green.

### CS-2.6 Startup reconciliation + journal durability (Matrix §3.8a/d/e)
- **Change (4 files):**
  1. `index.ts:1562-1589` — after `db.initialize()`, reconciliation pass: conversations whose last stream event has no terminal event get `message.failed` with `code: "INTERRUPTED_BY_RESTART"`; call the already-implemented `recoverUnfinishedOnStartup()` (`background-task-service.ts:596` — exists, tested, never called).
  2. `prisma-event-repository.ts` — `appendBatch(events)` in a Prisma `$transaction`; switch terminal-event sequences to it.
  3. `chat-service.ts:471, 490, 514, 532` — replace empty `catch {}` around terminal-event appends with bounded retry + surfaced degradation.
  4. `ai-core/src/events.ts` — `EventUpcaster` registry; `prisma-event-repository.ts:113-118` — one schema-invalid event quarantines instead of failing the conversation read.
- **Tests:** abrupt-kill simulation (journal ending in `message.started` + deltas → boot → `failed/INTERRUPTED_BY_RESTART`); appendBatch atomicity; poisoned-event isolation; recovery wiring test.
- **Rollback:** additive. **Gate:** storage + ai-core + desktop suites green.

---

## 4. Gate 3 — P1 context reliability

### CS-3.1 Decomposed usage extraction (Matrix §3.9)
- `anthropic/translate-stream.ts:71-74, 191-193` + `gemini/translate-stream.ts:95-99` — extract `inputTokens, outputTokens, cacheReadTokens, cacheWriteTokens, reasoningTokens` (additive optional fields on `MessageCompletedEventSchema`; `totalTokens` kept). `agent-service.ts:95-97` — propagate into task/node events instead of discarding.
- Tests: translation suites with cache/reasoning fixtures; zero-value absence tolerated.

### CS-3.2 Input budget preflight (Matrix §3.9)
- New `ai-core/src/context/budget.ts` (pure functions): `inputBudget = contextWindow − maxOutputTokens − reserve` from `models.ts:44-45`; estimation with recorded provenance (`estimate | provider-reported`); checked in `chat-service.ts:327-335` and `agent-service.ts:81-85` before dispatch; overflow → CS-3.3, never an overflowing request.
- Tests: budget property tests; overflow triggers the compaction path (fake estimator).

### CS-3.3 Compaction: micro + macro + breaker + media offload + disk spill (Matrix §3.9)
- New `ai-core/src/context/compact/` — ZCode policy functions ported (Apache-2.0, preserve NOTICE): microcompact clears old tool results keeping the 5 most recent with ≥256-token savings; macro summarization via the provider seam (cheaper model); pairing invariant by construction (structured parts from CS-2.4); breaker stops after 3 consecutive failures; media offload replaces old base64 parts with artifact references + re-hydration round-trip; **oversized tool output spills to a disk artifact at ~50 KB returning preview + artifact reference** (Plan 12 / RQ-16), replacing the 256 KB in-memory truncation at `local-sandbox-provider.ts:208-216`.
- Tests: pairing invariant (no orphan tool_call/result), breaker after 3 failures, min-savings threshold, offload round-trip, spill round-trip, golden fixture of an oversized history.
- **Dependency:** CS-2.4 (structured parts) and CS-3.2 (budget source).

### CS-3.4 Prompt-cache hints (Matrix §3.9) — optional, provider-specific
- `anthropic/translate-request.ts` — `cache_control: {type:"ephemeral"}` on the stable system/steps prefix when enabled; benchmark before claiming savings.

---

## 5. Gate 4 — P2 correctness & product quality

- **CS-4.1 Checkpoint barrier + rewind preview** (Matrix §3.11, now evidence-complete): per-mutative-batch `MutationRecoveryBarrier` (auto checkpoint via git — `agent-runtime.ts` gains the hook; Plan 19 P0 invariant), then previewed rewind: classify affected files safe/unsafe/ignored (ZCode `file-rewind.ts` pattern), detect user-modified-since-checkpoint conflicts, never overwrite later user edits; **replace destructive `GitService.discard()` (`git-service.ts:554-595`) with a preview-backed restore**; session rewind separate from workspace rewind.
- **CS-4.2 Completion verification** (Matrix §3.12): verifier pass in the Agent/Task lifecycle gathering deterministic evidence (tests/build/typecheck exit codes, changed-file diff via the existing git diff surface), criteria marked `verified | failed | not_verified`; completion never claimed past failed/unrun checks. Hard dependency: CS-2.1.
- **CS-4.3 Token/cost metering + enforceable budgets** (Matrix §3.10): usage projection aggregated from decomposed events (CS-3.1); pricing populated in model catalogs; per-conversation/project budgets with warn → pause-for-approval → stop, enforced by the coordinator; estimates labeled estimated.
- **CS-4.4 Replayable trajectory regression suite** (Matrix §3.13): scripted FakeModel traces for permission wait/resolution, mid-turn steering, partial batch failure, stale-edit rejection, compaction, loop guard, crash recovery — asserting state transitions and durable-event invariants, not model prose.
- **CS-4.5 Plan 46 ADR landing:** approved ADRs (D1–D8) recorded in `docs/decisions/` as ADR-018…025.

---

## 6. Gate 5 — Subagent decision (Matrix row 15, new)

- **CS-5.0 Decision (Plan 46 D8, user choice):** build the Plans 24–26 subagent foundation now, or defer explicitly (the product currently has none; the spec's R0 "foundation subagent path" is P0 in Plan 02).
- **CS-5.1 If build:** coordinator (depth cap ≤2 enforced in code, not convention), `SubagentEnvelope` with coordinator-enforced token/time budgets, structured-result-only contract (no transcript leak), child actors as in-process task graph nodes with restricted tool allow-lists. dsh `child-agent.ts` is the behavioral reference. Effort L; strictly after CS-2.x (a loop guard and honest terminals are prerequisites — a subagent without them multiplies the failure modes).

---

## 7. Fixtures to build (shared across gates)

| Fixture | Location | Used by |
|---|---|---|
| Adversarial path corpus (junction, UNC, `\\?\`, drive-relative, NUL, 8.3) | `apps/desktop/src/main/agent/__tests__/fixtures/paths/` | CS-1.3 |
| Shell corpus (wrappers, compounds, PowerShell equivalents) | `packages/permissions/src/__tests__/fixtures/commands/` | later shell classifier (out of scope this plan) |
| FakeModel scripted trajectories (multi-step, tool-batch, failure injection) | extracted to `@ai-desktop/test-fixtures` | CS-2.x, CS-4.4 |
| Journal fault injection (append throws, torn batches, poisoned events, SIGKILL) | `packages/storage/src/__tests__/fixtures/` | CS-2.6, CS-4.4 |
| Oversized-history golden (messages + tool parts + base64 image) | `packages/ai-core/src/context/__tests__/fixtures/` | CS-3.3 |

## 8. Test command matrix

| Scope | Command |
|---|---|
| Everything (gate) | `pnpm test` (= `turbo run test && vitest run`) |
| One package | `pnpm --filter @ai-desktop/<pkg> test` |
| Types / lint / boundaries | `pnpm typecheck && pnpm lint && pnpm architecture:check && pnpm security:check` |
| Formatting gate | `pnpm format:check` |
| Windows-specific suites | same commands on this machine (win32) — keep `path-policy.test.ts` symlink cases enabled |

## 9. Rollback strategy

- One commit/PR per CS; `git revert` restores prior behavior; no CS rewrites history.
- Event-schema changes additive-optional with an upcaster registry (CS-2.6) — old journals stay readable after every rollback.
- Behavior switches carry flags: `agent.edit.stalenessGate` (CS-2.2), `agent.batch.continueOnFailure` (CS-2.4), `chat.sequentialTurns` (CS-2.5a), Docker routing (CS-1.4a). Defaults flip to on only after their suites are green on review.
- Prisma migrations in this plan are additive; none drop data; the `prisma/dev.db`-copy provisioning gap is fixed inside CS-2.6 (migrations run at boot).

## 10. Explicitly out of scope (this plan)

- Rust/Tauri rewrite (Decision #0 Option 2 — separate plan if chosen).
- PTC runtime, external-CLI subagent interop, richer workflow orchestration (Plan 45's later-only research gate).
- Shell risk classifier build-out (Matrix §3.3): scheduled **after** Gates 1–2 land and the execution posture (CS-1.4) is decided.
- Any UI redesign; any change to the locked dependency DAG (`architecture:check` must stay green throughout).

---

*No code has been written, modified, or committed. Execution begins only on explicit user approval, one change set at a time, tests first.*
