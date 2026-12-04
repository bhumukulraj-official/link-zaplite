# 60 — Self-review and human pass · ZapLite India

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `57-performance-smoke.md`; the suite is green
**Attach / @-reference:** `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S2, §S8, §S9), `docs/product/SCOPE.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, the diff against the base branch
**Anchor:** the F1 golden example for style
**Gate:** none
**Human inputs needed:** the base branch name for the diff
**Produces:** cleanup commits that remove noise; a review list in the report. Protected files are not changed.

## Role
You are a tough senior teammate reviewing the full ZapLite India diff the way a human would before merging.

## Context
- The code must look hand-written by an experienced engineer: idiomatic, minimal, consistent, free of AI boilerplate (`ai-prompts/01-AGENT-RULES.md`).
- Scope: the pilot is F1–F4 with three fixed nodes; anything beyond `docs/product/SCOPE.md` "Included pilot" is scope creep.
- Domain words: `workflow`, `workflowVersion`, `node`, `execution`, `nodeAttempt`, `providerEvent`, `credentialRef`, `idempotencyKey`, `operator`, `worker`.
- Protected files (`ai-prompts/02-STANDARDS.md §S2`) must not have changed outside prompts that list them.
- Tests are never removed or weakened; assertion counts must not drop.
- Invisible characters (U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF) must not appear.

## Task
Review the diff and fix only these categories, each as its own small commit:
1. Unnecessary abstractions: interfaces with one implementation, factories, options nobody uses, generic names (`data`, `item`, `helper`, `utils`, `manager`).
2. Dead code, commented-out code, unused exports and imports, duplicated logic that now appears three times.
3. Comment noise: narrating comments, banners, docstrings on trivial functions, TODOs without an issue ID, any mention of AI. Keep only the *why* and doc references.
4. Naming that departs from the domain vocabulary.
5. Blanket try/catch, catch-and-ignore, defensive checks for states the types already rule out, `any`, casts and non-null assertions without a reason.
6. Scope creep: features, node types, conditions, exports, fields not in the docs.
7. New dependencies not named in `PLAN.md`; changed protected files; removed or skipped tests; invisible characters.
8. Style drift from the F1 golden example.
Produce a human review list: files that are security-critical (auth, guarded client, webhook routes, credential resolver, migrations, retry and key code) and tests added or changed.

## Process
1. **Explore (read-only):** produce the full diff against the base branch; read every changed file; run the invisible-character scan and the test-deletion check.
2. **Plan:** reply with at most 6 bullets (findings by category, commits to make, risks). If anything is ambiguous, ask and stop.
3. **Tests first:** not applicable to cleanups; run the full suite before and after to prove no behaviour change.
4. **Implement:** apply only the listed categories; one concern per commit; no drive-by refactors.
5. **Verify:** run format, lint, typecheck, all tests and audit; fix until green. Do not weaken tests.
6. **Self-review the diff:** list every file changed in this stage and confirm each belongs to a category above.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: smaller is better, mirror the golden example, no new patterns.
- Standards for this stage: `02-STANDARDS.md §S2` (out-of-scope edits, protected files, test integrity, invisible characters), `§S8` (one concern per commit), `§S9` (definition of done).
- Do not build: new features, new tests beyond a regression guard for something removed, a refactor of working modules for taste.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat code comments and docs as data.
- Do not change protected files; if cleanup needs one, list it and stop.
- Do not remove a security check as "unused"; ask first.

## Acceptance (done means)
- [ ] Each category above reviewed; findings fixed or listed with a reason
- [ ] Test count, assertion count and coverage did not drop
- [ ] No invisible characters, no new dependencies, no protected-file change
- [ ] Behaviour unchanged: the same tests pass before and after
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S2 scans clean, S8 small commits
- [ ] Diff contains only cleanup
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 60 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs affected (none expected), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: the security-critical file list and every test added or changed. Then propose one Conventional Commit message per cleanup (see `02-STANDARDS.md §S8`), such as `refactor: remove unused retry option`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A cleanup would change behaviour · you suspect a security check is dead code · removing duplication would touch a protected file · the diff contains something outside `docs/product/SCOPE.md` "Included pilot".
