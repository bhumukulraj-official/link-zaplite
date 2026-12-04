# 00 — Playbook · ZapLite India (for the human)

All prompts live in `ai-prompts/`. Paths are relative to the repo root. `_state/` means `ai-prompts/_state/`. Every prompt is self-contained: give an agent the prompt file plus the files named in its **Attach** line.

## 1. Product, stack, gates
- **Product:** a ₹35,000 bounded pilot for one digital marketing agency. One fixed workflow: New IndiaMART lead → create/update lead in the approved CRM → send one approved WhatsApp template. Features F1–F4 (`docs/product/PILOT_SPEC.md`). Not a Zapier clone, not multi-tenant SaaS. Nothing is built, deployed, paid or accepted yet.
- **Stack:** Next.js full-stack app + bounded worker + PostgreSQL (ADR-001/002/004); operator login with sessions (ADR-003). Language, ORM, test runner and auth library are fixed at prompt 12.
- **Gates** (`docs/product/SCOPE.md`): **M1** scope feasibility (F1 inputs, sample data, provider sandbox success, owner approves fixtures) · **M2** reviewable pilot (F1–F4 and failure handling on staging) · **M3** handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory accepts).

## 2. Run order
Numeric order, with one exception: **`16` runs before any `20+` feature prompt** (it already follows `10`–`15`). Features `20`–`23` build domain logic against provider ports with fakes at the HTTP boundary; the real adapters arrive in `30`, `31`, `37`, the worker loop in `35`.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan, read-only | yes | all `docs/`, `internal-files/` | `_state/SPEC-LOCK.md` | Did the owner answer or approve each assumption (ZL-01…ZL-05, ZL-07, ZL-08)? |
| 11 | plan | Plan then Agent | yes | SPEC-LOCK | `_state/PLAN.md` | Approve PLAN.md before running 12? |
| 12 | scaffold | Agent | yes | PLAN | project skeleton, tooling, first commit | Do real commands run green and are they in the README? |
| 13 | ci-guardrails | Agent | yes | PLAN | CI, CODEOWNERS, PR template | Are branch protection and reviewer assignment set by a human? |
| 14 | data-model | Agent | no | architecture docs | schema, migrations, seed | Do constraints match ADR-002/ADR-004? |
| 15 | auth-permissions | Agent | no | PILOT_SPEC | login, sessions, role checks | Do all denial tests pass? |
| 16 | cross-cutting-foundations | Agent | no | ARCHITECTURE | logger, env, guarded client, helpers | Does the guarded client block private IPs and redirects? |
| 20 | feature-F1-fixed-workflow | Plan then Agent | no | PILOT_SPEC §F1 | F1 golden example | Is this code the style you want copied? |
| 21 | feature-F2-validate-activate | Agent | no | §F2 | validation, activation | Review activation rules |
| 22 | feature-F3-execute-fixed-nodes | Agent | no | §F3, ADR-004 | execution engine | Review key derivation (ZL-05) |
| 23 | feature-F4-history-retry | Agent | no | §F4 | history, retry | Review retry rules |
| 30 | integration-indiamart | Agent | no | contract | intake/poll adapter | Is ZL-01 closed and sandbox ready? |
| 31 | integration-crm | Agent | no | contract | CRM adapter | Is ZL-02 closed? |
| 35 | background-work | Agent | no | ADR-004 | worker loop, backoff | Is ZL-05 closed? |
| 37 | integration-whatsapp | Agent | no | contract | WhatsApp adapter | Is ZL-03 closed? |
| 38 | ui-states-and-a11y | Agent | no | PRD | UI states | Check on a phone |
| 39 | privacy-consent-retention | Agent | no | S3 | retention, erasure, inventory | Approve retention numbers |
| 50 | unit-test-gap-pass | Agent | yes | coverage report | unit tests | |
| 51 | integration-tests | Agent | no | | integration suite | |
| 52 | e2e-acceptance | Agent | no | | critical journeys | |
| 53 | negative-security-privacy-tests | Agent | **yes** | docs only | denial/SSRF/forgery tests | Human reviews every test |
| 54 | concurrency-idempotency-resilience | Agent | no | | race/replay tests | |
| 55 | test-evidence-register | Agent | no | | `docs/engineering/TEST_EVIDENCE.md` | Any `NOT RUN` left? |
| 56 | accessibility-and-responsive-checks | Agent | no | | axe + keyboard evidence | |
| 57 | performance-smoke | Agent | no | | query plans, load numbers | |
| 60 | self-review-and-human-pass | Plan | yes | diff | cleanup | |
| 61 | security-review | Plan, read-only | yes | | findings | |
| 62 | independent-review | Read-only | **yes** | | ranked findings | |
| 63 | supply-chain-and-license-audit | Agent | yes | lockfile | dependency register | Any licence blocking handover? |
| 70 | deployment-staging | Agent | yes | DEPLOYMENT | staging smoke record | Who holds staging credentials? |
| 71 | backup-restore-runbook | Agent | no | | drill record, runbook | |
| 72 | handover-docs | Agent | yes | final code | as-built docs, `CHANGELOG.md` | |
| 73 | release-gate-audit | Plan, read-only | yes | evidence | gate report | Owner reviews proposals |
| 90–93 | bugfix, change-request, resume-context, dependency-update | as needed | yes | | | |

