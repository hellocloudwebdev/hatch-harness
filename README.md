# hatch-harness

Architecture audit, adoption matrix, decision records, and implementation plan for the **AI Desktop / Hatch Harness** agent runtime.

These documents evaluate the AI Desktop harness (`3c648cef`, Electron 44 / TypeScript monorepo / Prisma + SQLite) against two reference harnesses — **DeepSeek Harness (`dsh`)** (`22ddee37`) and **ZCode** (`3c5b2276`) — and the locked Architecture Master Plans (Plans 01–45).

## Documents

| Document | Purpose |
|---|---|
| [`AI-DESKTOP-HARNESS-DECISION-BRIEF.md`](./AI-DESKTOP-HARNESS-DECISION-BRIEF.md) | One-page executive verdict, verified strengths, top priority gaps (P0–P1), and the first five high-impact changes. |
| [`AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md`](./AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md) | Evidence-backed repository baseline and feature-by-feature comparison against Plans 01–45, `dsh`, and `ZCode` (Rev 2). |
| [`AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md`](./AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md) | Minimal, dependency-aware implementation sequence organized into gated change sets (Gates 1–5). |
| [`AI-DESKTOP-PLAN-46-PROPOSAL.md`](./AI-DESKTOP-PLAN-46-PROPOSAL.md) | Additive decision-record proposal (Plan 46: D1–D8) covering stack ratification, permissions, context, metering, and subagents. |
| [`HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md`](./HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md) | Deep comparative engineering audit of DeepSeek Harness (`dsh`) vs. ZCode across durability, sandboxing, permissions, and context budgeting. |

## Recommended Reading Order

1. Start with [`AI-DESKTOP-HARNESS-DECISION-BRIEF.md`](./AI-DESKTOP-HARNESS-DECISION-BRIEF.md) for the executive summary and top-priority risks.
2. Review [`AI-DESKTOP-PLAN-46-PROPOSAL.md`](./AI-DESKTOP-PLAN-46-PROPOSAL.md) for the architectural decisions (especially Decision #0 / D1 on stack ratification).
3. Consult [`AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md`](./AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md) and [`HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md`](./HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md) for file-level evidence and reference comparisons.
4. Follow [`AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md`](./AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md) for the gated rollout sequence.
