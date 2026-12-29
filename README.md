# Hatch Harness

**A deterministic, event-sourced desktop AI coding agent harness with fail-closed sandboxing, layered permissions, crash-safe execution, and checkpointed workspace recovery.**

Hatch Harness is built as an **Electron 44 + TypeScript monorepo** backed by an append-only SQLite/Prisma event journal and 12 headless domain packages. Its runtime architecture and hardening roadmap synthesize the best engineering patterns from **DeepSeek Harness (`dsh`)** (engine-room durability, loop guards, fail-closed sandboxing, token metering) and **ZCode** (permission UX modes, edit guardrails, context compaction, previewed file rewind) onto a mechanically enforced TypeScript codebase.

> **Repository Status:** Architecture, comparative audit, ADR proposals, and gated implementation specs (baseline audited at `3c648cef`). Source code resides in the target monorepo; this repository houses the complete blueprint for building and hardening the harness.

---

## What Hatch Harness Builds

### 1. Event-Sourced Agent Runtime & Crash Recovery
- **Append-only event journal:** Every turn, message, tool call, permission resolution, and terminal outcome is persisted in SQLite (`WAL` mode) with triple-enforced `UNIQUE(conversationId, sequence)` monotonicity and transactional `appendBatch` writes.
- **Deterministic projections & schema evolution:** In-memory state rebuilds deterministically from the journal, with an `EventUpcaster` registry for forward schema compatibility and single-event quarantine so corrupted rows never brick a conversation.
- **Startup reconciliation & sticky terminals:** Unfinished streams interrupted by a crash reconcile on boot (`INTERRUPTED_BY_RESTART`), and terminal outcomes are sticky and honest—budget exhaustion settles as `budget_exhausted` rather than silently reporting `completed`, alongside `interrupted`, `unknown_outcome`, and structured failure codes.
- **Idempotent cancellation:** Downward-only, mid-stream-safe cancellation across the agent runtime and active stream registry.

### 2. Durable Steering & Sequential Turns
- **Per-conversation FIFO execution:** Incoming messages during an active stream persist durably as `message.queued` events before acknowledgment, eliminating `DuplicateSequenceError` races.
- **Three-channel steering inbox:**
  - `followup` — queues for the next turn and wakes the agent.
  - `steer` — injects at the next step boundary and wakes the agent.
  - `inject` — adds context at the next step without waking an idle run.
- **Interactive background task resume:** User responses to paused background tasks route directly into `AgentRuntime.resumeTask` and the node transcript.

### 3. Layered Permissions & Parser-Backed Command Risk
- **Deny-precedence evaluator:** 5-dimension policy evaluation (`allow_once | allow_session | allow_project | deny`) scoped strictly by `projectId` with structured command and filesystem matchers.
- **Collaboration UX modes:** Additive `Plan | Build | Edit | Full` mode layer plus an explicit, non-persisted `Unsandboxed` session posture.
- **Non-overridable safety controls:**
  - `Forbidden` — hard boundaries (such as secret exfiltration or sandbox escapes) unreachable by any grant.
  - `alwaysAsk` — structural flag that project rules, broad grants, hooks, and plugins cannot suppress.
  - `modifiedInput` — lets users inspect and edit proposed tool arguments in the approval prompt before execution.
- **Shell & PowerShell analysis:** Tree-sitter AST parsing with wrapper unwrapping (`sudo`, `env`, `sh -c`, `cmd /c`, `powershell -EncodedCommand`) and a generated command risk registry that fails closed to `requires_user` on parse errors.

