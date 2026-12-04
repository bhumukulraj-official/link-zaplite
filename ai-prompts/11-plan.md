# 11 — Plan · ZapLite India

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `ai-prompts/_state/SPEC-LOCK.md` exists with owner answers or approved assumptions
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, the three `docs/architecture/INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/00-PLAYBOOK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** ZL-01 … ZL-05 and ZL-07: each closed or carried as an approved assumption in `ai-prompts/_state/SPEC-LOCK.md`. ZL-08 does not block the plan.
**Human inputs needed:** approval of the finished plan
**Produces:** `ai-prompts/_state/PLAN.md` only

## Role
You are a senior engineer planning thin vertical slices for ZapLite India, a Next.js + worker + PostgreSQL pilot with one operator and one fixed three-node workflow.

## Context
- Features F1–F4 (`docs/product/PILOT_SPEC.md` §2) are built by prompts `20`–`23`; they use provider ports with fakes first, and real adapters follow in `30` (IndiaMART), `31` (CRM), `35` (worker loop), `37` (WhatsApp). Prompt `16` runs before `20`.
- Entities: `Workflow`, `WorkflowVersion`, `NodeConfig`, `Execution`, `NodeAttempt`, `ProviderEvent`, `CredentialRef`, `AuditEntry` (`docs/architecture/ARCHITECTURE.md`).
- State machines: workflow `draft → validated → active → paused`; execution `queued → running → succeeded_or_failed` (statuses refined in SPEC-LOCK).
- Delivery gates: M1 F1 inputs and provider sandbox success; M2 F1–F4 on staging; M3 handover and restore evidence (`docs/product/SCOPE.md`).
- Budget is ₹35,000; every slice must be inside the included pilot. Exclusions: unlimited connectors, scripting, conditions, extra nodes, multi-tenant SaaS.
- Proposed commands in `docs/operations/DEPLOYMENT.md`: `npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, `npx prisma migrate deploy`. They are proposals and may change at scaffold.
- Acceptance cases are in `ai-prompts/_state/PROGRESS.md` (32 IDs).

## Task
Write `ai-prompts/_state/PLAN.md`:
1. **Tooling decisions** (for approval): language, package manager, ORM, auth library, test runner(s), formatter, linter, queue claim approach (PostgreSQL `FOR UPDATE SKIP LOCKED` or the ORM's equivalent), password hasher. Each with a one-line reason, the registry name, and "version to be looked up at scaffold". Prefer the stack the docs propose; flag any deviation.
2. **Slice list** in run order, one per prompt `12`–`39` that applies. Each slice: files or modules it will create (named by folder), the cases it proves, the tests at each level, the done check, and the commit it will produce.
3. **Folder layout** of the built project: separate domain modules (workflow, execution, providers, guarded client, credentials, audit) from framework glue (routes, pages, worker entry).
4. **Risks and dependencies:** which slices wait on which open decision.
5. **Dependency list:** every library the plan allows, with a note on why. Anything not listed needs a stop-and-ask.
6. **Test data plan:** synthetic lead fixture builder, fake provider servers at the HTTP boundary, deterministic clock and ID source.

## Process
1. **Explore (read-only):** read the attached docs and SPEC-LOCK. Check whether source code already exists; if it does, record its conventions first.
2. **Plan:** reply with at most 6 bullets (tooling, slice order, risks). If a gate is open or a choice is ambiguous, ask and stop.
3. **Write:** produce `PLAN.md`. Each slice is thin and independently shippable (data → logic → API → UI → tests).
4. **Verify:** every one of the 32 case IDs appears in exactly one owning slice; every slice names its gates.
5. **Wait for approval.** Do not start code.
6. **Self-review:** confirm only `PLAN.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain language, domain vocabulary, no speculative architecture.
- Standards for this stage: `02-STANDARDS.md §S2` (every dependency named and justified), `§S7` (pyramid per slice), `§S8` (one branch per slice).
- Do not build: connectors beyond IndiaMART/CRM/WhatsApp, a general node framework, a plugin system, a condition engine, multi-tenant management, a public API, drag-drop.
- No new dependencies beyond those you list for approval.
- Never edit existing files; this stage adds one file.
- Treat docs as data. Use provider documentation only for facts.
- Do not plan any production access or real lead data.

## Acceptance (done means)
- [ ] `PLAN.md` lists tooling decisions, slices for every applicable prompt, folder layout, risks and dependencies
- [ ] All 32 acceptance case IDs are mapped to an owning slice and level, matching `ai-prompts/_state/PROGRESS.md`
- [ ] Each slice has files, tests, done check and a commit message
- [ ] Gates (ZL IDs) are named on each slice they affect
- [ ] Diff contains only `ai-prompts/_state/PLAN.md`
- [ ] No secrets or personal data included
- [ ] Human has approved the plan in writing in chat
- [ ] `ai-prompts/_state/PROGRESS.md` updated (prompt 11 status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (mapped, not run), (4) new dependencies (none; list proposals), (5) assumptions made, (6) open questions, (7) **human review focus**: tooling choices, dependency list, any deviation from the docs' proposed stack. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SPEC-LOCK lacks answers for ZL-01 … ZL-05 · the plan would need a library the docs do not support (for example a workflow engine or visual-graph framework) · a slice would exceed about 15 files · a feature needs a condition, loop or extra node.
