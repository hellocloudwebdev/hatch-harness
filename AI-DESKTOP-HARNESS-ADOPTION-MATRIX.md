# AI-DESKTOP-HARNESS-ADOPTION-MATRIX.md

**Evidence-backed baseline of the AI Desktop repository + feature-by-feature comparison against the locked Plans 01–45 and the two reference harnesses**

**Rev 2 — 2026-10-31.** Produced by a 6-agent specialized audit (security/confinement · permissions/command-classification · execution-reliability · context/cost · checkpoints/verification/tests · architecture-conformance), independently re-verifying the rev-1 matrix at the current HEAD. Rev 1 (2026-10-27) findings were **confirmed** except where corrected below.

Phase: 1–2 (READ-ONLY baseline inventory + delta matrix; no source edits, no installs, no commits, no test runs).
Inputs: `AI-Desktop-Architecture-Master-Plans-01-45.md` (sealed v1.0.0) · `HARNESS_COMPARATIVE_ENGINEERING_AUDIT.md` (2026-10-25) · `audit-notes/dsh-core.md`, `audit-notes/zcode-core.md` · direct inspection of the actual repository · direct inspection of dsh @ `22ddee37` and ZCode @ `3c5b2276` (both at the audit-pinned SHAs, clean trees).

---

## 1. Baseline — what was actually audited

### 1.1 Repository identity (freshness rule satisfied)

| Item | Value |
|---|---|
| Path (current) | `D:\SCAN\wp plugin\ai-desktop` |
| Remote | `github.com/hellocloudwebdev/ai-desktop` |
| HEAD | `3c648cef517271b738ebc58f466ca8cd0fe338fc` (main), "fix/vitest-4.1.11-security", 2026-09-22 |
| Working tree | **Clean** (0 modified files) |
| Stack | TypeScript 5.9.3, Electron **44.0.0** (pinned), React 19.2.8, pnpm/Turborepo monorepo, Prisma/SQLite (WAL), zod 4.4.3, vitest 4.1.11. **No Rust, no Cargo.toml, no src-tauri anywhere.** |
| Size | 12 domain packages + `apps/desktop`; **253 test files** (desktop 115 · ai-core 26 · agent-runtime 23 · storage/providers/mcp 16 each · plugins 12 · skills 8 · permissions 7 · shared 6 · memory 5 · execution 4 · scripts 5 · **workspace 0**) |
| Own governance | `AGENTS.md`, `docs/architecture/CONSTITUTION.md` (mechanically enforced rules), ADR-001…017 (`docs/decisions/`), `docs/security/` (THREAT-MODEL, PROJECT-ISOLATION, IPC-SECURITY, NETWORK-SECURITY, SECRETS, EXTENSIONS, SECURITY-BASELINE, INCIDENT-RESPONSE) |
| Process topology (verified rev-2 fact) | Everything — agent loops, DB, permission manager, tool execution — runs **inside the Electron main process**. Zero `utilityProcess`/worker isolation. Tool subprocesses spawn unmediated via `child_process.spawn` (`local-sandbox-provider.ts:89-94`; `terminal-service.ts:167`). |
| Reference checkouts | dsh @ `22ddee37` (matches audit pin), ZCode @ `3c5b2276` (matches audit pin) — both clean. |

*Rev-1 note: the earlier audit inspected a sibling clone (`D:\packages desk\ai-desktop` @ `44cf36c`, PR47-era, dirty). This rev re-verified all claims at `3c648cef`; the code state is materially the same era.*

### 1.2 Decision Item #0 — the stack conflict (read this first)

The sealed Plans 01–45 specify a **Rust `core-engine` sidecar + Tauri v2 + React** stack and explicitly reject Electron (Plans doc lines 449–523, 928, 15404). The implemented repository made the opposite decision **first** and documented it: `docs/decisions/ADR-001-electron.md` (**2026-09-05**, PR1), with `CONSTITUTION.md` confining Electron to `apps/desktop` (mechanically enforced — verified: `scripts/validate-dependencies.mjs` + `security-check.mjs` + eslint-plugin-boundaries all live and green).

Timeline: implementation chose Electron in early September → spec sealed in October, postdating and contradicting the shipped stack. The reconciliation plan's premise of "preserving the existing Rust core" does not correspond to any existing code.

**Consequence:** every locked-plan semantic is scored for *functional parity* in the implemented TypeScript/Electron stack. The stack conflict is Decision Item #0 (§5) — a user ratification under Plan 45 change control, not a code change. Everything else in this matrix is actionable regardless of how #0 is decided.

