# PROGRESS — QueueLess

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED` for prompts; `NOT RUN`, `PASS`, `FAIL` for cases. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md` (once `55` creates it) or the command output of the stage that proved it.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | golden example |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-sms-provider | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 36-realtime-or-live-updates | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Skipped: 32-payments, 33-files-and-storage, 34-llm-features (see `00-PLAYBOOK.md` §8).

## Acceptance cases

| Case | Owning prompts | Level | Status |
|---|---|---|---|
| QL-F1-P | 20, 52 | unit + integration; e2e J1 | NOT RUN |
| QL-F1-F | 20, 53 | unit + integration | NOT RUN |
| QL-F2-P | 21, 52 | unit + integration; e2e J1 | NOT RUN |
| QL-F2-F | 21, 53, 54 | unit + integration | NOT RUN |
| QL-F3-P | 22, 36, 52 | integration; e2e J2 | NOT RUN |
| QL-F3-F | 22, 36, 53 | integration | NOT RUN |
| QL-F4-P | 23, 30, 35, 52 | unit + integration + contract; e2e J1 | NOT RUN |
| QL-F4-F | 23, 30, 35, 39, 53, 54 | unit + integration + contract; e2e J3 | NOT RUN |
| QL-X-STATE | 21, 50 | unit | NOT RUN |
| QL-X-RESET | 20, 54 | unit + integration | NOT RUN |
| QL-X-CONC | 21, 54 | integration | NOT RUN |
| QL-X-RECONNECT | 36, 52 | integration; e2e J2 | NOT RUN |
| QL-X-REPLAY | 20, 23, 30, 54 | integration + contract | NOT RUN |
| QL-X-PUBLIC | 22, 23, 53 | integration + unit | NOT RUN |
| QL-X-PERM | 15, 53 | integration | NOT RUN |
| QL-X-LOG | 16, 53 | unit + integration | NOT RUN |
| QL-X-PRIV | 39, 73 | integration + manual | NOT RUN |
| QL-X-OPS | 55, 70, 71 | manual evidence | NOT RUN |
| QL-S-A11Y | 38, 56 | axe + manual | NOT RUN |
| QL-S-PERF | 57 | measured | NOT RUN |
| QL-S-SUPPLY | 63 | audit | NOT RUN |

`QL-F*` IDs are from `docs/engineering/TESTING_STRATEGY.md`. `QL-X-*` are derived from its state/concurrency/provider and security/operational bullets. `QL-S-*` come from `ai-prompts/02-STANDARDS.md`.

## Open decisions

| ID | Status (OPEN / ASSUMED / CLOSED) | Where recorded |
|---|---|---|
| QL-01 … QL-07, GAP-01 … GAP-12 | OPEN | `_state/SPEC-LOCK.md` once `10` runs |

## Decisions and deviations

(empty — add one line per approved deviation or ADR: date, decision, approver, ADR path)
