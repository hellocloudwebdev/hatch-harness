# AI-DESKTOP-HARNESS-DECISION-BRIEF.md

**The audit in one page — verdict, and the first five changes with the highest risk-reduction per unit of effort**

Rev 2 · 2026-10-31 — verdict independently re-verified by a 6-agent specialized audit (security/confinement · permissions/command-classification · execution-reliability · context/cost · checkpoints/tests · architecture-conformance) at repo HEAD `3c648cef` (clean tree). Companion documents: `AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md` (evidence, rev 2), `AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md` (sequence, rev 2), `AI-DESKTOP-PLAN-46-PROPOSAL.md` (ADRs, rev 2).

---

## Executive verdict

**Keep** the implemented AI Desktop core: its event-sourced journal + deterministic projections, cancellation discipline, permission evaluator core, realpath path containment, and mechanical architecture linting are genuinely good — in several areas (projection testing, arch linting, secrets hygiene) stronger than either reference harness.

**Adopt** (from dsh): repeat-call loop guard, ToolCallRecovery semantics, sticky terminal outcomes, durable steering inbox, fail-closed sandbox contract. **Adopt** (from ZCode): edit guardrails + freshness fingerprints, compaction policy stack, permission mode/`alwaysAsk`/`Forbidden` semantics, checkpoint-rewind preview, and the *approach* of a generated shell-risk registry (regenerated for this repo's shells).

**Reject** (unchanged): Cordis, wholesale session/UI subsystems, ZCode's permissive path policy (this repo's containment is better), verbatim generated registries, PTC before sandbox validation.

