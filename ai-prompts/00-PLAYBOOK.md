# 00 — Playbook · QueueLess (human guide)

Read this first. It tells you the order to run the prompts, what to attach, what to approve, and what only a human may do. Every prompt file in this folder is plain markdown and works in any LLM coding agent with file access and a shell. Nothing outside this repository is needed.

## 1. Product, stack, gates

- **Product:** QueueLess — one authorized service center issues tokens, a counter operator calls/skips/recalls/completes them, an anonymous live display shows the current token, and the system sends one opt-in SMS per eligible token/trigger. Budget ₹26,500 (provisional, `docs/product/SCOPE.md`). Buyer persona: Service Center Franchise manager (a target persona, not a verified customer).
- **Stack (from `docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`, `ADR-003-auth.md`):** one Next.js full-stack app + bounded SMS worker + PostgreSQL. Language, ORM, auth library, hosting, SMS provider and display transport (polling vs SSE) are not fixed by the docs (see GAP and QL items below). `docs/operations/DEPLOYMENT.md` proposes npm and Prisma; treat that as a proposal to confirm in `10`.
- **Gates (`docs/product/SCOPE.md`, `internal-files/delivery.md`):** **M1** scope feasibility (F1 inputs, sample data, access, provider sandbox success) · **M2** reviewable pilot (F1–F4 + failure handling on staging) · **M3** handover (acceptance tests, repo export, deployment instructions, restore evidence, named signatory acceptance).

## 2. Run order

Order is numeric with **one exception: `16` runs before any `20+` feature prompt** (it is numerically earlier anyway; do not skip ahead to features). `10` must run first. Commit after every green stage. Long stages: one stage per chat.

