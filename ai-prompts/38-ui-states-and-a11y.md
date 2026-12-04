# 38 — UI states and accessibility · ZapLite India

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `37-integration-whatsapp.md`; F1–F4 screens exist
**Attach / @-reference:** `docs/product/PRD.md` "Non-functional baseline", `docs/product/PILOT_SPEC.md` §2 (empty, error and permission states per feature), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S4, §S12, §S1 errors), `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 editor page and the F4 history pages
**Gate:** none
**Human inputs needed:** a mid-range Android phone or an emulator profile for manual checks
**Produces:** consistent loading, empty, error and permission-denied components; layout fixes; form and focus fixes; live-region announcements; tests. Protected files: none.

## Role
You are a senior front-end engineer making ZapLite India's operator screens consistent, keyboard-usable and readable on a phone.

## Context
- UI scope: login, the three-slot workflow editor (F1), validation results and activate/pause (F2), execution history and detail with retry (F4). There are no public pages besides login and no display screens.
- `docs/product/PRD.md`: the UI must expose empty, loading and error states, keyboard-accessible controls and mobile-readable primary screens.
- Per-feature states (`docs/product/PILOT_SPEC.md` §2): F1 empty = three unconfigured slots; F1 error = node-level errors with the draft preserved; F2 error = a retryable validation error; F3/F4 empty = truthful empty history plus the active workflow status; F4 error = a visible failed execution with the failed node.
- Permission failures show a clear "not allowed" state and write no data; the server already enforces them.
- Stale writes return 409; the UI must explain and offer a reload.
- A failed provider call must never read as success; status text must say failed, retrying or succeeded with the node name.
- Users are staff of a digital marketing agency on varied devices; the owner confirms device targets (OPEN), so the standards defaults apply.
- Times display in `Asia/Kolkata`; phone numbers are masked.
- Case: ZL-BL-03 is proven in `56`; this stage prepares for it.

## Task
- **State components:** one loading, one empty, one error and one permission-denied component used by every page; each states what happened and what the operator can do.
- **Forms:** programmatic labels, errors as text with a suggested fix and an association to the field, error summary that receives focus after a failed submit, submit buttons that do not double-submit (disabled while pending), paste allowed in password fields.
- **Keyboard and focus:** logical tab order, visible focus, no focus trap, focus moves to the page heading after navigation, focus is never hidden under sticky UI.
- **Announcements:** a live region for validation result, activate, pause, retry result and saved draft.
- **Status display:** workflow and node statuses as text plus icon, with sufficient contrast (4.5:1 body, 3:1 large text and UI components); never colour alone.
- **Layout:** works at 320 px width and 200% zoom without two-dimensional scrolling; targets at least 24×24 CSS px; respects `prefers-reduced-motion`; no layout shift while data loads; small bundle on a slow network.
- **Session and conflict states:** expired session redirects to login without losing unsaved draft inputs where feasible; 409 shows a reload message.
- **No drag-and-drop** anywhere.

## Process
1. **Explore (read-only):** read the attached docs and every existing page, component and UI test. Note the F1 editor patterns to imitate.
2. **Plan:** reply with at most 6 bullets (components to unify, pages affected, tests, risks). If anything is ambiguous or a gate is open, ask and stop. If the docs leave a choice open, pick the most conservative reading and say so.
3. **Tests first:** failing component and integration tests: each page renders loading, empty, error and permission-denied states; a failed submit puts focus on the error summary; a status change is announced in the live region; statuses render a text label; a 409 shows the reload message; touching a retry button twice sends one request. Add one automated axe check per page as a failing test where violations exist today. Show they fail for the right reason.
4. **Implement:** make the smallest change that passes. Keep to existing patterns.
5. **Verify:** run format, lint, typecheck, tests and audit. Run the keyboard-only pass on each page once and note results. Fix until green. Do not weaken tests.
6. **Self-review the diff:** remove anything the task did not need. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: reuse the shared state components, semantic HTML first, ARIA only where HTML cannot express it, no CSS rewrites of untouched pages.
- Standards for this stage: `02-STANDARDS.md §S4` (keyboard, contrast, labels, live regions, 24 px targets, reflow, reduced motion, paste allowed), `§S12` (LCP/INP/CLS defaults and bundle discipline), `§S1` (generic error text; no stack traces or provider payloads in the UI).
- Do not build: a design system, themes, dark mode, a drag-and-drop canvas, charts, real-time push or polling, a notification centre, localisation beyond English unless SPEC-LOCK says otherwise, public display screens.
- No new dependencies unless the plan names them (an axe test helper is expected and must be verified).
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Do not change protected files except the lockfile for planned dependencies.
- Show no unmasked phone number, email, credential or message body in any state. Use synthetic data.

## Acceptance (done means)
- [ ] Every page has working loading, empty, error and permission-denied states matching the per-feature rules
- [ ] Forms are labelled, errors are textual with a suggestion, focus moves to the error summary
- [ ] Live announcements work for validate, activate, pause, retry and save
- [ ] Statuses use text plus icon and meet contrast
- [ ] 320 px and 200% zoom show no two-dimensional scrolling on key screens
- [ ] Tests added at component and integration level; axe has zero violations on each page
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S4 keyboard pass noted per page, S12 no obvious layout shift
- [ ] Diff contains only this stage's work
- [ ] No secrets, personal data or provider payloads in logs or fixtures
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 38 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (prepares ZL-BL-03), (4) new dependencies, (5) assumptions made, (6) open questions, (7) **human review focus**: shared state components, focus handling, status text and icons. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) such as `feat(ui): unify states and fix accessibility gaps`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The owner asks for a graphical node canvas or drag-and-drop · a page needs a library the plan does not name · the device and browser targets are stated and differ from the defaults · a design change would alter a feature's behaviour in `docs/product/PILOT_SPEC.md`.
