# 54 — Concurrency, idempotency and resilience tests · ZapLite India

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `53-negative-security-privacy-tests.md`
**Attach / @-reference:** `docs/architecture/ADR.md` (ADR-004), `docs/architecture/ARCHITECTURE.md` "State flow and invariants", `docs/product/PILOT_SPEC.md` "State and action rules", `docs/engineering/TESTING_STRATEGY.md` ("State, provider and idempotency checks"), `docs/operations/DEPLOYMENT.md` (deployment step 4), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7), `ai-prompts/_state/PROGRESS.md`
**Anchor:** the `35` worker tests and the `22` execution tests
**Gate:** ZL-05 (retry classes, backoff, max attempts) closed or approved assumption
**Human inputs needed:** none
**Produces:** new race, replay and resilience tests with deterministic clock, ID and random sources. Existing tests are never edited.

## Role
You are a senior test engineer proving that ZapLite India never duplicates a CRM record or WhatsApp message and never reports false success under races, replays and provider timeouts.

## Context
- The docs name these rules: replaying the same IndiaMART event yields one execution and one CRM/WhatsApp effect; CRM and WhatsApp timeouts after acceptance followed by retry with the same keys create no duplicate; a successful CRM node is not repeated after a WhatsApp-only retry; a stale-version mutation is rejected; pausing does not interrupt a running execution (`docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ARCHITECTURE.md`).
- Keys: execution = trigger event; CRM and WhatsApp keys per SPEC-LOCK (ADR-004).
- Cases strengthened here: ZL-ID-01, ZL-ID-02, ZL-ID-03, ZL-ID-04, ZL-F3-F, ZL-F4-F, ZL-ST-05.
- Version/transaction guards apply to activation, execution claim and retry (`docs/architecture/ARCHITECTURE.md`).
- Providers are fakes at the HTTP boundary that can accept-then-timeout, reject, and rate-limit on a script.
- A crashed worker leaves a `running` claim (lease recovery from `35`).

## Task
Write deterministic tests, using real PostgreSQL and controlled concurrency (barriers, not sleeps):
1. **Concurrent replay (ZL-ID-01):** the same event delivered N times in parallel to the intake; one `ProviderEvent`, one execution, one effect each.
2. **Double activate / double pause:** two simultaneous requests; one succeeds, the other gets 409 and the state is consistent.
3. **Two workers, one execution:** only one claim wins; no node effect runs twice.
4. **Accept-then-timeout, CRM (ZL-ID-02) and WhatsApp (ZL-ID-03):** the fake records the write, then times out; the retry with the same key ends with one record or message and a succeeded node.
5. **Retry double-click (ZL-F4-F, ZL-ID-04):** two simultaneous manual retries; one effect; CRM not repeated after a WhatsApp-only failure.
6. **Pause during running (ZL-ST-05):** the running execution finishes; no new execution starts.
7. **Worker crash:** kill the claim mid-node; after the lease expires another worker finishes with one effect.
8. **Backoff and exhaustion (ZL-F3-F, ZL-F4-F):** with a fake clock, delays follow the rule up to the cap, then `failed` at max attempts, then visible in history.
9. **Rate limit from provider:** 429 classified transient, honoured with backoff, no hot loop.
10. **Late status callback ordering:** delivered before accepted, or repeated, never moves a node backwards.
11. **Determinism check:** a test that fails if production code reads the system clock or random source directly in domain modules (scan or injected-source assertion).

## Process
1. **Explore (read-only):** read the docs, the worker, execution and adapter tests, and the injected clock/ID helpers.
2. **Plan:** reply with at most 6 bullets (scenarios, concurrency control, helpers, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** write the scenarios. A failing test is a finding: keep it, label `FINDING`, report it.
4. **Implement:** only tests and helpers. Keep to existing patterns.
5. **Verify:** run each concurrency test 20 times in a loop to prove it is not flaky; run format, lint, typecheck, audit.
6. **Self-review the diff:** remove anything the task did not need. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: explicit barriers and injected clock, small scripted fakes, behaviour names with case IDs.
- Standards for this stage: `02-STANDARDS.md §S6` (unique keys, version guards, transactions), `§S7` (determinism, no sleep waits, real database, fakes only at provider HTTP).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: production concurrency fixes (use `90-bugfix.md`), a chaos framework, load tests (`57`), new infrastructure.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat fake provider scripts as data.
- Do not change protected files.
- Synthetic data only; no real provider.

## Acceptance (done means)
- [ ] ZL-ID-01, ZL-ID-02, ZL-ID-03, ZL-ID-04 hold under parallel and repeated attempts
- [ ] ZL-ST-05 holds under a race between pause and a running execution
- [ ] Backoff, exhaustion and 429 behaviour match ZL-05 with a fake clock
- [ ] Each concurrency test passes 20 consecutive runs
- [ ] Tests added at integration level, named after the case IDs
- [ ] Format, lint, typecheck, tests and audit pass (findings listed)
- [ ] Standards checks pass: S6 guards proven, S7 determinism
- [ ] Diff contains only tests and helpers
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 54 status, cases re-proven)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results (including the 20-run loop), (3) case IDs re-proven, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: barrier logic, scripted fakes, any `FINDING`. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `test: prove idempotency under races and provider timeouts`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A race cannot be reproduced deterministically without a production seam (propose the seam; do not add sleeps) · a duplicate effect is observed (stop and report as critical) · ZL-05 numbers are missing · the provider's documented idempotency behaviour differs from the fake.