### 1.3 What the implementation already does well (re-verified at `3c648cef`)

Preserve these — do not "fix" them while hardening:

1. **Event-sourced truth with deterministic projections** — append-only journal, `UNIQUE(conversationId, sequence)` triple-enforced (`prisma/schema.prisma:29`; migration SQL; `prisma-event-repository.ts:71-74` maps P2002 → `DuplicateSequenceError`), full rebuilds tested against shuffled input (`projections/__tests__/messages.test.ts:250`). *Caveat (rev-2):* the spec's Plan 20 mandates a JSONL file journal as source of truth with SQLite as projection; the implementation is **SQLite-only** — see §3.8 divergence note.
2. **Cancellation discipline** — downward-only, idempotent, mid-stream safe (`agent-runtime.ts:239-259`; `active-stream-registry.ts:43-53`; `cancellation.test.ts`). Two independent auditors ranked this "safe to leave."
3. **Permission evaluator core** — deterministic deny-precedence with bypass-resistance tests (`pr46-bypass-attempts.test.ts`). Two rev-2 bugs found *around* it — see §3.2.
4. **Workspace path containment** — realpath-anchored traversal/absolute-escape rejection (`path-policy.ts:35-120`), stronger than ZCode's documented no-hard-block policy. Gaps: TOCTOU + Windows junction/UNC/8.3 (§3.1).
5. **Untrusted content cannot touch permission state** — resolution requires a main-created pending request reachable only via preload IPC (`default-permission-manager.ts:161-180, 225-270`; `ipc/index.ts:1098-1116`); extensions emit only `extension.custom` events. **But the prompt path is open** — see §3.14.
6. **Supply-chain integrity** — skill SHA-256 verified at spawn (`skill-tool-executor.ts:144-150`); extension manifest trust hashing; MCP env allowlist + 256 KB output ceiling (`in-process-mcp-host.ts:132, 248-263`).
7. **Secrets hygiene** — OS-keychain custody, references only in SQLite (CONSTITUTION rule 9; `packages/storage/src/secrets/`).
8. **Size caps** — 64 KB write / 256 KB read ceilings (`filesystem-tool-backend.ts:17-18`); allowlisted child env (`local-sandbox-provider.ts:74-76`).
9. **Mechanical architecture enforcement** — `validate-dependencies.mjs`, `security-check.mjs:226-327`, eslint-plugin-boundaries. Better than either reference harness's equivalent.

---

## 2. Delta matrix — master classification

Status legend: `Implemented + tested` / `Implemented, weakly tested` / `Partial` / `Missing` / `Conflicting with locked spec` / `Unknown`.

