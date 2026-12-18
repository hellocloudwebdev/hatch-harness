# hatch-harness

Architecture audit, adoption matrix, decision records, and gated implementation plan for the **Hatch Harness** (AI Desktop) agent runtime.

This repository documents the 6-agent engineering audit and hardening roadmap for the AI Desktop agent harness (audited at `3c648cef`), benchmarked against the locked Architecture Master Plans (Plans 01–45) and two open-source reference harnesses:

- **DeepSeek Harness (`dsh`)** (`deepseek-ai/deepseek-harness` @ `22ddee37`, MIT) — reference for engine-room durability, structured failure recovery, repeat-call loop prevention, fail-closed sandboxing, and cost metering.
- **ZCode** (`zai-org/ZCode` @ `3c5b2276`, Apache-2.0) — reference for permission and safety UX (`Plan | Build | Edit | Full`, non-overridable `alwaysAsk`, shell risk analysis), context budgeting/compaction, turn state machine, and previewed workspace checkpoints.

---

## Audited System Baseline

| Dimension | Baseline |
|---|---|
| **Stack** | TypeScript 5.9.3, Electron 44.0.0 (pinned), React 19.2.8, pnpm/Turborepo monorepo, Prisma + SQLite (WAL), Zod 4.4.3, Vitest 4.1.11 |
| **Structure** | 12 headless domain packages + `apps/desktop`, 253 test files, 17 ADRs (`ADR-001`–`ADR-017`) |
| **Process Topology** | Single-process Electron main runtime (agent loop, DB, permission manager, tool execution) with Electron confined to `apps/desktop` |
| **Governance** | `AGENTS.md`, `CONSTITUTION.md`, `scripts/validate-dependencies.mjs`, `security-check.mjs`, `eslint-plugin-boundaries` |

### Verified Existing Strengths

- **Event-sourced journal + deterministic projections** (Plan 20): append-only events with `UNIQUE(conversationId, sequence)` enforcement and deterministic rebuilds.
- **Idempotent cancellation** (Plan 23): downward-only, mid-stream-safe cancellation across the agent runtime and active stream registry.
- **Deterministic permission evaluator** (Plan 15): 5-dimension deny-precedence policy evaluator with bypass-resistance tests.
- **Workspace path containment** (Plan 17): `realpath`-anchored boundary checks rejecting traversal and absolute path escapes.
- **IPC trust boundary & secrets hygiene** (Plans 11, 16, 42): only preload IPC can resolve permissions; secrets are stored as OS-keychain references; MCP env allowlisting and SHA-256 skill checksum verification are active.
- **Mechanical architecture linting** (Plan 43): dependency boundaries and security invariants are enforced by CI scripts rather than convention.

---

## Key Audit Findings & Hardening Roadmap

The Rev 2 audit identified P0/P1 security and reliability gaps and organized remediation into five dependency-ordered gates:

| Gate | Focus | Key Change Sets |
|---|---|---|
| **Gate 1 — P0 Security Invariants** | Close privilege-boundary and prompt-injection paths | Fix cross-project session policy leak (`CS-1.1`); wire dead-code structured permission matchers (`CS-1.1b`); frame untrusted MCP/FS/execution outputs and de-elevate memory from `systemPrompt` to data-tier provenance (`CS-1.2`); add TOCTOU path revalidation and Windows junction/UNC/8.3 test matrix (`CS-1.3`); decide fail-closed Docker vs. host execution posture (`CS-1.4`) |
| **Gate 2 — P1 Execution Correctness** | Honest endings, safe edits, loop & crash recovery | Replace silent `completed` on iteration-budget exhaustion with sticky `budget_exhausted` (`CS-2.1`); add targeted `editFile` with read-before-edit SHA-256 staleness gate and atomic temp-file writes (`CS-2.2`); add repeat-call loop guard (`CS-2.3`); enable partial-batch recovery, `interrupted`/`unknown_outcome` states, and idempotency classes (`CS-2.4`); add durable `message.queued` steering inbox and fix dropped background-task input (`CS-2.5`); wire startup reconciliation, atomic `appendBatch`, and `EventUpcaster` (`CS-2.6`) |
| **Gate 3 — P1 Context Reliability** | Token accounting and overflow protection | Extract decomposed usage including cache/reasoning tokens (`CS-3.1`); enforce input budget preflight (`CS-3.2`); add microcompact, macro summarization, circuit breaker, media offload, and ~50 KB disk spill (`CS-3.3`); add optional provider prompt-cache hints (`CS-3.4`) |
| **Gate 4 — P2 Correctness & Product Quality** | Checkpoints, verification, metering, replay tests | Per-batch `MutationRecoveryBarrier` and previewed file rewind (`CS-4.1`); deterministic completion verification (`CS-4.2`); token/cost metering and enforceable budgets (`CS-4.3`); replayable FakeModel trajectory test suite (`CS-4.4`); land Plan 46 ADRs (`CS-4.5`) |
| **Gate 5 — Subagent Decision** | Subagent architecture scope | Decide whether to build the Plans 24–26 coordinator (code-enforced depth cap ≤ 2, `SubagentEnvelope` budgets, structured-result-only child actors) or formally defer (`CS-5.0`, `CS-5.1`) |

