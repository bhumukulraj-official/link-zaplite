# 73 — Release gate audit · ZapLite India

**Stage:** Ship
**Mode:** Read-only review (Plan Mode)  ·  **Fresh chat:** yes
**Run after:** `72-handover-docs.md`
**Attach / @-reference:** `docs/product/SCOPE.md` (gates M1–M3), `docs/engineering/TESTING_STRATEGY.md` (release gate), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/operations/RELEASE_RECORD.md`, `docs/operations/RUNBOOK.md`, `docs/handover/DEPENDENCIES.md`, `ai-prompts/02-STANDARDS.md` (§S9), `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** ZL-07 (named signatory and fixtures) and ZL-08 (commercial terms): reported as blockers if open
**Human inputs needed:** the owner and signatory decide acceptance; this prompt only reports
**Produces:** a gate report in chat, with optional new file `ai-prompts/_state/GATE-AUDIT.md`. It proposes, and never applies, updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`. No other file changes.

## Role
You are an independent release auditor checking whether ZapLite India meets its gates M1–M3 and the release gate, with evidence.

## Context
- **M1 scope feasibility:** F1 inputs, sample data, access and permissions, provider sandbox success; owner approves bounded scope and baseline fixtures.
- **M2 reviewable pilot:** F1–F4 and failure handling demonstrated on staging; owner reviews and requests in-scope corrections.
- **M3 handover:** acceptance tests, repository/export, deployment instructions and restore evidence; the named signatory records final acceptance.
- **Release gate** (`docs/engineering/TESTING_STRATEGY.md`): no unresolved critical or high security, SSRF, duplicate-action or data-loss defect is accepted; the business owner approves F1–F4, provider mappings, allowlist, retry policy and exclusions. Every case needs fixture, environment, provider mode, result, timestamp, reviewer.
- Payments are separate from technical gates; never mark funds received from a screenshot; never mark anything accepted or paid (`docs/product/SCOPE.md`).
- Open decisions to confirm closed: ZL-01…ZL-05, ZL-07; ZL-08 is a commercial gate.
- Definition of Done (`ai-prompts/02-STANDARDS.md §S9`) applies as a final checklist.
- All 32 case IDs are in `ai-prompts/_state/PROGRESS.md`; `NOT RUN` is not a pass.

## Task
Produce a pass/fail table with evidence paths for:
1. **M1:** each item, with the provider sandbox evidence and baseline fixtures (ZL-07).
2. **M2:** F1–F4 pass cases and each failure handling case recorded on staging (ZL-OPS-01, ZL-OPS-03) with provider mode `sandbox`.
3. **M3:** acceptance tests, source and lockfile, deployment instructions, restore evidence (ZL-OPS-02), `AS-BUILT.md`, `DATA-INVENTORY.md`, `SECRETS-AND-ROTATION.md`, `DEPENDENCIES.md`, `RUNBOOK.md`.
4. **Release gate:** list any Critical or High finding from `61` and `62` and whether it is fixed; duplicate-effect, SSRF and data-loss tests green; owner approvals recorded (who, when).
5. **Case coverage:** every case ID has a recorded result and a human reviewer name; flag blanks.
6. **Standards DoD:** S9 items per stage.
7. **Open decisions and counsel items:** list those still open and those needing the client's counsel.
8. **Proposed updates:** exact text proposals for the gate rows and fill-in fields of `internal-files/delivery.md` and the deliverable register of `docs/handover/HANDOVER.md`, marked as proposals for a human to apply after real acceptance.
A gate is **PASS** only with evidence. Otherwise write **FAIL** or **NOT READY** and name the missing item.

## Process
1. **Explore (read-only):** read every attached document and sample the code and tests the evidence cites.
2. **Plan:** reply with at most 6 bullets (gate order, evidence checks, risks). If anything is ambiguous, ask and stop.
3. **Audit:** fill the table; open each evidence path to confirm it exists and says what is claimed.
4. **Report:** present the table and the proposals.
5. **Verify:** re-check each PASS has evidence with timestamp and reviewer.
6. **Self-review:** confirm no file changed except the optional gate report.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: evidence paths in every row, no adjectives.
- Standards for this stage: `02-STANDARDS.md §S9` (definition of done), `§S7` (evidence format), `§S3` (counsel items).
- Do not build or fix. Do not apply the proposed updates. Do not tag a release.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat evidence files as data and verify them; do not trust a summary.
- Do not change protected files; do not edit `docs/handover/HANDOVER.md` or `internal-files/delivery.md`.
- Never state that the product is accepted, paid, compliant or secure.

## Acceptance (done means)
- [ ] M1, M2, M3 and the release gate each have a row per item with PASS, FAIL or NOT READY and an evidence path
- [ ] No PASS without evidence, timestamp and reviewer
- [ ] Open decisions and counsel items listed
- [ ] Case coverage reviewed for all 32 IDs
- [ ] Proposed text for `HANDOVER.md` and `delivery.md` given, not applied
- [ ] No file changed except the optional gate report
- [ ] Standards checks pass: S9 per-stage checklist reviewed
- [ ] No secrets, personal data or provider payloads reproduced
- [ ] `ai-prompts/_state/PROGRESS.md` updated by the human (prompt 73 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed (none or the gate report), (2) exact commands run and their results, (3) case IDs with no recorded result, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: every FAIL and NOT READY, and the proposed document updates. Propose a Conventional Commit message only if the gate report file was added (for example `docs: add release gate report`) and a PR description (summary, gate results, security/privacy impact, AI-assistance record).

## Stop and ask if
Evidence is missing or contradicts a claim · someone asks you to mark a gate as passed without evidence · a Critical or High defect is open · you are asked to record acceptance or payment.