| # | Capability | Plan owner | Actual status (repo @ `3c648cef`, clean) | Stronger reference | Priority | Bucket |
|---|---|---|---|---|---|---|
| 0 | Implementation stack = Rust/Tauri | 03–05, 31–33 | **Conflicting with locked spec** (Electron/TS de facto, ADR-001) | — | **Decision required** | D |
| 1 | Workspace path/symlink/TOCTOU confinement | 17, 42 | **Implemented, weakly tested** (containment yes; TOCTOU race open; junctions/UNC/8.3 untested) | dsh (fail-closed); ZCode is the negative example | P0 | C |
| 2 | Permission risk model, precedence, modes, mandatory-ask | 15, 16 | **Conflicting with locked spec** — no modes/Forbidden/always-ask/modifiedInput; **two bugs**: session-scope leak (P0) + dead-code capability matchers (new, rev-2) | ZCode | P0 (bugs) / P1 (semantics) | B+D |
| 3 | Parser-backed shell/PowerShell risk classification | 14, 15, 18 | **Missing** (zero parser deps; string-prefix matcher is itself dead on the real path — §3.2) | ZCode | P1 | B |
| 4 | Edit guardrails | 14, 17 | **Partial** (full-file overwrite only; non-atomic; staleness bypassed on agent path) | ZCode | P1 | B |
| 5 | Repeat-tool loop prevention | 14, 23 | **Missing** (zero detection; loops end "completed") | dsh | P1 | B |
| 6 | Tool-batch partial failure, recovery, unknown outcomes, idempotent retry | 14, 20, 23 | **Partial** (durable events yes; fail-fast strands peers; regex retry ignores idempotency) | dsh | P1 | C |
| 7 | Turn-end semantics: structured, sticky, budgeted | 09, 23 | **Conflicting with locked spec** (iteration exhaustion → "completed"; cancellation strong) | dsh | P1 | C+D |
| 8 | Durable steering inbox / journal integrity / crash reconciliation | 07, 09, 20 | **Partial** — steering input **silently dropped** on background-task resume; SQLite-only journal diverges from Plan 20's JSONL truth; terminal appends swallowed; no startup reconciliation | dsh | P1 | B+D |
| 9 | Context budgeting, compaction, cache hints | 12 | **Partial→Missing** (no Context Engine; usage collapsed to totalTokens then discarded; no reserve/compaction/breaker; base64 media re-sent every turn; 256 KB in-memory truncation instead of 50 KB disk spill) | ZCode (budget math), dsh (compaction integrity) | P1 | B |
| 10 | Token/cost metering & budget enforcement | 11, 24, 39 | **Missing** (pricing fields never populated; zero token data recorded) | dsh | P2 | B |
| 11 | Git checkpoints & rewind preview | 19 | **Partial** (git review tools strong; **no auto-checkpoint before mutation**; `discard()` destructive without preview/conflict classification) | ZCode | P2 | B |
| 12 | Independent completion verification | 08, 25 | **Missing** (completion = model stops calling tools; verification is prompt text only) | neither (joint gap) | P2 | B |
| 13 | Trajectory/fault-injection/wire test infrastructure | 38–40, 43 | **Partial** (253 test files + mechanical arch lint; fakes duplicated; zero wire-level SSE tests, zero SIGKILL injection, zero benchmarks; 1 broken test) | both | P2 | C |
| 14 | Security provenance / untrusted-content boundary | 42 | **Partial** (state boundaries solid; prompt framing unwired; **memory facts elevate into systemPrompt** — rev-2 confirmed critical) | neither (joint gap) | P0 | C |
| 15 | Subagents / orchestration (NEW rev-2 row) | 24–26 | **Missing entirely** — no SubagentCoordinator, depth caps, or coordinator-enforced budgets; single-agent TaskGraph only | dsh (child-agent envelopes) | P2 (decision first) | D |

Bucket key (§4): A = covered by locked plans and implemented · B = covered by locked plans but not (fully) implemented · C = implemented but under-tested · D = genuine divergence/addition requiring a Plan 46-style ADR · E = rejected/deferred.

---

## 3. Item-by-item evidence

Evidence labels: [Fact] = read in source; [Inf] = inference from traced code paths; [Doc] = documentation claim. All file:line verified at `3c648cef` by the rev-2 agents.

### 3.1 Workspace path resolution & confinement — `Implemented, weakly tested` (rev-2: upgraded from Partial on the resolution half; the race half is `Missing`)

**Evidence.**
- Containment [Fact]: `path-policy.ts:35-120` — rejects NUL bytes, realpathSync on root, joins absolute vs relative, resolves missing tails, throws `OUTSIDE_WORKSPACE` on `isWithin` failure (case-insensitive prefix on win32). Every agent FS call routes through it; unregistered workspace fails closed (`coding-agent-service.ts:83-91`).
- TOCTOU race [Fact]: `filesystem-tool-backend.ts:96-106, 147-152` — resolve, then **unpinned** `mkdirSync`/`writeFileSync`/`readFileSync`; no `O_NOFOLLOW`, no fd pinning, no revalidation at open. Documented residual (`PROJECT-ISOLATION.md:56-59`).
- Providers don't confine [Fact]: `local-sandbox-provider.ts:81-94` spawns on host with `shell:false`; only upstream caller confines cwd. Forbidden-mount check is 9 exact strings (`:37-44`).
- `packages/workspace` is a 5-line stub (`src/index.ts:1-5`); live logic in `apps/desktop/src/main/workspace/` + `apps/desktop/src/main/agent/filesystem/` [Fact].