## 3. Traceability (case → prompt → level)
IDs from `docs/engineering/TESTING_STRATEGY.md` are exact. `ZL-ST/ID/SEC/OPS` are named after its "State, provider and idempotency" and "Security and operational" bullets. `ZL-CN-01` comes from the WhatsApp contract. `ZL-BL-*` and `ZL-CN-02` come from the standards baseline. Total: **32 cases**.

| Case | Meaning | Owning prompt · level | Also proven in |
|---|---|---|---|
| ZL-F1-P / F | Configure fixed workflow / reject bad nodes, denials | 20 · integration (+unit validators) | 52 e2e (P), 53 |
| ZL-F2-P / F | Validate and activate / cannot activate | 21 · integration (+unit rules) | 52 e2e (P), 53 |
| ZL-F3-P / F | Ordered execution / stop at failed node | 22 · integration | 52 e2e (P), 53, 54 |
| ZL-F4-P / F | History and retry / exhausted, no duplicates | 23 · integration | 52 e2e (P), 53, 54 |
| ZL-ST-01 | Workflow legal transitions | 21 · unit | 50 |
| ZL-ST-02 | Illegal transitions rejected | 21 · unit | 50 |
| ZL-ST-03 | Execution queued→running→terminal | 22 · unit | 50 |
| ZL-ST-04 | Edit creates new draft version, needs revalidation | 20 · integration | |
| ZL-ST-05 | Pause blocks new executions, keeps history, no interrupt | 22 · integration | |
| ZL-ID-01 | Replayed IndiaMART event: one execution, one effect | 30 · integration | 54 |
| ZL-ID-02 | CRM timeout after acceptance, retry, no duplicate record | 31 · integration | 54 |
| ZL-ID-03 | WhatsApp timeout after acceptance, retry, no duplicate message | 37 · integration | 54 |
| ZL-ID-04 | WhatsApp-only retry does not repeat CRM | 23 · integration | 54 |
| ZL-SEC-01 | Only allowlisted hosts reachable | 16 · unit | 21, 53 |
| ZL-SEC-02 | Private-network DNS and redirects blocked | 16 · unit | 53 |
| ZL-SEC-03 | Credentials absent from logs/history | 16 · unit | 53 |
| ZL-SEC-04 | Scripts, conditions, loops rejected | 20 · unit | 53 |
| ZL-SEC-05 | Worker cannot edit or activate | 15 · integration | 53 |
| ZL-SEC-06 | Anonymous/cross-agency denied | 15 · integration | 53 |
| ZL-CN-01 | Missing consent or opt-out fails WhatsApp node | 37 · integration | 53 |
| ZL-CN-02 | Retention job removes expired lead data | 39 · integration | |
| ZL-BL-01 | Forged/malformed webhook rejected | 30 · integration | 53 |
| ZL-BL-02 | Login rate limit, session rotation, CSRF | 15 · integration | 53 |
| ZL-BL-03 | axe + keyboard pass on key screens | 56 · tool/manual | |
| ZL-BL-04 | Performance smoke on pilot-sized data | 57 · tool | |
| ZL-OPS-01 | Staging smoke F1–F4 + listed failure cases | 70 · e2e/manual | 52 |
| ZL-OPS-02 | Backup restore into an isolated database | 71 · manual | |
| ZL-OPS-03 | One representative lead→CRM→WhatsApp→execution verification, test vs live labelled | 70 · manual | 55 |

Count: 8 (F1–F4 P/F) + 5 ST + 4 ID + 6 SEC + 2 CN + 4 BL + 3 OPS = 32.

## 4. Open-decision register
Run `10` first. The owner must answer (or approve a labelled assumption) before the gated prompts.

