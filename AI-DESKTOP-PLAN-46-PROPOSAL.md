# AI-DESKTOP-PLAN-46-PROPOSAL.md

**Additive decision-record proposal under Plan 45 change control — semantic additions and ratifications the implementation needs**

Rev 2 — 2026-10-31 · Status: **PROPOSED** — nothing here silently amends Plans 01–45; each item below is an explicit ADR for user review. Evidence base: `AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md` rev 2 (2026-10-31, 6-agent verified at repo HEAD `3c648cef`).

Plans 01–45 already own most semantics the implementation needs. This proposal exists because eight implementation realities either contradict a locked clause or require new event/type semantics that no locked plan names. Each is written in the plans document's own decision-record format. Only D1 and D7 are genuinely contentious; D2–D6 and D8 implement the *spirit* of locked plans on the implemented stack.

---

## D1 — Stack ratification: Electron/TypeScript is the implementation architecture

**Decision:** Ratify the shipped stack (Electron 44 + TypeScript monorepo + Prisma/SQLite) as the implementation architecture; supersede the stack clauses of Plans 03–05 (Rust `core-engine` sidecar, Tauri v2 shell, Rust-generated shared types) — and the JSONL-journal form factor of Plan 20 (SQLite `events` table is the canonical store; projections rebuild from it) — for implementation purposes, while retaining their *boundary semantics* (headless-domain packages with zero Electron imports; typed IPC; append-only sequence-unique journaling; rebuildable projections). Plans 09–42 remain the behavioral contract, implemented in TypeScript. Ratification also explicitly accepts the current single-process topology (agent runtime inside the Electron main process, no `utilityProcess` isolation) until a later ADR changes it.

**Why:** The Electron decision (ADR-001, 2026-09-05, PR1) predates the sealed spec (October). PR1–PR47 shipped ~445 source files, 253 test files, 17 ADRs, a mechanically enforced constitution, and a working multi-provider desktop app. A Rust/Tauri rebuild discards all of it for stack identity, not behavioral gain. Plan 45 permits reopening a locked decision with a documented reason — the timeline and shipped investment are that reason. Rev-2 verification confirmed the divergence is form-factor, not semantics: journaling, sequence uniqueness, and rebuildable projections all conform behaviorally.

**Selected from:** existing repository state + ADR-001 + Plans 03–05 + rev-2 architecture-conformance audit.

**Alternatives considered:** (a) Enforce the seal — freeze TS, rebuild in Rust/Tauri; rejected as the default recommendation because every behavioral gap in the adoption matrix (steering, context, verification, guardrails) must then be built twice. (b) Hybrid — Rust sidecar for sandbox/paths only; rejected for now: no current code needs native confinement beyond what CS-1.3 delivers; revisit only if the execution posture (D7) demands kernel-level isolation.