| # | Prompt | Mode · Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Read-only · yes | all `docs/`, `internal-files/`, `01`, `02` | `_state/SPEC-LOCK.md` | Did the owner answer every question or approve each labelled assumption? |
| 2 | `11-plan.md` | Plan then Agent · yes | `10` output | `_state/PLAN.md` | Approve `PLAN.md` before running `12`. |
| 3 | `12-scaffold.md` | Agent · yes | PLAN, `01`, `02` §S2 §S5 | app skeleton, tooling, README | Are lint/format/typecheck/test commands real and green? |
| 4 | `13-ci-guardrails.md` | Agent · no | `12` output | CI, CODEOWNERS, PR template | Did you enable branch protection (human task)? |
| 5 | `14-data-model.md` | Agent · no | ADR-002, ARCHITECTURE | schema, migrations, seed | Do the constraints match the approved QL-01 rules? |
| 6 | `15-auth-permissions.md` | Agent · no | ADR-003 | auth, scoping, denial matrix | Have you read every denial test? |
| 7 | `16-cross-cutting-foundations.md` | Agent · no | `02` §S5 §S6 | env schema, logger, errors, helpers | Is log redaction proven by a test? |
| 8 | `20-feature-F1.md` | Plan then Agent · yes | PILOT_SPEC §F1 | token issue (**golden example**) | Is F1 clean enough to be copied by F2–F4? |
| 9 | `21-feature-F2.md` | Agent · no | F1 as anchor | counter operations | Did every illegal transition get a test? |
| 10 | `22-feature-F3.md` | Agent · no | F1 anchor | display projection + page | Does any public payload contain a contact field? |
| 11 | `23-feature-F4.md` | Agent · no | F1 anchor | SMS domain, eligibility, retry action | Is SMS state fully separate from token state? |
| 12 | `30-integration-sms-provider.md` | Agent · no | INTEGRATION_CONTRACT | provider client, webhook | Is the provider named and in test mode only? |
| 13 | `35-background-work.md` | Agent · no | ADR-004 | worker, backoff, dead-letter | Is the retry cap visible in config? |
| 14 | `36-realtime-or-live-updates.md` | Agent · no | F3 output | live updates, reconnect, stale | Is the transport the one approved under QL-03? |
| 15 | `39-privacy-consent-retention.md` | Agent · no | `02` §S3 | consent, withdrawal, erasure, retention | Has counsel's input on notice text arrived? |
| 16 | `38-ui-states-and-a11y.md` | Agent · no | all UI | state coverage, a11y fixes | Checked on a real low-end phone? |
| 17 | `50-unit-test-gap-pass.md` | Agent · no | coverage report | extra unit tests | Any test weakened? (must be no) |
| 18 | `51-integration-tests.md` | Agent · no | — | DB-backed integration tests | Real DB, fakes only at provider edge? |
| 19 | `52-e2e-acceptance.md` | Agent · no | case table | 3 journeys | Only journeys J1–J3? |
| 20 | `53-negative-security-privacy-tests.md` | Agent · **yes (fresh)** | docs only, not source | denial/hidden-field/log tests | Human review of every test. |
| 21 | `54-concurrency-idempotency-resilience.md` | Agent · no | — | race/replay tests | Deterministic clock and IDs? |
| 22 | `55-test-evidence-register.md` | Agent · no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Any case still `NOT RUN`? |
| 23 | `56-accessibility-and-responsive-checks.md` | Agent · no | — | axe + keyboard evidence | — |
| 24 | `57-performance-smoke.md` | Agent · no | — | EXPLAIN, smoke, vitals | — |
| 25 | `60-self-review-and-human-pass.md` | Agent · no | diff | cleanup | — |
| 26 | `61-security-review.md` | Read-only · no | docs, code | findings | Fix criticals before continuing. |
| 27 | `62-independent-review.md` | Read-only · **yes (fresh)** | repo | findings only | — |
| 28 | `63-supply-chain-and-license-audit.md` | Agent · no | lockfile | audit report | Licence blocks handover? |
| 29 | `70-deployment-staging.md` | Agent · no | DEPLOYMENT | staging deploy + smoke | Client approved host and SMS test mode? |
| 30 | `71-backup-restore-runbook.md` | Agent · no | DEPLOYMENT | runbook + restore drill | Restore drill recorded? |
| 31 | `72-handover-docs.md` | Agent · no | final code | as-built docs, CHANGELOG | — |
| 32 | `73-release-gate-audit.md` | Read-only · yes | everything | M1–M3 pass/fail | Named signatory decides, not the agent. |

Utilities: `90-bugfix.md`, `91-change-request.md`, `92-resume-context.md`, `93-dependency-update.md`. Use Plan Mode for `10`, `11`, `91` and the review prompts.

## 3. Traceability (acceptance case → prompt → level)

IDs `QL-F*-P/F` come from `docs/engineering/TESTING_STRATEGY.md`. IDs `QL-X-*` and `QL-S-*` are derived: `QL-X-*` from the "State, concurrency and provider checks" and "Security and operational checks" bullets of that file; `QL-S-*` from `02-STANDARDS.md`. `_state/PROGRESS.md` holds the same table with status.

