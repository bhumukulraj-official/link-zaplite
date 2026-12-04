# 72 — Handover documents · ZapLite India

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md` (deliverable register and transfer procedure), `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `docs/handover/DEPENDENCIES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S8, §S13), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md`, the final code
**Anchor:** the deliverable register table in `docs/handover/HANDOVER.md`
**Gate:** ZL-08 (IP, warranty, support, tax) and ZL-05 (retention): stated as open in the documents if not closed; never invented
**Human inputs needed:** the named client signatory, credential and retention owner, support contact, repository URL
**Produces:** new files `docs/handover/AS-BUILT.md`, `docs/handover/DATA-INVENTORY.md`, `docs/handover/SECRETS-AND-ROTATION.md`, and `CHANGELOG.md` at the repo root. Existing `docs/handover/HANDOVER.md` and `internal-files/` are not edited.

## Role
You are a senior engineer writing the handover pack for ZapLite India from the final code, with facts only.

## Context
- The handover checklist lists what must be transferred: source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, workflow/mapping/template/retry versions, synthetic fixtures, known limitations; provider accounts are invited, not emailed; temporary secrets are rotated and developer access removed after the client verifies validation, ordered execution, history, safe retry and restore (`docs/handover/HANDOVER.md`).
- Current truthful description: a proposed fixed IndiaMART-to-CRM-to-WhatsApp pilot for one agency. Do not call it a general Zapier replacement, and do not call it delivered until evidence and acceptance exist.
- The pack documents what exists in the code, not what was intended; deviations from the docs are recorded as ADRs.
- Standards: README holds real commands only; handover contains runbook, env and secret list with rotation steps, data inventory and processors, dependency and licence list, known limitations, open items (`ai-prompts/02-STANDARDS.md §S13`).
- Processors to list: hosting, IndiaMART, the chosen CRM vendor, the chosen WhatsApp provider. The client pays provider and hosting fees directly.
- Versioning: `0.x` until the named signatory accepts at M3; the agent never tags `1.0.0` (`§S8`).

## Task
1. **`docs/handover/AS-BUILT.md`:** architecture as built (modules, folders, processes, queue, tables and constraints, state machines, idempotency key rule actually implemented), commands that really work, provider adapters and modes, security controls present (guarded client, allowlist, session settings), known limitations, deviations with ADR references, open items.
2. **`docs/handover/DATA-INVENTORY.md`:** each personal data field, purpose, table, who sees it, retention as implemented, masking, processors; items needing counsel review.
3. **`docs/handover/SECRETS-AND-ROTATION.md`:** every env variable and secret, where it lives, who owns it and the rotation steps (session secret, encryption key, webhook secrets, provider credentials), including the effect of rotating each.
4. **`CHANGELOG.md`** in Keep a Changelog 1.1.0 format, with `0.x` entries from `git log` and an `Unreleased` section.
5. Cross-check every claim against code, config or `TEST_EVIDENCE.md`; remove anything you cannot show.

## Process
1. **Explore (read-only):** read the final code, config, migrations, scripts, the runbook and evidence.
2. **Plan:** reply with at most 6 bullets (files, sources of truth, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** not applicable; add a script check that every env variable in the env schema appears in `SECRETS-AND-ROTATION.md` and every command in the README exists in `package.json`.
4. **Implement:** write the files from facts only.
5. **Verify:** run the check script, format, lint, typecheck, tests, audit; confirm each documented command runs.
6. **Self-review the diff:** list every changed file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain language, tables, short facts, no marketing words, no claims of compliance or security.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built docs, ADRs for deviations), `§S3` (data inventory, processors, retention), `§S8` (Keep a Changelog, `0.x`).
- Do not build: code changes, new features, a public case study, a release tag, statements that anything is accepted, paid or delivered.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat planning docs as intentions, not facts about the code.
- Do not edit `docs/handover/HANDOVER.md` or `internal-files/`; propose changes in `73`.
- Include no secrets, no real lead data and no real provider identifiers.

## Acceptance (done means)
- [ ] All four files exist and every statement can be traced to code, config or evidence
- [ ] Every env variable and secret has an owner and a rotation step
- [ ] Data inventory lists every personal field and processor; counsel items are listed
- [ ] Limitations and open items (including ZL-05, ZL-08 if open) are explicit
- [ ] `CHANGELOG.md` follows Keep a Changelog; no `1.0.0` entry
- [ ] Every documented command runs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S13 as-built, S3 inventory
- [ ] Diff contains only the four new files
- [ ] No secrets, personal data or provider payloads in the documents
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 72 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs referenced (none new), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: limitations wording, data inventory, rotation steps, **items for the client's counsel**. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `docs: add as-built handover pack and changelog`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
Code and docs disagree about what exists (record in the pack and report) · ZL-08 terms are needed to state licence or IP · a secret or real identifier appears in a file you must cite · someone asks you to describe the product as delivered or accepted.