**Advantages:** all remaining adoption work (Gates 1–4) proceeds on living code; the matrix's P0/P1 items are stack-independent.
**Drawbacks:** the sealed spec's stack clauses (process diagram, typegen-from-Rust, sub-millisecond framing targets, JSONL/zstd generations, torn-tail file repair) become aspiration/historical record, not contract; Electron's Chromium memory profile vs the spec's sub-100 MB idle targets is accepted; SQLite-only storage means journal durability rests on SQLite's WAL guarantees rather than an append-only file.
**Constraints:** domain packages must stay Electron-agnostic (already mechanically enforced: `architecture:check`, `security-check.mjs`); renderer stays sandboxed behind preload IPC; any future Tauri migration reuses the domain packages unchanged.
**Future migration path:** if kernel-level confinement (D7 option c) is ever required, a Rust sandbox sidecar can be added behind the existing `SandboxProvider` port without re-platforming the UI; a JSONL export/generation layer can be added behind `EventRepository` without changing projections.
**Status:** PROPOSED — user decision (Decision #0 in the matrix).

---

## D2 — Permission model: additive mode layer, `Forbidden`, mandatory-ask, modified-input approval

**Decision:** Keep the implemented 5-dimension evaluator and its four grant scopes (`allow_once | allow_session | allow_project | deny`) as the enforcement substrate, and add the locked spec's semantics on top:

1. **UX modes** `Plan | Build | Edit | Full` as a *layer* that bounds what the evaluator may auto-approve per mode; `Unsandboxed` remains a separate explicit session posture, never silently persisted.
2. **`Forbidden`** as a decision kind distinct from `deny`: not reachable by any approval, grant, or revocation; reserved for hard boundaries (e.g. secrets exfiltration paths, sandbox-escape attempts).
3. **`alwaysAsk`** as a structural capability flag that project rules, broad grants, hooks, and plugins cannot clear (ZCode-proven pattern).
4. **`modifiedInput`** on `PermissionResolveCommand` (`packages/shared/src/ipc-contract.ts:468-474`): the approval UI may let the user inspect/edit the proposed arguments; the edited arguments are what execute and what log (today the runtime replays the frozen original input verbatim, `agent-runtime.ts:410-412`).
5. Tool-declared risk metadata on `ToolDefinition` (`packages/ai-core/src/tools.ts:33-41`) replacing ad-hoc per-call-site risk (`coding.ts:44-55` vs `default-execution-manager.ts:89` currently disagree on the same tool).

**Why:** the matrix (§3.2) classifies the current model `Conflicting with locked spec`: a broad `allow` silences every prompt at any risk; no non-overridable class exists; approvals are binary. The evaluator core itself is strong and tested — replacing it would discard working security code. (The two *bugs* in this area — session leak, dead-code matchers — are CS-1.1/CS-1.1b fixes, not ADR material.)

**Alternatives considered:** replace with ZCode's service wholesale — rejected (couples to ZCode contracts); do nothing — rejected (fails the locked contract and the acceptance tests in the reconciliation plan §3 B2).

**Constraints:** mode layer must compose with, not replace, grant scopes; `Forbidden` requires a migration rule for existing stored `deny` policies (they stay revocable denies; nothing becomes Forbidden retroactively).
**Future migration path:** mode definitions become data (policy version + provenance), enabling per-project mode defaults.
**Status:** PROPOSED.

---

## D3 — Terminal outcome taxonomy: sticky `budget_exhausted`, `interrupted`, `unknown_outcome`, structured codes

**Decision:** Extend `AgentTaskResult` (`agent-runtime/src/runtime/types.ts:66-70`), `TaskNodeStatus` (`:26-34`), and terminal event payloads (`ai-core/src/events.ts`) with: `budget_exhausted` (sticky — later steps can never downgrade it; budget = step/token/time), `interrupted` (process death / crash reconciliation), `unknown_outcome` (may-or-may-not-have-completed; reconciliation required, never fabricated), and additive `code?: string` structured error codes on `message.failed`/`task.failed`.

**Why:** today iteration-budget exhaustion (default cap 12, `agent-runtime.ts:100`) is marked `completed` (`:507-511` — the rev-2 audit's most-converged finding) and crashed turns stay `streaming` forever — both violate the locked requirement that a budget-limited outcome ends with a durable, honest reason (reconciliation plan §3 B4/B11; dsh sticky max-tokens is the reference behavior).

**Alternatives considered:** overload `failed` with codes only — rejected: `budget_exhausted` vs `failed` carry different UX (resume offer vs error), and stickiness needs a distinct state to be testable.
**Constraints:** additive to zod schemas (optional fields); projections tolerate old journals without the fields.
**Status:** PROPOSED.

---

## D4 — Durable steering inbox: `message.queued` with channel semantics

**Decision:** Introduce an additive event kind `message.queued { channel: followup | steer | inject }` and per-conversation sequential turn execution: followup = next turn + wake; steer = next step + wake; inject = next step without waking an idle run (locked Plans 07/09; dsh inbox is the reference). The fold is validated on replay (duplicate pending-ID rejection; corrupt splice history rejected with the offending sequence). `AgentRuntime.resumeTask` gains an input payload so background-task answers stop being discarded (`background-task-service.ts:528-530` — rev-2 confirmed the user's typed response is validated, persisted, announced, then dropped before reaching the agent).

**Why:** concurrent messages currently race the live stream for the next sequence and one side aborts (`DuplicateSequenceError`); user input is lost on crash between receipt and append; background-task answers never reach the agent.

**Alternatives considered:** in-memory queue only — rejected (loses steering on crash, the exact failure the plan forbids).
**Constraints:** turns execute strictly FIFO per conversation; the flag `chat.sequentialTurns` gates rollout.
**Status:** PROPOSED.

---

## D5 — Content provenance fields + event-schema upcaster registry

**Decision:** Add an optional `provenance` field to canonical content parts (`ai-core/src/content.ts`) with source classes `user | repo | web | tool | memory | system`; create the `EventUpcaster` registry (schemaVersion N → N+1 transforms) so future event evolution (this proposal's new kinds among them) upcasts instead of failing reads. Single schema-invalid events quarantine rather than blocking a whole conversation (`prisma-event-repository.ts:113-118`). Memory context is injected as data-tier content with `provenance: "memory"`, never concatenated into `systemPrompt` (`chat-service.ts:341-348`; `agent-runtime.ts:554-557` — rev-2 Critical).

**Why:** Plan 42's untrusted-content boundary is currently only structural at the permission layer; the prompt layer has no provenance (matrix §3.14), and schemaVersion is frozen at 1 with zero upcasters — the first schema change would brick old journals' readability. The memory-elevation path means indirect prompt injection in repo/web files achieves permanent root instruction authority.

**Alternatives considered:** string-prefix framing only (no schema field) — rejected: framing is advisory; provenance must travel with the content type to be enforceable at assembly time.
**Constraints:** upcasters are pure functions with tests; v1 journals must project identically after upcast.
**Status:** PROPOSED.

---

## D6 — Tool idempotency classes + structured tool-call/result history

**Decision:** `ToolDefinitionSchema` gains `idempotency: "idempotent" | "non-idempotent" | "unknown"` (default `unknown`, fail-closed to explicit recovery decisions); agent history replaces transcript stringification (`agent-runtime.ts:501-503, 540-547`) with canonical `tool_call`/`tool_result` content parts; `projectTaskGraph` folds `tool.call.*` events so crash-after-side-effect reconciles instead of hanging as `active`; batch execution continues past a peer failure so completed results reach the model for recovery.

**Why:** the single regex-driven auto-retry currently re-executes mutating tools on transient-looking errors (matrix §3.6); stringified history breaks compaction pairing (Plan 12), injection framing (D5), and replay reconciliation (Plan 20/23); fail-fast batches strand completed peer results.

**Alternatives considered:** whitelist-based retry (builtins only) — rejected: MCP/plugin tools need the declared class.
**Constraints:** retry budget stays 1 for idempotent tools; non-idempotent unknown-outcome operations require user/verifier reconciliation before any re-run.
**Status:** PROPOSED.

---

## D7 — Execution posture: explicit, fail-closed sandboxing for `execution.run`

**Decision (requires user choice):**
- **(a) Recommended:** `builtin:execution.run` executes inside `DockerProvider` (already implemented: non-root, read-only mounts, restricted network, CPU/memory/PID limits — `packages/execution/src/docker/docker-provider.ts`) when Docker is reachable; **fail closed** to `requires_user` when it is not — never a silent fallback to host spawn. `LocalProcessSandboxProvider` remains for explicitly approved interactive/terminal sessions only, labelled as the unsandboxed posture.
- **(b)** Keep host spawn as default and record it as the explicit product posture (Plan 16 demands the posture be explicit either way). Rev-2 evidence sharpens the stakes: `isAvailable()` returns true unconditionally, `networkAllowed`/`readOnlyWorkspace` are discarded, and the provider performs no containment of its own (`local-sandbox-provider.ts:31, 89-94`).
- **(c)** Longer term (only if (b) is chosen and kernel confinement is later required): a Rust confinement sidecar behind the `SandboxProvider` port (dsh's fail-closed `SANDBOX_UNAVAILABLE` contract is the reference).

**Why:** approval currently implies unconfined host execution (`index.ts:488-490` hardwires `LocalProcessSandboxProvider`), and shell classification does not exist (matrix §3.3) — so risk-informed routing is impossible today. Plan 16 requires fail-closed behavior: a backend failure must never become unconfined execution.

**Constraints:** Docker availability probe cached with TTL; Windows/Docker Desktop specifics tested; the probe failure mode is `requires_user`, not `deny` (the user may still approve host execution explicitly under posture (b)-like semantics).
**Status:** PROPOSED — user decision.

---

## D8 — Subagent scope: build the Plans 24–26 foundation, or defer explicitly (new, rev 2)

**Decision (requires user choice):** The implementation has **no subagent machinery at all** — no `SubagentCoordinator`, no depth caps (≤2), no coordinator-enforced token/time budgets, no structured-result-only child contract (matrix row 15). Yet Plan 02 marks the "foundation subagent path" as **P0**, and Plans 24–26 specify it in full.
- **(a) Build now (recommended only after Gates 1–2 land):** coordinator with code-enforced depth caps, `SubagentEnvelope` with coordinator-enforced budgets, structured-result-only reporting, child actors as restricted tool-allow-listed task nodes (dsh `child-agent.ts` is the behavioral reference; effort L).
- **(b) Defer explicitly:** record subagents as a documented deviation from Plan 02's P0 until a later phase, so the product's claims match its capabilities.

**Why:** silently missing a P0 locked requirement is worse than either resolving it or recording the deviation. A loop guard (CS-2.3) and honest terminals (CS-2.1) are prerequisites — a subagent layer without them multiplies the already-confirmed failure modes.

**Alternatives considered:** bolt a minimal delegation path onto the current runtime immediately — rejected: it would ship the loop/budget/terminal gaps into a second execution layer.
**Constraints:** if built, budgets are enforced by the coordinator (not advisory prompt text); results are structured, never transcript leaks.
**Status:** PROPOSED — user decision.

---

## What this proposal deliberately does NOT do

- Does not reopen Plans 09–42's behavioral contracts — D2–D6 implement them.
- Does not import Cordis, dsh's session implementation, ZCode's RPC/UI, or the verbatim bash registry (unchanged rejections).
- Does not schedule PTC or external-CLI subagent interop (later-only research gate).
- Does not change the dependency DAG; `pnpm architecture:check` must stay green after every ADR's implementation.

**Proposed ADR numbering:** D1 → ADR-018, D2 → ADR-019, D3 → ADR-020, D4 → ADR-021, D5 → ADR-022, D6 → ADR-023, D7 → ADR-024, D8 → ADR-025 (in `docs/decisions/`, matching the repo's existing ADR style).
