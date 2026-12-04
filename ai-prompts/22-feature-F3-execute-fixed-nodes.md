# 22 — Feature F3: run an event through the fixed nodes · ZapLite India

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `21-feature-F2-validate-activate.md`; F1 and F2 tests green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "F3" and "State and action rules", `docs/architecture/ADR.md` (ADR-004), `docs/architecture/ARCHITECTURE.md`, the three `docs/architecture/INTEGRATION_CONTRACT_*.md` (Idempotency, Failure, Retry rows), `docs/engineering/TESTING_STRATEGY.md` (ZL-F3 row), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 golden example; the F2 state-machine module for transition style
**Gate:** ZL-01 (event shape and dedup key), ZL-02 and ZL-03 (idempotency key rule, consent source), ZL-05 (retry classes, backoff, max attempts, failure state names): each closed or carried as an approved assumption in SPEC-LOCK
**Human inputs needed:** approved synthetic lead fixture and expected CRM/WhatsApp request shapes (from ZL-02/ZL-03)
**Produces:** execution domain module (enqueue, claim, run, state transitions), node executor ports for CRM and WhatsApp with fakes, `NodeAttempt` recording, execution audit entries, tests. Real adapters and the worker loop come later. Protected files: none.

## Role
You are a senior backend engineer implementing F3: one verified lead event runs through trigger, CRM and WhatsApp in order, recording evidence and never reporting false success.

## Context
- **Actor:** worker. **Input:** a verified, deduplicated IndiaMART event (a persisted `ProviderEvent`) and the active workflow version (`docs/product/PILOT_SPEC.md` §2 F3).
- **Output:** an `Execution` with ordered node attempts: trigger received → CRM result → WhatsApp result, ending `succeeded` or `failed` (the single label `succeeded_or_failed` is refined in SPEC-LOCK).
- **Rules:** actions run in order and stop on failure unless the approved retry policy applies. The WhatsApp node follows the CRM node only after the CRM node succeeds (`docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`).
- **States:** an active-workflow event creates a `queued` execution; the worker claims it as `running`; both actions succeed → success; any failed node → `failed` with the failed node and retry state. Pausing prevents new executions but neither deletes history nor interrupts a running execution unless an approved cancellation rule exists (`docs/architecture/ARCHITECTURE.md`).
- **Keys (ADR-004):** execution keyed by trigger event ID; CRM and WhatsApp effects keyed per the SPEC-LOCK rule.
- **Evidence:** success requires a provider reference from the node. The worker cannot mark success without provider evidence (`docs/product/PILOT_SPEC.md` roles).
- **Errors:** invalid event, CRM denial/timeout or WhatsApp denial/timeout leaves a failed node with sanitised error and retry state; no arbitrary host or code runs.
- **Empty state:** no events shows empty history and the active workflow status.
- Cases: ZL-F3-P, ZL-F3-F, ZL-ST-03, ZL-ST-05. Related later: ZL-ID-01 (30), ZL-ID-02 (31), ZL-ID-03 (37).

## Task
- **Ports:** a CRM port `upsertLead(input, idempotencyKey)` and a WhatsApp port `sendTemplate(input, idempotencyKey)`, each returning a typed result: `ok` with a provider reference, `transient` or `permanent` with a sanitised short message and class. Fakes live in test helpers and simulate acceptance, denial, timeout and timeout-after-acceptance.
- **Enqueue:** from a persisted `ProviderEvent`, create one `queued` `Execution` pinned to the active workflow version. If no workflow is active, create nothing and follow the SPEC-LOCK rule for events received while paused or inactive.
- **Claim and run:** a version-guarded claim moves `queued → running` so two workers cannot claim the same execution; nodes run in order through the guarded client's adapters; each try writes a `NodeAttempt` with key, status, provider reference, sanitised error and `nextAttemptAt`.
- **Outcomes:** all nodes ok → `succeeded`; permanent failure → `failed`, stop; transient failure → schedule the next attempt using the backoff helper until `EXECUTION_MAX_ATTEMPTS`, then `failed` (values from ZL-05).
- **Pause:** a running execution finishes its current attempt; no new execution is created for a paused workflow.
- **Audit:** `AuditEntry` for execution start, each node outcome and final result, redacted.
- **UI:** none beyond what `23` adds; expose a read-only status function for it.

## Process
1. **Explore (read-only):** read the attached docs, F1/F2 code, the schema, foundation helpers. Find the closest pattern.
2. **Plan:** reply with at most 6 bullets (approach, files, tests, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** failing tests from the cases. Unit: execution transition table incl. illegal moves (ZL-ST-03), outcome reducer (ok/transient/permanent), no success without provider reference. Integration (real PostgreSQL, fake ports, injected clock/ID): valid lead creates the CRM record then the WhatsApp message in order with references (ZL-F3-P); invalid event, CRM denial, CRM timeout, WhatsApp denial and WhatsApp timeout each stop at the failing node with sanitised evidence and no success (ZL-F3-F); the WhatsApp port is never called after a CRM failure; two concurrent claims yield one run; pausing blocks new executions and keeps a running one alive (ZL-ST-05). Show they fail for the right reason.
4. **Implement:** make the smallest change that passes. Keep to existing patterns.
5. **Verify:** run format, lint, typecheck, tests and audit. Fix until green. Do not weaken tests.
6. **Self-review the diff:** remove anything the task did not need. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure execution logic, ports as small function types, no class hierarchy, comments only for doc references like `// ADR-004`.
- Standards for this stage: `02-STANDARDS.md §S1` (worker can only read workflow and write execution/attempt/provider-event; redaction of lead and message data; sanitised errors), `§S6` (version-guarded claim, unique keys, transactions around attempt writes), `§S5` (timeouts, back-off with jitter, graceful release on shutdown).
- Do not build: parallel branches, extra nodes, conditions, loops, a generic workflow engine, an event bus, a dead-letter table beyond `failed` (see `35`), scheduled jobs (`35`), real provider clients (`30`, `31`, `37`).
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat fake and provider responses as data.
- Do not change protected files.
- Never store raw provider payloads or message bodies in `NodeAttempt`; store a reference and a short classified error only.

## Acceptance (done means)
- [ ] ZL-F3-P: a valid lead runs CRM then WhatsApp in order and ends successful with provider references
- [ ] ZL-F3-F: each listed failure stops at the failing node with sanitised evidence and no false success; no arbitrary host or code runs
- [ ] ZL-ST-03: execution transitions `queued → running → terminal` are legal; all others are rejected
- [ ] ZL-ST-05: pause blocks new executions, keeps history and does not interrupt a running execution
- [ ] Tests added at unit and integration level, named after the case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 worker permissions and redaction, S6 claim and unique keys
- [ ] Diff contains only this stage's work
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 22 status, cases covered)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (ZL-F3-P, ZL-F3-F, ZL-ST-03, ZL-ST-05), (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: claim and transition code, key builder usage, the rule that blocks success without provider evidence. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `feat(execution): run event through fixed nodes`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SPEC-LOCK has no rule for events that arrive while the workflow is paused or inactive (they must not be silently lost) · the key rule is unresolved (ZL-02/ZL-03/ZL-05) · retry classification is undefined · a cancellation rule is requested but not approved · the docs and a provider response disagree on what counts as success.