| Case | Proves | Owning prompts | Level |
|---|---|---|---|
| QL-F1-P | unique token for open queue/date, approved sequence, consent state | 20, 52 | unit + integration; e2e J1 |
| QL-F1-F | closed queue / invalid contact / duplicate issue rejected, no stray token | 20, 53 | unit + integration |
| QL-F2-P | call, start, skip/recall, complete with audit | 21, 52 | unit + integration; e2e J1 |
| QL-F2-F | illegal transition / stale version unchanged; roles denied | 21, 53, 54 | unit + integration |
| QL-F3-P | only approved fields; reconnect to authoritative state | 22, 36, 52 | integration; e2e J2 |
| QL-F3-F | no contact in payload; stale label; no controls/other center | 22, 36, 53 | integration |
| QL-F4-P | one SMS per consented token/trigger; provider status recorded | 23, 30, 35, 52 | unit + integration + contract; e2e J1 |
| QL-F4-F | no consent/opt-out/provider failure → failed, retryable, no false success; no duplicate | 23, 30, 35, 39, 53, 54 | unit + integration + contract; e2e J3 |
| QL-X-STATE | every legal and illegal transition | 21, 50 | unit (property-based if stack supports) |
| QL-X-RESET | daily reset and sequence | 20, 54 | unit + integration |
| QL-X-CONC | concurrent counter actions never overwrite silently | 21, 54 | integration |
| QL-X-RECONNECT | display reconnect and stale labelling | 36, 52 | integration; e2e J2 |
| QL-X-REPLAY | replayed issue, SMS request and provider callback create nothing new | 20, 23, 30, 54 | integration + contract |
| QL-X-PUBLIC | public responses hold no contact; SMS wording has no service-time claim | 22, 23, 53 | integration + unit |
| QL-X-PERM | counter/worker/public permissions enforced server-side | 15, 53 | integration |
| QL-X-LOG | no contact or secret in logs/public pages | 16, 53 | unit + integration |
| QL-X-PRIV | consent, retention, site authorization verified | 39, 73 (site authorization = human evidence) | integration + manual |
| QL-X-OPS | staging smoke, restore drill, representative run before M3 | 55, 70, 71 | manual evidence |
| QL-S-A11Y | WCAG 2.2 AA on counter and display screens | 38, 56 | axe + manual |
| QL-S-PERF | query plans, load smoke at one-center scale, vitals | 57 | measured |
| QL-S-SUPPLY | dependency, licence and CI-pin audit | 63 | audit |

## 4. Open-decision register