### 4. Fail-Closed Sandboxing & Workspace Isolation
- **`realpath`-anchored path containment:** Rejects NUL bytes, path traversal, and outside-workspace escapes, hardened with TOCTOU revalidation at file open and Windows junction, UNC, `\\?\`, drive-relative, and 8.3 short-name protections.
- **Containerized execution:** `builtin:execution.run` routes through `DockerProvider` (non-root user, read-only mounts, restricted network, CPU/memory/PID limits) and fails closed to `requires_user` (`SANDBOX_UNAVAILABLE`) when Docker is unreachable rather than silently spawning on the host.

### 5. Edit Guardrails, Checkpoints & Rewind Preview
- **Targeted file editing (`builtin:filesystem.edit`):** Exact string replacement with no-op rejection, ambiguity rejection (unless `replaceAll` is set), and unified diff hunk feedback.
- **Read-before-edit staleness gate & atomic writes:** Tracks `(mtimeMs, size, sha-256)` per read/write and rejects stale mutations with `STALE_FILE`; all model-path writes use temp-file + `fsync` + atomic rename.
- **Auto-checkpoints & previewed rewind:** A `MutationRecoveryBarrier` captures git checkpoints before mutative tool batches, and previewed rewind classifies affected files as `safe`, `unsafe`, or `ignored` to prevent overwriting concurrent user edits.

### 6. Execution Guards, Retries & Completion Verification
- **Repeat-call loop guard:** Canonical-JSON argument tracking with escalating reminders at thresholds `[3, 5, 8]` (including denied calls), resetting on user input and terminating with `LOOP_DETECTED` at the limit.
- **Class-aware retry & partial-batch recovery:** Tools declare `idempotency: "idempotent" | "non-idempotent" | "unknown"`. Only idempotent tools auto-retry; non-idempotent failures preserve completed peer results and feed both successes and failures back to the model for recovery.
- **Deterministic completion verification:** A verifier stage evaluates acceptance criteria against actual command exit codes (tests, build, typecheck) and git diffs (`verified | failed | not_verified`) before declaring task completion.

### 7. Context Engine & Cost Metering
- **Decomposed usage tracking:** Captures `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`, and `reasoningTokens` across Anthropic and Gemini stream translators.
- **Preflight input budgeting:** Computes `inputBudget = contextWindow - maxOutputTokens - reserve` before dispatch so requests never silently overflow.
- **Multi-stage compaction & disk spill:**
  - **Microcompact:** Clears old tool results while preserving the 5 most recent and enforcing a minimum token-savings threshold.
  - **Macro summarization:** Summarizes older turns via a configurable model with a 3-failure circuit breaker and strict `tool_call`/`tool_result` pairing integrity.
  - **Media offload & disk spill:** Offloads old base64 media to artifact references and spills oversized tool outputs (~50 KB+) to disk with preview + reference.
  - **Prompt-cache hints:** Ephemeral cache control markers on stable system/step prefixes.
- **Token & cost metering:** Aggregated per-conversation/project spend projections with configurable `warn → pause-for-approval → stop` budget enforcement.

### 8. Subagent Orchestration (Planned Foundation)
- **Coordinator-enforced isolation:** Code-enforced recursion depth cap (`<= 2`), `SubagentEnvelope` token/time budgets, restricted tool allow-lists per child actor, and structured-result-only return contracts (preventing raw transcript leakage).

### 9. Security Boundaries & Extensibility
- **Prompt provenance & framing:** Content parts carry explicit source provenance (`user | repo | web | tool | memory | system`). MCP, filesystem, and execution outputs are framed as untrusted data, and extracted memory facts stay in the data tier rather than elevating into `systemPrompt`.
- **Supply-chain & secrets hygiene:** Secrets reside in the OS keychain (referenced only by ID in SQLite); skills verify SHA-256 checksums at spawn; extensions are trust-hashed and type-locked; MCP hosts enforce env allowlists and output size ceilings.

---

## Architecture & Tech Stack

| Layer | Technology |
|---|---|
| **Desktop Shell** | Electron `44.0.0` (pinned), React `19.2.8` |
| **Language & Validation** | TypeScript `5.9.3`, Zod `4.4.3` |
| **Monorepo & Build** | pnpm workspaces, Turborepo |
| **Persistence** | Prisma + SQLite (`WAL` mode) |
| **Testing & Quality** | Vitest `4.1.11`, ESLint (`eslint-plugin-boundaries`), custom dependency & security scripts |

### Package Topology

The Electron dependency is confined to `apps/desktop` and mechanically enforced (`validate-dependencies.mjs`, `security-check.mjs`). Domain logic lives in 12 headless packages:

```text
apps/desktop          # Electron main process, preload IPC bridge, React UI, workspace/filesystem adapters
packages/
  ai-core             # Events, projections, content provenance, Context Engine, tool & model schemas
  agent-runtime       # ReAct loop, task graph, repeat-call guard, recovery, cancellation
  permissions         # 5-dimension policy evaluator, grant scopes, mode & command matching
  execution           # SandboxProvider port, DockerProvider, local process provider
  storage             # Prisma event repository, upcasters, OS-keychain secret references
  providers           # Anthropic / Gemini request & stream translators, decomposed token usage
  mcp                 # In-process MCP host, env allowlisting, output framing & caps
  plugins             # Trust-hashed extension host (isolated to extension.custom events)
  skills              # SHA-256 checksum-verified skill execution
  memory              # Conversation memory extraction (data-tier provenance)
  shared              # Typed IPC contracts and shared primitives
  workspace           # Workspace domain boundary