**Tests.** `path-policy.test.ts` (9-10 cases) + `filesystem-tool.test.ts` + `coding-tools.test.ts` + `local-sandbox-provider.test.ts` + `pr46-tool-boundary.test.ts`. **Gaps:** symlink test skipped on Windows (`path-policy.test.ts:59-60`); zero tests for junctions, UNC `\\server\share`, device paths `\\?\`, 8.3 short names, drive-relative `D:foo`, TOCTOU races.

**Gap/risk.** Check-then-use window open against concurrent local writers or symlink swap; Windows junction/UNC behavior unverified; per-call-site discipline with no mechanical gate (a new backend skipping `resolveWorkspacePath` is unprotected).

**Verdict.** Keep this implementation (stronger than ZCode's). Harden: revalidate-at-open / fd-pinned writes; Windows junction/UNC/8.3/`\\?\` test matrix; confine `cwd` inside the provider; architecture-lint rule forcing FS access through the backend facade. P0 (CS-1.3).

### 3.2 Permission model — `Conflicting with locked spec` (one P0 bug + one rev-2 P1 bug inside)

**Evidence.**
- Domain types [Fact]: `permissions.ts:28-34` — grants only `allow_once | allow_session | allow_project | deny`; `:62-65` — decisions strictly `allow | deny | requires_user`. **No `Forbidden`, no mandatory-ask, no `Plan/Build/Edit/Full`, no `Unsandboxed` posture.** `ToolDefinition` carries no risk metadata (`tools.ts:33-41`) — call sites guess ad hoc (`coding.ts:44` says high; `default-execution-manager.ts:89` says medium for the same tool).
- **P0 bug — cross-project session leak** [Fact, verified by 2 independent auditors]: `default-permission-manager.ts:453-481` — `listActivePolicies(projectId)` filters `_sessionPolicies` only by `expiresAt`, never by `projectId`; `matchesPolicy` (`permission-policy.ts:102-145`) doesn't check it either. An `allow_session` granted in project A authorizes project B for the process lifetime.
- **NEW rev-2 P1 bug — dead-code capability matchers** [Fact]: `coding-tools.ts:229-245` passes `capability: "execution.run"` / `"filesystem.read"`, but `permission-policy.ts:120-136` branches on `capability === "execution"` / `"filesystem"` — neither branch is ever entered on the real agent path. `matchesExecutionCommand`/`matchesFilesystemPath` run **only in synthetic unit tests** (`permission-core.test.ts:34-46`); production matching degrades to the substring/prefix fallback. The structured command/path matching believed to exist is not what runs.
- Evaluator core [Fact]: `policy-evaluator.ts:30-47` — deny precedence, tested (`pr46-bypass-attempts.test.ts:120-128`); but an `allow` match permits any risk, and there is no always-ask interruption.
- Approval UX [Fact]: `ipc-contract.ts:468-473` — `PermissionResolveCommand` has no `modifiedInput`; renderer shows four fixed buttons; approved args are the frozen originals replayed verbatim (`agent-runtime.ts:218-233, 410-412`).
- Approval = host execution [Fact]: `index.ts:488-490` hardwires `LocalProcessSandboxProvider`; `DockerProvider` exists but is unwired.

**Tests.** 7 permission suites pass on the implemented semantics; none cover locked-spec semantics (they don't exist), and the matcher tests cover dead code.

**Gap/risk.** Session-scope leak (P0); matcher disconnect (P1 — permission grants behave differently than designed/tests claim); broad allow silences every future prompt; no non-overridable class; approval cannot inspect/edit arguments; approval implies unconfined host spawn.

**Verdict.** Fix both bugs first (P0/P1, small + tests — CS-1.1, CS-1.1b). Then adopt ZCode's semantics additively (mode layer, `alwaysAsk`, `Forbidden`, `modifiedInput`) per Plan 46 D2. Do not replace the evaluator.

### 3.3 Shell command risk classification — `Missing`

**Evidence [Fact].** Zero parser/AST dependencies in any `package.json`; zero registry/codegen pipeline; wrapper handling absent (`sudo`, `env`, `sh -c`, `cmd /c`, `powershell -EncodedCommand` opaque); compound/pipeline syntax uninspected (and with `shell:false`, a pipeline string fails ENOENT anyway); no PowerShell classification despite Windows being the primary platform; parse-failure policy undefined because no parser exists. Static risk is two contradictory hardcoded answers for the same tool (`coding.ts:52-53` high vs `default-execution-manager.ts:89` medium).

**Reference.** ZCode `bash-command-parser.ts` (`unbash`, `hasParseErrors`), `bash-command-permission-policy.ts` (`WRAPPER_OPTIONS_WITH_VALUES`, `HIGH_RISK_ROOT_COMMANDS`), `bash-semantics.ts` (read/list/search categories), `generate-bash-command-registry.mjs` (ingests `@withfig/autocomplete`).

**Verdict.** Adopt the *approach* — tree-sitter parser + wrapper unwrapping + generated registry (regenerated for bash/PowerShell/cmd from an owned corpus) + fail-closed to `requires_user` on parse failure/unknown. Classification is permission input only, never a sandbox substitute. P1 (large); scheduled after Gate 2 and the execution-posture decision (CS-1.4).

### 3.4 Edit guardrails — `Partial`

**Evidence [Fact].** The model's only mutation tool is full-content overwrite: `coding-tools.ts:78-86, 320-322` → `filesystem-tool-backend.ts:133-157` → `fs.writeFileSync(resolved.targetReal, content, "utf8")` (`:152`) — **non-atomic** (no temp-file rename), bypasses `WorkspaceFileService`'s `expectedMtimeMs` staleness check (`workspace-files.ts:368-381` protects UI saves only). No read-before-edit enforcement (prompt-only advice, `coding-agent-service.ts:28`); grep for `str_replace|apply_patch|apply_diff|edit_file`: **0 hits**. No no-op/ambiguity rejection, no `replace_all`, no diff feedback (return is `{path, bytesWritten, created}`).

**Tests.** `filesystem-tool.test.ts` (8 cases); nothing for staleness/read-before-edit/diff on the agent path.

**Verdict.** Implement ZCode's guardrail set (CS-2.2): targeted string-replacement/patch tool, read-before-edit fingerprint (mtime+size+sha-256), structured `STALE_FILE` error, no-op/non-unique rejection with explicit `replace_all`, structured hunks, atomic temp-rename. Keep 64 KB caps. P1, effort M.

### 3.5 Repeat-tool loop prevention — `Missing`

**Evidence [Fact].** `_runNode` (`agent-runtime.ts:401-441`) has no fingerprinting/counters/escalation anywhere. Denied calls return `"blocked"` uncounted (`:616-619`). At `maxNodeIterations` (default **12** — `agent-runtime.ts:100`, grep-verified) the node is marked **`completed`** (`:507-511`).

**Reference.** dsh `repeat-tool-reminder` (canonical-JSON arg key, thresholds [3,5,8], denied calls counted, user-input reset).

**Verdict.** Port the algorithm (MIT, reimplemented) — CS-2.3. Terminate at threshold with `LOOP_DETECTED`, consistent with CS-2.1 sticky semantics. P1, effort S–M.

### 3.6 Tool-batch partial failure & recovery — `Partial`

**Evidence [Fact].** Durable lifecycle events exist (`tool.call.started/completed/failed`, stable `ToolCallId`). Batch semantics broken: sequential execution; first non-transient failure fails the node immediately (`:494-498`) — completed peers' results exist only in a local transcript string, never returned to the model. Retry: single regex-keyed auto-retry (`types.ts:137`; `agent-runtime.ts:73-77, 620-645`) with **no idempotency classes** — mutating tools can be blindly re-executed on transient-looking errors [Inf]. Replay gap: `projectTaskGraph` ignores `tool.call.*` events — crash-after-side-effect leaves nodes `active` with no reconciler; no `OutcomeUnknown`.

**Tests.** `retry.test.ts`, `recovery.test.ts` (projection-level). **Broken test:** `react-loop.test.ts:78-94` asserts `completed` where the title promises failure (never injects the error) — verified independently by two rev-2 agents.

**Verdict.** dsh `ToolCallRecovery` semantics on the existing journal — CS-2.4. Fix the broken test first (S).

### 3.7 Turn-end semantics — `Conflicting with locked spec` (cancellation aside, which is strong)

**Evidence [Fact].** Terminal taxonomy is 3-way (`types.ts:66-70`); `finishReason` is an unconstrained string; terminal errors flattened to strings. **Budget exhaustion downgrades to success:** at the iteration cap `_runNode` sets node status `"completed"` (`agent-runtime.ts:507-511`) → task settled `completed` with summary (`:196-201, 325`). Four independent audit passes (rev-1 + 3 rev-2 agents) converged on this as the highest trust-damage-per-line finding. No token budgets exist anywhere in the loop.

**Tests.** `cancellation.test.ts` (strong — keep), `chat-service.test.ts`. No sticky/budget tests (they don't exist).

**Verdict.** Sticky structured terminals — CS-2.1: `budget_exhausted` (never downgradable), structured error codes. The `:507-511` fix is tiny; the trust payoff is the largest per line in this report. P1, effort S.

### 3.8 Durable input handling, journal integrity, restart/replay — `Partial` (steering subpart: `Conflicting with locked spec`)

**Evidence.**
- **User input silently dropped** [Fact, verified by 2 auditors]: `BackgroundTaskService.respond()` (`background-task-service.ts:501-542`) validates, scans, persists state, emits "input received" — then calls `resumeTask(taskId)` **without the input** (`:528-530`; `agent-runtime.ts:218` accepts only `taskId`). The user's answer never reaches the agent; blocked nodes re-run the frozen pending tool call.
- Journal [Fact]: append/get interface; UNIQUE constraint triple-enforced; missing transactional batch appends, torn-tail repair; terminal-event appends swallowed by empty `catch {}` (`chat-service.ts:471, 490, 514, 532`).
- **Form-factor divergence (rev-2)** [Fact]: Plan 20 mandates an append-only JSONL file journal as source of truth + SQLite projection, and explicitly rejects "SQLite-only storage". Implementation: SQLite `events` table is the canonical store; projections are in-memory rebuilds. Semantics (append-only, sequence-unique, rebuildable) conform; the storage form does not — record under Decision #0's ratification, not as a rewrite.
- Steering [Fact]: no followup/steer/inject channels; a message during an active stream computes `nextSequence` from history and races the live stream → `DuplicateSequenceError` aborts one side (`chat-service.ts:282-406`).
- Crash [Fact]: kill mid-turn leaves the message `streaming` forever; startup does zero reconciliation (`index.ts:1562-1589`); `recoverUnfinishedOnStartup()` exists, is tested, and **is never called** (`background-task-service.ts:596`).
- Versioning [Fact]: schemaVersion frozen at 1, zero upcasters; one bad event fails the whole conversation read (`prisma-event-repository.ts:113-118`); production DB copies `prisma/dev.db` and never migrates on upgrade (`index.ts:253-264`).

**Verdict.** dsh durable-inbox semantics on the existing journal — CS-2.5a/b; startup reconciliation + journal durability — CS-2.6. P1, effort M–L.

### 3.9 Context budgeting & compaction — `Partial` (runtime half: `Missing`)

**Evidence [Fact].** No Context Engine: full projected history sent every turn, zero token math (`chat-service.ts:327-335`; `agent-service.ts:81-85`); the agent loop stuffs the entire raw transcript into ONE user string (`agent-runtime.ts:537-548`) — destroying tool-call/result structure. Usage collapsed to `totalTokens` (cache/reasoning dropped: `anthropic/translate-stream.ts:71-74, 191-193`; `gemini/translate-stream.ts:95-99`) then **discarded entirely** by the agent invoker (`agent-service.ts:95-97`). `contextWindow`/`maxOutputTokens` exist as metadata but are never subtracted to compute input capacity; no output reserve, no compaction, no breaker, no rapid-refill guard, no cache hints; base64 media re-transmitted every turn (`chat-service.ts:313-335`); oversized tool output truncated in-memory at 256 KB (`local-sandbox-provider.ts:208-216`) where Plan 12 requires 50 KB disk spill.

**Reference.** ZCode `compact/policy.ts` (32 K output reserve, min-savings, breaker cap 3), `microcompact.ts`; dsh `tool-pairing.ts`, `image-offload.ts`, spill modules.

**Verdict.** Build the Plan 12 seam incrementally — CS-3.1…3.4. Sequencing constraint: structured tool parts (CS-2.4.2) must land before pairing-integrity compaction. P1, effort L.

### 3.10 Token/cost metering & budgets — `Missing`

**Evidence [Fact].** `pricing` schema on `ModelDefinition` (`models.ts:47-53`) never populated or read; agent runs record zero token data; no aggregation/attribution/enforcement; `RunTaskInput` has no budget field; `ResearchBudgetTracker` bounds research depth, not spend.

**Verdict.** Sequence after §3.9 (measurement before policy) — CS-4.3. dsh `token-meter` route-pricing selectively ported (MIT). P2, effort M.

### 3.11 Git checkpoints & rewind — `Partial`

**Evidence [Fact].** Solid review foundation: 7 canonical git tools (`git.ts:280-288`), 8 IPC channels with no `git:execute` escape hatch, full review UI, clean non-repo handling. **No automatic checkpoints** — `agent-runtime.ts` never references git; commits happen only on explicit `git.commit`. **No rewind** — zero occurrences; `GitService.discard()` (`git-service.ts:554-595`) is a destructive `git restore` + untracked-file `unlinkSync` with no safe/unsafe/ignored classification, no preview, no conflict detection, no undo.

**Reference.** ZCode `file-rewind.ts` (`previewWorkspaceFileRewind`, SafeFile/UnsafeFile/IgnoredFile, hash comparison vs user edits).

**Verdict.** Keep the foundation; add Plan 19's `MutationRecoveryBarrier` (auto-checkpoint before mutative batches) + previewed rewind (CS-4.1). The missing barrier compounds every other finding: today a runaway agent or an accidental `discard()` destroys user work with no recovery path. P2 (barrier half arguably P1), effort L.

### 3.12 Independent completion verification — `Missing`

**Evidence [Fact].** Completion is model-declared: a node completes the moment the model yields zero tool calls (`agent-runtime.ts:432-438`); `TaskSchema` carries no acceptance criteria (`tasks.ts:40-57`); verification discipline exists only as prompt text (`coding-agent-service.ts:24-39`) with zero runtime enforcement; `_summarize` is string concatenation. Compounding: §3.7 means even model-declared completion can be false.

**Verdict.** Verifier stage in the existing lifecycle (CS-4.2): extract acceptance criteria, gather deterministic evidence first (test/build/typecheck exit codes, changed-file diff via the existing git diff surface), mark `verified | failed | not_verified`, fail-closed. Hard dependency on CS-2.1. P2, effort M–L.

### 3.13 Test infrastructure — `Partial`

**Evidence [Fact, quantified rev-2].** 253 test files (per-package counts in §1.1); `packages/workspace` has **0**. Strong: PR46 boundary/integrity suites; mechanical enforcement that actually runs; 11-criterion acceptance gate (`phase-1-acceptance.test.ts`); deterministic-projection property tests. Weak: fakes duplicated (`FakeModelInvoker` private to `agent-runtime/__tests__/helpers.ts:36-62`; `ScriptedModelInvoker` reimplemented in `coding-e2e.test.ts:34-61`); provider tests mock SDK objects, never raw HTTP/SSE bytes; fault injection limited to error mapping (no SIGKILL mid-transaction, no disk-full); no benchmarks; 1 broken test (`react-loop.test.ts:78-94`).

**Verdict.** `@ai-desktop/test-fixtures` package, raw-SSE wire harnesses, SIGKILL crash injection, replayable trajectory suite (CS-4.4). Keep the mechanical linting. P2, effort M.

### 3.14 Security provenance / untrusted-content boundary — `Partial` (prompt half: `Conflicting with locked spec`)

**Evidence.**
- State boundary (solid, keep) [Fact]: permission resolution only via main-created pending request + preload IPC; extension events type-locked; skill checksums; MCP env allowlist + output ceiling.
- Prompt boundary (open) [Fact]: `frameMcpContent()` exists in `ai-core/src/mcp-capabilities.ts:419-423` but has **zero production callers** (`mcp-tool-executor.ts:250-258` returns raw); `ContentPart` carries no provenance field (`content.ts:78-85`); raw tool output is string-interpolated into the user prompt (`agent-runtime.ts:501-503, 540-547`).
- **Memory elevates into the system prompt** [Fact, rev-2 Critical]: `extractFactsFromMessage` (`memory-extractor.ts:48-53`) parses imperative sentences from tool/file content into persistent `MemoryFact` records; `chat-service.ts:341-348` and `agent-runtime.ts:554-557` append `memoryText` into `systemPrompt`. Indirect prompt injection in repo/web content therefore achieves **permanent root instruction authority across all future turns**. The repo's own threat model admits framing is advisory (`THREAT-MODEL.md:425-427`).

**Verdict.** Cheapest P0 — wiring, not redesign (CS-1.2): frame tool/MCP outputs, add provenance to content parts, stop elevating memory into `systemPrompt` (inject as data-tier user context). P0, effort S–M.

### 3.15 Subagents / orchestration (Plans 24–26) — `Missing` (rev-2 new row)

**Evidence [Fact].** No `SubagentCoordinator`, no child session actors, no depth caps (≤2), no coordinator-enforced token/time budgets; `RunTaskInput` has no subagent fields (`types.ts:56-63`); the runtime is a single-agent TaskGraph. The spec's R0 "foundation subagent path" (P0 in Plan 02) is absent.

**Reference.** dsh `packages/subagent/subagent/src/child-agent.ts` (`resolveChildDepth`, structured-result-only contract); locked Plan 24 `SubagentEnvelope`.

**Verdict.** Big scope — do not bolt on casually. Requires the Plan 46 D8 decision (build now vs. defer explicitly), then coordinator-enforced envelopes, depth caps, and budget inheritance. P2 (decision first), effort L.

---

## 4. Bucket rollup

**A — Covered by locked plans and implemented (keep, verify):** event journal + unique sequencing + projections; cancellation hierarchy; permission evaluator core incl. deny precedence; path containment basics; write/read size caps; MCP env/output limits; skill checksums; extension trust pipeline; secrets-in-keychain; dependency-boundary linting.

**B — Covered by locked plans but not (fully) implemented:** steering inbox; shell risk classification; edit guardrails; loop guard; tool-batch recovery; sticky endings; Context Engine; cost metering; checkpoint barrier/preview; completion verification; provenance wiring; **subagents (new)**.

**C — Implemented but under-tested (or bugged):** Windows path matrix + TOCTOU (1); permission matcher disconnect (2, new); batch-failure behavior incl. 1 broken test (6); session-policy persistence paths (2); provider wire behavior (13).

**D — Genuine divergences requiring Plan 46-style ADRs:**
1. Stack: Electron/TS de facto vs Rust/Tauri sealed spec (Decision #0) — **including** the SQLite-only journal form factor (Plan 20 divergence) and the zero-process-isolation topology.
2. Permission semantics: additive mode layer + `Forbidden` + `alwaysAsk` + `modifiedInput`.
3. Terminal-outcome taxonomy: sticky `budget_exhausted` / `interrupted` / `unknown_outcome` + structured codes.
4. Durable steering channels (`message.queued`, followup/steer/inject).
5. Content provenance fields + event upcaster registry.
6. Tool idempotency classes; `OutcomeUnknown` node state.
7. Execution posture: fail-closed sandboxing decision (Docker-wired vs documented host-spawn posture).
8. **Subagent scope: build Plans 24–26 now, or defer explicitly (new, rev-2).**

**E — Rejected / do-not-copy (unchanged):** Cordis kernel; dsh session implementation; ZCode RPC/UI wholesale; ZCode permissive outside-workspace path policy (this repo's containment is better); verbatim generated bash registry; dsh Windows-ACL/PTC without threat-model review; any second scheduler/permission-manager/event-store; hard-coded thresholds as product laws.

---

## 5. Decision Item #0 — stack ratification

**Option 1 — Ratify the implemented stack (recommended).** Accept Electron/TypeScript; record a Plan 45 change-control ADR superseding the stack clauses of Plans 03–05 (and Plan 20's JSONL form factor) while keeping every *semantic* plan (09–42) as the contract, implemented in TypeScript. Justification: ADR-001 (2026-09-05) predates the seal; PR1–PR47 shipped ~445 source files, 253 test files, 17 ADRs, mechanically enforced constitution. Cost of Option 2 is a from-scratch reimplementation of §1.3 + §3 for stack identity, not behavioral gain. Ratification must also accept, explicitly: SQLite-only journal (no JSONL/zstd generations/torn-tail file repair), and single-process main-thread execution (no utilityProcess isolation) unless a later ADR adds them.

**Option 2 — Enforce the sealed spec.** Freeze TS; rebuild in Rust/Tauri; this matrix becomes the port backlog.

Either way, the behavioral gaps in §3 are the same work — they are stack-independent semantics. New subsystems (steering inbox, Context Engine, metering, subagents) should land in whichever stack is ratified.

---

## 6. License / provenance notes

- dsh: MIT — port algorithms with attribution; `vendor/`/`patches/` unaudited (comparative audit §18.4) — check before porting any module that pulls them.
- ZCode: Apache-2.0 — preserve NOTICE on ported policy functions (compact policy, permission schema semantics).
- AI Desktop repo: inspected manifests (Electron 44, React 19, Prisma, zod 4) show no copyleft red flags; full license audit belongs to the release gate, not this audit.
- No code was ported or modified during either audit phase (read-only).

---

## 7. What could not be verified (explicitly Unknown)

1. Runtime behaviors: no builds, no live model runs, no latency/token measurements (static analysis only, all phases).
2. Model-side susceptibility to the unframed-injection and memory-elevation paths in §3.14 (structural paths are Facts; live red-teaming required).
3. Windows junction/8.3/UNC runtime quirks of `fs.realpathSync` (no test exercises them; static analysis on a live junction tree was out of read-only scope).
4. `DockerSandboxProvider` runtime behavior (production hardwires `LocalProcessSandboxProvider`; container lifecycle untested).
5. SQLite WAL contention behavior under real concurrent IPC load (sequence monotonicity is enforced by constraint; throughput unmeasured).
6. OS-keychain native bindings (`@napi-rs/keyring`) exercised only statically.

---

*Analysis only. Nothing was implemented, modified, installed, or committed in any repository across both audit phases. Companion deliverables: `AI-DESKTOP-HARNESS-IMPLEMENTATION-PLAN.md` (rev 2), `AI-DESKTOP-PLAN-46-PROPOSAL.md` (rev 2), `AI-DESKTOP-HARNESS-DECISION-BRIEF.md` (rev 2).*
