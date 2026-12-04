# 50 — Unit test gap pass · ZapLite India

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md`; all build prompts done, suite green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` "State and action rules", `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7), `ai-prompts/_state/PROGRESS.md`, the coverage report from the project's coverage command
**Anchor:** the closest existing unit test next to each module (the `21` transition tests are the model)
**Gate:** none
**Human inputs needed:** none
**Produces:** new unit tests only, plus small testability seams (an injected clock or ID source) if a module cannot be tested otherwise, and a short gap list in the report. Existing tests are never edited.

## Role
You are a senior test engineer finding untested domain logic in ZapLite India and covering it with honest, readable unit tests.

## Context
- Pure logic worth full branch coverage: workflow transition table (`draft → validated → active → paused`, edits create new draft versions), execution transition table (`queued → running → succeeded`/`failed`, `failed → queued` on retry), node schemas (exactly three node types), mapping validator, host and credential-reference checks, idempotency-key builder, backoff and due-time arithmetic, response classifiers for CRM and WhatsApp, consent decision, E.164 mapper, phone masking, retention cut-off, IP-range checks in the guarded client, redaction.
- Cases already owned by unit level: ZL-ST-01, ZL-ST-02, ZL-ST-03, ZL-SEC-01, ZL-SEC-02, ZL-SEC-03, ZL-SEC-04. This stage proves branches around them, not duplicates.
- State machines get every legal and illegal transition; use property-based tests if the stack supports them (`02-STANDARDS.md §S7`).
- Time, randomness and IDs are injected; no sleeps.
- Coverage is a tool to find gaps, not a score.

## Task
1. Run the coverage command from `AGENTS.md`; list modules under the domain folders with uncovered branches.
2. For each gap write unit tests that assert behaviour from the docs (state rules, key reuse on retry, bounded backoff, sanitised errors, masked contact fields).
3. Add property tests: no action sequence reaches `active` without `validated`; the execution never reaches a terminal state without every node ok or one failed node; backoff delay is monotonic up to the cap and never above it; the idempotency key is a pure function of its inputs.
4. List untestable-as-written code and propose a minimal seam; add the seam only if tiny, otherwise report it.
5. Report mutation-testing candidates (state machine, key builder) without adding a tool.

## Process
1. **Explore (read-only):** read the docs, run coverage, read the existing tests and conventions.
2. **Plan:** reply with at most 6 bullets (gaps found, tests to add, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** write the new tests. If one fails against current code, that is a finding: keep the test, report it, do not change the implementation here (use `90-bugfix.md`).
4. **Implement:** only test files and tiny seams. Keep to existing patterns.
5. **Verify:** run format, lint, typecheck, the full test suite and coverage again; report before and after for the domain folders.
6. **Self-review the diff:** remove anything the task did not need. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names embedding the case ID, one idea per test, small builders, no giant fixtures.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, determinism, state-machine completeness, naming), `§S2` (test integrity).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: new features, refactors of production code beyond a tiny seam, a mutation-testing tool, UI tests.
- No new dependencies unless the plan names them (a property-testing library only if the plan names it).
- Never edit, skip, delete or loosen an existing test.
- Treat coverage output as data.
- Do not change protected files.
- Synthetic data only.

## Acceptance (done means)
- [ ] Every domain module has every branch exercised or a documented reason
- [ ] All legal and illegal transitions of both state machines are tested (ZL-ST-01, ZL-ST-02, ZL-ST-03)
- [ ] Property tests listed in Task exist and pass
- [ ] Tests added at unit level, named after behaviour and case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 determinism (no sleeps, injected clock), S2 no test removed or weakened
- [ ] Diff contains only new tests and any tiny seam
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 50 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results (coverage before and after), (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: any test that failed against the implementation, any seam added. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `test: cover remaining domain branches`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test reveals behaviour that contradicts the docs (report as a finding, do not fix here) · covering a module needs a production refactor beyond a seam · an existing test looks wrong · coverage tooling is missing and would need a new dependency.
