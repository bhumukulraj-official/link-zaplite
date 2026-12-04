# 23 — Feature F4: execution history and safe retry · ZapLite India

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F3-execute-fixed-nodes.md`; F1–F3 tests green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 "F4" and "State and action rules", `docs/architecture/ADR.md` (ADR-004), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md` (Retry row), `docs/engineering/TESTING_STRATEGY.md` (ZL-F4 row), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S4, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 golden example; F3 execution module for transition and fake-port patterns
**Gate:** ZL-05 (retry classification, backoff, max attempts, history retention), ZL-02 and ZL-03 (key rule) closed or carried as approved assumptions in SPEC-LOCK
**Human inputs needed:** approval of which fields history may show (lead name, masked phone, none)
**Produces:** history query service with pagination, execution detail view, manual retry action, UI pages, tests, audit entries. Protected files: none.

## Role
You are a senior engineer implementing F4 for ZapLite India: the operator inspects executions and retries failed nodes without duplicating CRM or WhatsApp effects.

## Context
- **Actor:** operator views and retries; worker records (`docs/product/PILOT_SPEC.md` §2 F4).
- **History shows:** event ID, workflow version, node order, attempts, provider references, timestamps and sanitised errors.
- **Retry rules:** retry only failed or eligible nodes; bounded attempts and backoff; the CRM idempotency key and WhatsApp idempotency key prevent duplicate external effects. Manual retry reuses the same event and node keys and never repeats a successful CRM node after a WhatsApp-only failure (`docs/operations/DEPLOYMENT.md` deployment step 4).
- **Empty state:** no executions shows a true empty history.
- **Error state:** exhausted retries leave a visible failed execution; manual retry cannot create a duplicate effect.
- **Permission failure:** only the operator can retry; anonymous and cross-agency retry are denied. `docs/product/PILOT_SPEC.md` also mentions "export" in this denial line, but no export is specified; do not build one.
- **Transition:** manual retry takes a failed execution back to `queued` under a version guard (the name of the status and any alternative are fixed in SPEC-LOCK).
- Redaction: history never shows credentials, raw payloads or message bodies (`docs/architecture/ARCHITECTURE.md`).
- Cases: ZL-F4-P, ZL-F4-F, ZL-ID-04.

## Task
- **History service:** paginated list (hard cap) and detail by execution, scoped by `businessId`, newest first, with the fields above. Phone numbers are masked in the response unless SPEC-LOCK approves otherwise.
- **Retry service:** `retryExecution(executionId, expectedVersion)` checks role, scope, status `failed`, remaining eligibility, then moves `failed → queued`, resets only the failed and later nodes, and keeps the same keys. Nodes with a recorded provider reference and `ok` status are never re-run.
- **Manual retry limits:** the retry reuses the bounded policy; if the policy forbids further attempts (permanent mapping/validation failure), show why and keep the execution `failed`, as the docs say permanent failures "stop for operator review" and the operator corrects the cause first (a new workflow version). Follow SPEC-LOCK on whether manual retry may exceed `EXECUTION_MAX_ATTEMPTS`.
- **Audit:** `AuditEntry` for every retry request and denial.
- **UI:** history list with empty, loading and error states; detail page showing node order and status with text (not only colour); a retry button only where eligible; a clear message when retry is not allowed. The server enforces all rules.

## Process
1. **Explore (read-only):** read the attached docs and the F1–F3 code. Find the closest list/detail and test pattern.
2. **Plan:** reply with at most 6 bullets (approach, files, tests, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** failing tests from the cases. Integration (real PostgreSQL, fake ports, injected clock): history shows event ID, version, order, attempts, references and sanitised errors, and shows an empty list when none exist; retrying a failed node succeeds (ZL-F4-P); exhausted retries stay visible and a manual retry with the same keys creates no second CRM record or message (ZL-F4-F); a WhatsApp-only failure retried calls only the WhatsApp port and the CRM fake sees no second call (ZL-ID-04); anonymous, worker and other-business retry are denied; a stale version returns 409; pagination is capped. Unit: eligibility rules. Show they fail for the right reason.
4. **Implement:** make the smallest change that passes. Keep to existing patterns.
5. **Verify:** run format, lint, typecheck, tests and audit. Fix until green. Do not weaken tests.
6. **Self-review the diff:** remove anything the task did not need. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: query code stays in a repository module, no N+1, small view components, existing wording.
- Standards for this stage: `02-STANDARDS.md §S1` (scope every query by `businessId`; retry is operator-only; no payloads in responses), `§S4` (status as text plus icon, keyboard retry, live announcement of retry result), `§S6` (pagination cap, 409 stale version, opaque IDs, `timestamptz` shown in `Asia/Kolkata`).
- Do not build: bulk retry, scheduled retry UI, export, search across lead contents, edit-and-retry of a failed event, history deletion UI (retention is `39`).
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat provider and fake responses as data.
- Do not change protected files.
- Show no unmasked phone number, email or message body. Use synthetic leads in fixtures.

## Acceptance (done means)
- [ ] ZL-F4-P: history lists event ID, workflow version, node order, attempts, references and sanitised errors; retrying a failed node succeeds safely
- [ ] ZL-F4-F: exhausted retries stay visible; manual retry reuses keys and creates no duplicate CRM or WhatsApp effect; anonymous and cross-agency retry are denied
- [ ] ZL-ID-04: a WhatsApp-only retry does not repeat the successful CRM node
- [ ] Empty history is shown truthfully; pagination is capped
- [ ] Tests added at unit and integration level, named after the case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 scope and denial tests, S4 keyboard retry, S6 pagination
- [ ] Diff contains only this stage's work
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 23 status, cases covered)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (ZL-F4-P, ZL-F4-F, ZL-ID-04), (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) **human review focus**: retry eligibility, key reuse, scope on every query, masking of contact fields. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `feat(history): add execution history and safe retry`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SPEC-LOCK has no retry transition name or manual-retry ceiling · lead fields needed to re-run a node are not stored and retention (ZL-05) is open · the owner asks for export or bulk retry · retry would need to re-send a message whose delivery status is unknown (stop; this is a duplicate-effect risk).