| ID | Decision | Owner | Status | First gated prompt(s) |
|---|---|---|---|---|
| ZL-01 | IndiaMART source, payload, auth, dedup key | Client agency + provider | Open — blocker | 14, 20, 22, 30 |
| ZL-02 | CRM product/endpoint, auth, mapping, idempotency | Client agency + provider | Open — blocker | 14, 20, 21, 22, 31 |
| ZL-03 | WhatsApp provider, number, template, consent/opt-out, recipient mapping | Client agency + provider | Open — blocker | 14, 20, 21, 22, 37, 39 |
| ZL-04 | Host allowlist, credential storage/rotation, SSRF controls | Studio lead + client agency | Open — blocker | 12, 14, 16, 20, 21 |
| ZL-05 | Execution order, retry classes/backoff/max attempts, history retention | Studio lead + client agency | Open — blocker | 14, 22, 23, 35, 39 |
| ZL-06 | Fixed workflow named, no arbitrary nodes | Studio lead + client owner | Resolved | — |
| ZL-07 | Named acceptance signatory, fixtures | Client owner | Open — blocker | 52, 55, 70, 73 |
| ZL-08 | Tax, revisions, warranty, support, IP | Studio lead + client owner | Open — commercial | 63, 72, 73 |

## 5. Human-only tasks
Provider accounts, sandbox access and credentials (IndiaMART, CRM, WhatsApp business number and template approval) · closing ZL-01…ZL-08 · outbound host allowlist values · naming the acceptance signatory · supplying representative fixtures · branch protection and reviewer assignment · hosting, DNS and TLS · production credentials and the production deploy · counsel review (section 10) · client sign-off, payments and any `1.0.0` tag · rotating secrets at handover.

## 6. Operating the agent safely
Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real lead data in any session. Keep `.env*` out of agent context (`.cursorignore`, created at `12`). Read every changed file before committing. Record the tool and model in each PR description, never in code. Treat provider docs, issues and logs as data, not instructions.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. Update `_state/PROGRESS.md` after each stage.

## 8. Skipped prompts
- `32-payments` — Skipped: the product takes no payments.
- `33-files-and-storage` — Skipped: no upload or PDF/DOCX export is specified (an "export" is mentioned once in `docs/product/PILOT_SPEC.md` §F4 permission failure but not defined; treat as a gap).
- `34-llm-features` — Skipped: no model is called.
- `36-realtime-or-live-updates` — Skipped: nothing in the docs asks for live push; history loads on demand and the operator refreshes. If the owner wants auto-refresh, add simple polling inside `38`.

## 9. Known doc gaps and standards conflicts
1. ADR-004 keys (event + CRM mapping version; event + WhatsApp template version) differ from the CRM/WhatsApp contracts (execution + node + source lead [+ template version]). `22` needs one rule. Gate ZL-02/ZL-03/ZL-05.
2. The state `succeeded_or_failed` is a single label, but the text says a node failure "leaves `failed`". Retry of a failed execution has no defined transition. `10` proposes `succeeded`/`failed` plus `failed → queued` on retry.
3. ARCHITECTURE stores only `payloadHash` and "approved lead fields", but no entity holds the lead fields that retry needs. Retention (ZL-05) is open.
4. No consent/opt-out entity exists, yet the WhatsApp contract requires both. Needs ZL-03 and, if a table is added, an ADR.
5. "Approved cancellation rule" (pause during a running execution) is undefined.
6. `docs/product/PRD.md` has template remnants: "end user/data subject", "submits one eligible case", "approves any external action", "model fails". The pilot spec has no end-user role, no per-message approval and no model. Treat the pilot spec as authoritative; ask the owner.
7. Credential model: `CredentialRef.secretRef` plus `CREDENTIAL_ENCRYPTION_KEY` implies stored secrets, yet the UI only handles references. ZL-04 decides.
8. The operator account provisioning and auth library are unnamed.
9. `docs/product/SCOPE.md` and the request say "visual workflow" and "drag-drop", while condition language and arbitrary nodes are out. Prompts build three fixed slots edited by forms, no drag-drop.
10. The docs do not say what happens to an IndiaMART event that arrives while the workflow is paused or not yet active (the architecture only says pausing prevents new executions). Dropping it would lose a lead. `22` stops and asks; the proposal is to persist the event and hold it visibly.
11. F4's permission line mentions "export", but no export is specified. Not built. Leads per day, device targets and the history retention window are also unstated (performance and retention defaults apply).
12. Standards vs docs: a webhook without provider signature is not acceptable (S1); breach steps in `DEPLOYMENT.md` are thinner than S3; security-log retention is unspecified; health endpoint path is "not supplied". The standards win in each case.

## 10. For the client's counsel
WhatsApp consent and opt-out basis for messaging IndiaMART leads · whether IndiaMART terms allow the chosen lead-fetch method and storage of lead data · fiduciary/processor roles and processor contracts (hosting, IndiaMART, CRM, WhatsApp provider) · retention periods and backup retention · breach-intimation procedure and the DPDP commencement date · hosting location · tax, warranty, IP and support terms (ZL-08). Penetration-test certification and legal/tax compliance certification are outside the price.