**Rev-2 additions the rev-1 audit did not have:**
- A **second permission bug**: the structured command/path matchers never run in production (capability-string disconnect, `permission-policy.ts:120-136` vs `coding-tools.ts:229-245`) — they execute only in unit tests.
- A **missing matrix row**: subagents (Plans 24–26) are absent entirely — no coordinator, depth caps, or enforced budgets.
- A **confirmed material divergence**: SQLite-only journal vs Plan 20's JSONL-journal-as-truth + SQLite-projection design (semantics conform; form factor doesn't).
- **Two findings elevated to Critical**: zero OS sandbox with fail-open posture (`local-sandbox-provider.ts:31, 89-94`); memory facts extracted from untrusted tool/file content and injected into `systemPrompt` (`chat-service.ts:341-348`, `agent-runtime.ts:554-557`, `memory-extractor.ts:48-53`).
- Quantified test base: **253 test files**; `packages/workspace` has 0 (it's a 5-line stub — live logic lives in `apps/desktop`).

**The one thing neither reference nor plan anticipated:** the repository *is* Electron/TypeScript (ADR-001, 2026-09-05) while the sealed spec mandates Rust/Tauri (October). That is Decision #0 — ratify the shipped stack (recommended; the spec's behavioral plans stay the contract) or rebuild in Rust/Tauri. Everything else proceeds identically under either answer.

## What the locked plans already got right (plan-ID → re-verified implementation evidence)

- **Plan 20** (event journal + projections): append-only events with `UNIQUE(conversationId, sequence)` triple-enforced (`prisma/schema.prisma:29`, migration SQL, `prisma-event-repository.ts:71-74`); deterministic rebuilds proven against shuffled input (`projections/__tests__/messages.test.ts:250`).
- **Plan 23** (cancellation): downward-only, idempotent, mid-stream-safe (`agent-runtime.ts:239-259`, `active-stream-registry.ts:43-53`; `cancellation.test.ts`) — two independent auditors ranked it "safe to leave."
- **Plan 15** (permission core): deterministic deny-precedence evaluator with tested bypass resistance (`policy-evaluator.ts:30-47`; `pr46-bypass-attempts.test.ts`).
- **Plan 17** (workspace boundary): realpath-anchored containment rejecting traversal/absolute escapes (`path-policy.ts:35-120`; 9 named tests).
- **Plan 42** (untrusted content, state layer): model/repo/tool content cannot reach permission resolution — only preload IPC can (`default-permission-manager.ts:161-180, 225-270`; `ipc/index.ts:1098-1116`); extensions type-locked to `extension.custom` events.
- **Plan 43** (architecture linting): mechanically enforced, not aspirational — `scripts/validate-dependencies.mjs`, `security-check.mjs:226-327`, eslint-plugin-boundaries.
- **Plans 11/16** (secrets/sandbox plumbing): secrets only as OS-keychain references; MCP env allowlisting + 256 KB output ceilings; skill SHA-256 checksums verified at spawn (`skill-tool-executor.ts:144-150`).

These stay untouched. Every change set in the implementation plan hardens around them.

## True gaps (severity-ordered, file:line-verified at `3c648cef`)

1. **P0 — zero OS sandbox, fail-open:** approved commands spawn unconfined on the host; Docker provider exists but is unwired (`index.ts:488-490`).
2. **P0 — memory→systemPrompt elevation:** untrusted repo/web content can become permanent root instruction authority across turns.
3. **P0 — cross-project session permission leak:** `allow_session` in project A authorizes project B for the process lifetime (`default-permission-manager.ts:453-481`).
4. **P0 — budget exhaustion reported as success:** `agent-runtime.ts:507-511` (iteration cap 12 → "completed"); completion is otherwise model-declared with zero verification gating; crashed turns stay `streaming` forever and the recovery function exists but is never wired.
5. **P1 — user steering input silently dropped:** `background-task-service.ts:528-530` calls `resumeTask(taskId)` without the input the user just typed.
6. **P1 — no edit guardrails; non-atomic full-file overwrites** bypassing the staleness check on the agent path (`filesystem-tool-backend.ts:133-157`); no loop guard anywhere.
7. **P1 — dead-code permission matchers:** structured command/path matching never runs in production (capability-string disconnect).
8. **P1/P2 — absent subsystems:** shell classification, partial-batch recovery, durable steering queue, Context Engine/compaction, token/cost metering, checkpoints/rewind preview, completion verification, subagents (matrix §3).

## First five changes (risk-reduction ÷ effort)

| # | Change | Effort | Why first |
|---|---|---|---|
| 1 | **Permission bug pair** — session-policy projectId filter (CS-1.1) + matcher contract fix verified through the real `CodingToolExecutor` path (CS-1.1b) | S | The only confirmed privilege-boundary bugs; two small diffs + red-first tests |
| 2 | **Honest sticky terminals** — `budget_exhausted` replaces silent `completed` at `agent-runtime.ts:507-511`; fix the broken `react-loop.test.ts:78-94` (asserts success where failure intended) | S | Largest trust payoff per line; verification and budget enforcement (CS-4.2/4.3) depend on honest endings |
| 3 | **Untrusted framing + memory de-elevation** — call `frameMcpContent`, frame filesystem/execution outputs, provenance field, memory → data tier instead of `systemPrompt` (CS-1.2) | S–M | Cheapest P0; wiring existing pieces; closes the prompt-injection elevation path |
| 4 | **Path hardening** — TOCTOU revalidation-at-open, Windows junction/UNC/`\\?\`/8.3 test matrix, provider-level cwd containment (CS-1.3) | M | Hardens the repo's best existing boundary; the skipped Windows tests finally run here |
| 5 | **Edit guardrails + atomic writes** — read-before-edit fingerprints, `STALE_FILE` rejection, no-op/ambiguity rejection, diff feedback, temp-file rename (CS-2.2) | M | Prevents silent data loss (model clobbering user/formatter edits); ZCode's highest-value guardrail |

Next in line (still P1): execution-posture decision (CS-1.4), repeat-call loop guard (CS-2.3), partial-batch recovery + idempotency classes (CS-2.4), durable steering queue incl. the input-drop fix (CS-2.5), startup reconciliation + journal durability (CS-2.6), then Gate 3 (context) and Gate 4 (checkpoints, verification, metering, trajectories) and the Gate 5 subagent decision.

## Tests and release gates

Per change set: package suites + `pnpm test && pnpm typecheck && pnpm lint && pnpm architecture:check && pnpm security:check` (the repo's own scripts). New suites named in the implementation plan: cross-project permission regression, real-path matcher regression, sticky-terminal, framing snapshots, stale-edit matrix (incl. same-mtime-different-content), startup reconciliation, Windows junction/UNC path matrix. No performance claims until the benchmark harness (CS-4.4) exists.

## Blocked / needs user decision

- **Decision #0** — stack ratification (D1 in the Plan 46 proposal; recommended: ratify Electron/TS).
- **D7 / CS-1.4** — execution posture: wire Docker fail-closed (recommended) vs document host-spawn posture.
- **D8 / CS-5.0** — subagent scope: build the Plans 24–26 foundation now or defer explicitly (product currently has none).

## License / provenance

Ports are algorithm reimplementations against this repo's types: dsh MIT (attribution; `vendor/`/`patches/` unaudited), ZCode Apache-2.0 (NOTICE on ported policy functions). Nothing copied verbatim; no code modified during either audit phase.