```

---

## Implementation Roadmap

Work is structured into five incremental, test-first gates:

1. **Gate 1 — P0 Security Invariants (`CS-1.1` – `CS-1.4`):** Project-scoped session policies, real-path permission matcher alignment, untrusted content framing & memory de-elevation, TOCTOU + Windows path hardening, and fail-closed Docker execution posture.
2. **Gate 2 — P1 Execution Correctness (`CS-2.1` – `CS-2.6`):** Sticky `budget_exhausted` terminals, `editFile` guardrails + atomic writes, repeat-call loop guard, partial-batch recovery + idempotency classes, durable `message.queued` steering inbox + background-task input delivery, and startup reconciliation + `EventUpcaster`.
3. **Gate 3 — P1 Context Reliability (`CS-3.1` – `CS-3.4`):** Decomposed usage extraction, preflight budget checks, micro/macro compaction + media offload + 50 KB disk spill, and prompt-cache hints.
4. **Gate 4 — P2 Product Quality & Verification (`CS-4.1` – `CS-4.5`):** `MutationRecoveryBarrier` checkpoints + previewed rewind, deterministic completion verification, token/cost metering, replayable FakeModel trajectory tests, and ADR landing (`ADR-018`–`ADR-025`).
5. **Gate 5 — Subagent Foundation (`CS-5.0` – `CS-5.1`):** Ratify scope and build the Plans 24–26 `SubagentCoordinator` with enforced depth caps and budgets.

---

## Verification & Quality Gates

Every change set in the implementation target is gated on:

```bash
pnpm test && pnpm typecheck && pnpm lint && pnpm architecture:check && pnpm security:check
```

Per-package test iteration:

```bash
pnpm --filter @ai-desktop/<package> test
```

---

## Specification & Audit Documents

| Document | Contents |
|---|---|
| [`AI-DESKTOP-HARNESS-DECISION-BRIEF.md`](./AI-DESKTOP-HARNESS-DECISION-BRIEF.md) | One-page executive verdict, verified strengths, P0–P2 gaps, and the top five highest-leverage changes. |
| [`AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md`](./AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md) | Rev 2 repository baseline and feature-by-feature comparison against Plans 01–45, `dsh`, and `ZCode`. |
| [`AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md`](./AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md) | Dependency-aware rollout sequence (Gates 1–5), test fixtures, and rollback strategy. |
| [`AI-DESKTOP-PLAN-46-PROPOSAL.md`](./AI-DESKTOP-PLAN-46-PROPOSAL.md) | Additive architecture decision records (`D1`–`D8` → `ADR-018`–`ADR-025`) under Plan 45 change control. |
| [`HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md`](./HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md) | Deep comparative engineering audit of DeepSeek Harness (`dsh`) vs. ZCode. |

## Attribution

Design patterns and ported algorithms referenced in these specifications draw on:
- **DeepSeek Harness (`dsh`)** — MIT License (algorithmic reimplementations with attribution).
- **ZCode** — Apache-2.0 License (NOTICE preserved on ported policy functions).

---

## Support

If you find this project helpful, consider supporting my work:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-neerajdeve-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/neerajdeve)