---

## Plan 46 Proposed Decisions (ADR-018 – ADR-025)

| ID | Proposed ADR | Summary |
|---|---|---|
| **D1** | `ADR-018` | **Stack Ratification:** Ratify Electron 44 + TypeScript + Prisma/SQLite while keeping domain packages Electron-agnostic and retaining Plans 09–42 behavioral contracts. |
| **D2** | `ADR-019` | **Permission Model:** Layer UX modes (`Plan \| Build \| Edit \| Full`), non-revocable `Forbidden`, `alwaysAsk`, `modifiedInput`, and tool-declared risk metadata onto the existing evaluator. |
| **D3** | `ADR-020` | **Terminal Taxonomy:** Add sticky `budget_exhausted`, `interrupted`, `unknown_outcome`, and structured error codes. |
| **D4** | `ADR-021` | **Durable Steering Inbox:** Add `message.queued` (`followup \| steer \| inject`) with FIFO sequential turns and background-task input delivery. |
| **D5** | `ADR-022` | **Provenance & Upcasters:** Add source `provenance` (`user \| repo \| web \| tool \| memory \| system`), `EventUpcaster` registry, and quarantine for invalid events. |
| **D6** | `ADR-023` | **Idempotency & Tool History:** Add `idempotency` classes (`idempotent \| non-idempotent \| unknown`), structured `tool_call`/`tool_result` parts, and `tool.call.*` projection folding. |
| **D7** | `ADR-024` | **Execution Posture:** Choose between fail-closed `DockerProvider` for `execution.run` (recommended) vs. explicit unsandboxed host-spawn posture. |
| **D8** | `ADR-025` | **Subagent Scope:** Build the Plans 24–26 subagent coordinator after Gates 1–2 land, or document an explicit deferral. |

---

## Repository Documents

| Document | Description |
|---|---|
| [`AI-DESKTOP-HARNESS-DECISION-BRIEF.md`](./AI-DESKTOP-HARNESS-DECISION-BRIEF.md) | One-page executive verdict, verified strengths, P0–P2 gaps, and the top five highest-leverage changes. |
| [`AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md`](./AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md) | Rev 2 evidence-backed repository baseline and feature-by-feature comparison against Plans 01–45, `dsh`, and `ZCode`. |
| [`AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md`](./AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md) | Dependency-aware implementation sequence across Gates 1–5, including test fixtures and rollback strategy. |
| [`AI-DESKTOP-PLAN-46-PROPOSAL.md`](./AI-DESKTOP-PLAN-46-PROPOSAL.md) | Additive decision-record proposal (D1–D8) under Plan 45 change control. |
| [`HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md`](./HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md) | Deep comparative engineering audit of DeepSeek Harness (`dsh`) vs. ZCode. |

## Verification Gate

Every change set in the implementation plan is gated on the target repository's full check suite:

```bash
pnpm test && pnpm typecheck && pnpm lint && pnpm architecture:check && pnpm security:check
```
