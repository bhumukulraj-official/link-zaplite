# PROGRESS — ZapLite India

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run.

## Prompts

| Prompt | Stage | Status | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | |
| 11-plan | Start | NOT STARTED | |
| 12-scaffold | Start | NOT STARTED | |
| 13-ci-guardrails | Start | NOT STARTED | |
| 14-data-model | Start | NOT STARTED | |
| 15-auth-permissions | Start | NOT STARTED | |
| 16-cross-cutting-foundations | Start | NOT STARTED | |
| 20-feature-F1-fixed-workflow | Build | NOT STARTED | |
| 21-feature-F2-validate-activate | Build | NOT STARTED | |
| 22-feature-F3-execute-fixed-nodes | Build | NOT STARTED | |
| 23-feature-F4-history-retry | Build | NOT STARTED | |
| 30-integration-indiamart | Build | NOT STARTED | |
| 31-integration-crm | Build | NOT STARTED | |
| 35-background-work | Build | NOT STARTED | |
| 37-integration-whatsapp | Build | NOT STARTED | |
| 38-ui-states-and-a11y | Build | NOT STARTED | |
| 39-privacy-consent-retention | Build | NOT STARTED | |
| 50-unit-test-gap-pass | Test | NOT STARTED | |
| 51-integration-tests | Test | NOT STARTED | |
| 52-e2e-acceptance | Test | NOT STARTED | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | |
| 55-test-evidence-register | Test | NOT STARTED | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | |
| 57-performance-smoke | Test | NOT STARTED | |
| 60-self-review-and-human-pass | Review | NOT STARTED | |
| 61-security-review | Review | NOT STARTED | |
| 62-independent-review | Review | NOT STARTED | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | |
| 70-deployment-staging | Ship | NOT STARTED | |
| 71-backup-restore-runbook | Ship | NOT STARTED | |
| 72-handover-docs | Ship | NOT STARTED | |
| 73-release-gate-audit | Ship | NOT STARTED | |

Skipped: 32-payments, 33-files-and-storage, 34-llm-features, 36-realtime-or-live-updates (reasons in `00-PLAYBOOK.md` §8). Utilities 90–93 are run on demand and not tracked here.

## Acceptance cases

| Case | Owning prompt | Level | Also proven in | Status |
|---|---|---|---|---|
| ZL-F1-P | 20 | integration | 52 e2e | NOT RUN |
| ZL-F1-F | 20 | unit + integration | 53 | NOT RUN |
| ZL-F2-P | 21 | integration | 52 e2e | NOT RUN |
| ZL-F2-F | 21 | unit + integration | 53 | NOT RUN |
| ZL-F3-P | 22 | integration | 52 e2e | NOT RUN |
| ZL-F3-F | 22 | integration | 53, 54 | NOT RUN |
| ZL-F4-P | 23 | integration | 52 e2e | NOT RUN |
| ZL-F4-F | 23 | integration | 53, 54 | NOT RUN |
| ZL-ST-01 | 21 | unit | 50 | NOT RUN |
| ZL-ST-02 | 21 | unit | 50 | NOT RUN |
| ZL-ST-03 | 22 | unit | 50 | NOT RUN |
| ZL-ST-04 | 20 | integration | | NOT RUN |
| ZL-ST-05 | 22 | integration | | NOT RUN |
| ZL-ID-01 | 30 | integration | 54 | NOT RUN |
| ZL-ID-02 | 31 | integration | 54 | NOT RUN |
| ZL-ID-03 | 37 | integration | 54 | NOT RUN |
| ZL-ID-04 | 23 | integration | 54 | NOT RUN |
| ZL-SEC-01 | 16 | unit | 21, 53 | NOT RUN |
| ZL-SEC-02 | 16 | unit | 53 | NOT RUN |
| ZL-SEC-03 | 16 | unit | 53 | NOT RUN |
| ZL-SEC-04 | 20 | unit | 53 | NOT RUN |
| ZL-SEC-05 | 15 | integration | 53 | NOT RUN |
| ZL-SEC-06 | 15 | integration | 53 | NOT RUN |
| ZL-CN-01 | 37 | integration | 53 | NOT RUN |
| ZL-CN-02 | 39 | integration | | NOT RUN |
| ZL-BL-01 | 30 | integration | 53 | NOT RUN |
| ZL-BL-02 | 15 | integration | 53 | NOT RUN |
| ZL-BL-03 | 56 | tool + manual | | NOT RUN |
| ZL-BL-04 | 57 | tool | | NOT RUN |
| ZL-OPS-01 | 70 | e2e / manual | 52 | NOT RUN |
| ZL-OPS-02 | 71 | manual | | NOT RUN |
| ZL-OPS-03 | 70 | manual | 55 | NOT RUN |

Case definitions: `ZL-F*` in `docs/engineering/TESTING_STRATEGY.md` (feature table); `ZL-ST`, `ZL-ID`, `ZL-SEC`, `ZL-OPS` are its "State, provider and idempotency checks" and "Security and operational checks" bullets, numbered in the order listed in `ai-prompts/00-PLAYBOOK.md` §3; `ZL-CN-01` is the WhatsApp contract consent rule; `ZL-BL-*` and `ZL-CN-02` come from `ai-prompts/02-STANDARDS.md`.

## Decisions and deviations

- (none yet)