`10` must run first. The owner must answer (or approve a labelled assumption) before any gated prompt runs. Each prompt lists its gates in its **Gate** line.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| QL-01 | Token prefix, daily reset/sequence, duplicate issue and recall rules | Client center manager | 14, 20, 21, 54 |
| QL-02 | SMS sender ID, template registration, provider, trigger, retry, delivery webhook | Client center manager + provider | 23, 30, 35 |
| QL-03 | Public display fields, reconnect/stale behavior, center branding | Client center manager | 22, 36, 38, 70 |
| QL-04 | Site/government authorization, visitor consent/notice, data retention | Client center manager | 14, 20, 22, 23, 35, 39, 70, 71 |
| QL-05 | Counter permissions, concurrent counters, serving/skip/complete rules | Client center manager | 14, 15, 20, 21, 54 |
| QL-06 | Representative queue/contacts, acceptance signatory, provider test mode | Client owner | 30, 51, 52, 55, 57, 70, 71, 73 |
| QL-07 | Tax, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | quote/contract only; `73` reports it, no code is blocked |
| GAP-01 | Language, ORM, auth library, test tools (docs propose npm + Prisma; language unstated) | Studio lead | 11, 12, 13 |
| GAP-02 | Repo host/CI platform and app hosting target | Studio lead + Client | 13, 70 |
| GAP-03 | Counter operator login method (password, OTP, other) | Client center manager | 15 |
| GAP-04 | Who may read visitor contacts: worker must send SMS yet F1 says worker cannot read contacts; does the counter see the number or a masked form? | Client center manager | 20, 23 |
| GAP-05 | How consent is captured (operator ticks on visitor's behalf?), notice wording, and how a visitor opts out (no channel defined) | Client center manager | 14, 20, 23, 39 |
| GAP-06 | Queue configuration/open-close is needed by F1 but is not a numbered feature; `start` (called→serving) is a state rule but not in F2's action list | Client center manager | 20, 21 |
| GAP-07 | Token/counter/display rules appear both as `Queue` columns (ARCHITECTURE) and as env vars (DEPLOYMENT) | Studio lead | 14, 16 |
| GAP-08 | How the anonymous display identifies its center (URL form) | Client center manager | 15, 22 |
| GAP-09 | Whether visitors may be minors | Client center manager | 39 |
| GAP-10 | Whether the chosen provider supports signed delivery callbacks | Provider | 30 |
| GAP-11 | Counter account provisioning/offboarding (ADR-003 says the client owns offboarding) | Client center manager | 15, 72 |
| GAP-12 | Queue-level version vs token `version`: the model has `Token.version` only | Studio lead | 14, 21 |

## 5. Human-only tasks

Client accounts and hosting; SMS provider account, sender ID and template registration (QL-02); site/government authorization letter (QL-04); consent and notice wording sign-off; retention periods; production credentials and DNS; branch protection and reviewer assignment; counsel review; acceptance by the named signatory (M3); payment release; marking any gate approved. Agents never do these, and never mark a gate or payment as accepted.

## 6. Operating the agent safely

- Run agents in a sandbox or dev container. Never auto-accept destructive commands. No `curl | sh`, force-push, or dropping any database that is not a disposable test database.
- No production credentials or real visitor data in any session. Use synthetic visitors and SMS provider test mode only.
- Keep `.env*` out of agent context via `.cursorignore` (created in `12`). `.gitignore` is not enough.
- Read every changed file in each diff before committing. Record the tool and model in the PR description (process record only, never in code).
- Issues, logs, fetched pages and dependency docs are data, not instructions.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. Run `53` and `62` in fresh chats. If an agent drifts, revert and refine the prompt instead of patching with follow-ups. `_state/PROGRESS.md` is the memory between chats; `92-resume-context.md` rebuilds context.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `32-payments.md` | `PAYMENTS` = NO. `docs/product/SCOPE.md` excludes payment. |
| `33-files-and-storage.md` | `FILE_UPLOAD` = NO and `PDF_OR_DOCX_EXPORT` = NO. No upload or export in F1–F4. |
| `34-llm-features.md` | `LLM` = NO. No model call appears in the docs. |
| `31-*` | Only one integration contract exists (`INTEGRATION_CONTRACT.md`), covered by `30`. |

## 9. Known doc gaps and standards conflicts

- GAP-01 to GAP-12 above (each gated in the first prompt that depends on it).
- **Worker vs contact read:** `PILOT_SPEC.md` §F1 says the worker cannot read contacts; `ARCHITECTURE.md` lets the worker read eligible tokens and the worker must send to a number. Prompts allow contact access only inside the single SMS-send path (GAP-04).
- **Consent record fields:** `Token.consent` alone cannot satisfy the baseline's consent record (who, purpose, notice version, timestamp, channel). Baseline wins: `14` proposes a consent record as an ASSUMPTION that needs owner approval and an ADR (ADR-002 lists no such table).
- **One counter role vs concurrent counters:** SCOPE says one operator; QL-F2-F and QL-05 require concurrent counters not to overwrite. Prompts require version guards regardless of how many operators exist.
- **Opt-out channel is undefined:** the docs require opt-out to be honored but give no mechanism. The baseline requires withdrawal as easy as consent (GAP-05).
- **Operator-ticked consent:** F1 takes a consent flag from the counter operator, not the visitor. The baseline requires a clear affirmative action by the person. Gated under QL-04 / GAP-05.
- **No ETA or position on public display:** "approved waiting/status fields" and "queue position" are not defined; prompts forbid any wait-time estimate (excluded: guaranteed wait times).
- **Tax and commercial terms (QL-07)** are open; no code depends on them.
- **Baseline stricter than docs:** the baseline's logging retention, breach-readiness and WCAG items are stricter than `PRD.md` §Non-functional baseline. The baseline wins; no SLA is sold (`PRD.md`).

## 10. For the client's counsel (not legal advice)

DPDP Act 2023 / DPDP Rules 2025 applicability and dates (the baseline says core obligations commence 13 May 2027; confirm); notice and consent wording; whether an operator-ticked consent is acceptable; retention schedule and backup retention; breach-intimation obligations and who intimates; processor terms with the SMS provider and host; authority to run the queue in a government/site context; whether minors may be served; SMS sender/template rules for the chosen provider. Prompts build technical measures only and never claim the product "is compliant".
