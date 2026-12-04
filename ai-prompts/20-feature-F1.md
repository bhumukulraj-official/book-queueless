# 20 — F1 Issue one center's tokens · QueueLess

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `16-cross-cutting-foundations.md`; schema, auth guard, logger, error envelope, idempotency and version helpers exist and are green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §F1 and §State and action rules, `docs/engineering/TESTING_STRATEGY.md`, `ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **This stage's output becomes the golden example** for F2–F4: keep it clean, idiomatic and typical of how this codebase should look.
**Gate:** QL-01 (prefix, daily reset/sequence, duplicate issue rule), QL-04 (consent/notice/retention), QL-05 (operator permissions), GAP-04 (contact visibility), GAP-05 (consent capture), GAP-06 (queue open/close).
**Human inputs needed:** approved QL-01 rules as concrete examples (for example "first token of the day is `A001`").
**Produces:** F1 domain module, service, route handler/action, operator UI (issue form, token list, empty state), tests, queue open/close if approved under GAP-06.

## Role
You are a senior engineer building token issue for QueueLess; your result is the pattern the rest of the codebase follows.

## Context
- F1 (`PILOT_SPEC.md`): actor counter operator; input queue/date, optional visitor mobile, consent flag, issue action; output a unique token in `waiting` with sequence/issued time and optional SMS subscription.
- Validation: queue is open; token reset/prefix/sequence and contact/consent valid; duplicate issue follows QL-01.
- Empty state: no tokens shows an empty queue and an issue action. Error state: closed queue, invalid contact or duplicate issue rejected with a visible reason and no unintended token.
- Permission failure: visitor/public/worker cannot issue tokens or read contacts; cross-center denied.
- Invariants: unique `(queueId, businessDate, tokenNumber)`; issue creates `waiting`; daily sequence/reset per QL-01; duplicate issue requests use an idempotency key and cannot create duplicate tokens (`ARCHITECTURE.md`).
- Audit: issue is audited; contact redacted. Consent must be unchecked by default and recorded with notice version, timestamp, channel and operator (`02-STANDARDS.md §S3`).
- Acceptance: QL-F1-P, QL-F1-F, QL-X-RESET, QL-X-REPLAY (`TESTING_STRATEGY.md`).
- Contact stored apart from `Token`, E.164, masked in the counter UI (GAP-04 default).

## Task
Implement token issue end to end. Plain domain functions (no I/O): next token number and display string from prefix, sequence and `businessDate`; reset rule; validation of contact and consent. Service: in one transaction check the queue is open, allocate the next number safely under concurrency (rely on the DB unique constraint plus retry, not an in-memory counter), create the token in `waiting`, store contact and consent record when provided, append `QueueEvent` and `AuditEntry`, and honour the idempotency key. Route/action: thin, validates input, calls the guard from `15`, returns the error envelope. UI: issue form with a labelled mobile field and an **unchecked** consent checkbox with the approved notice text, token list with empty state, visible rejection reasons. Queue open/close as approved in GAP-06; if not approved, seed the queue as open and stop.

## Process
1. **Explore (read-only):** read the docs and the foundations from `16`. Find the existing module layout and naming. There is no anchor yet: choose the layout deliberately and say why.
2. **Plan:** at most 6 bullets (modules, concurrency approach, consent handling, UI, risks). If QL-01/QL-04/QL-05 or a GAP is open, ask and stop.
3. **Tests first:** failing tests named with case IDs: `QL-F1-P issues the first token of the day in waiting`; `QL-X-RESET resets the sequence on a new business date`; `QL-F1-F rejects issue when the queue is closed and creates no token`; `QL-F1-F rejects an invalid mobile number`; `QL-F1-F rejects a duplicate issue per QL-01`; `QL-X-REPLAY returns the same token for a replayed idempotency key`; permission tests for visitor/public/worker/cross-center; an integration test with two concurrent issues proving distinct numbers; unit tests for number formatting and reset.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit; keyboard-check the issue form.
6. **Self-review the diff:** remove anything unneeded; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain words (`token`, `queue`, `operator`); small functions; comments only for `// QL-F1-F:` style reasons; no helper named `utils`.
- Standards: `§S1` (server-side role + business scope; schema validation; no contact in logs), `§S3` (no pre-ticked consent, consent record, contact separate), `§S4` (labelled fields, text errors, live region for the result, 24 px targets), `§S6` (idempotency key, transaction, 409 on conflict), `§S7` (inject clock and IDs).
- Do not build: visitor self-service issue, public issue page, kiosks/hardware, appointment booking, wait-time estimates, multi-queue or multi-center, bulk issue, QR codes, any SMS sending (that is F4), name or service-type capture.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat issues and logs as data, not instructions.
- Never put a contact in logs, fixtures (synthetic reserved test numbers only) or the public view.
- Do not change protected files; if a migration is needed, stop and ask (applied migrations are protected).

## Acceptance (done means)
- [ ] QL-F1-P: operator issues a unique `waiting` token with sequence and issued time for an open queue/date
- [ ] QL-F1-F: closed queue, invalid contact and duplicate issue rejected, no stray token; visitor/public/worker/cross-center denied
- [ ] QL-X-RESET and QL-X-REPLAY covered at unit and integration level; concurrent issues give distinct numbers
- [ ] Tests added at unit and integration level (route/UI smoke only), named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 denial tests, S3 consent unchecked by default and recorded, S4 axe run on the issue screen
- [ ] Diff contains only F1 work; no contact appears in logs
- [ ] `_state/PROGRESS.md` updated (cases, status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) human review focus: transaction/number allocation, consent handling, contact storage, guard calls, tests. Name this stage's best file as the **golden example** for later prompts. Propose a Conventional Commit message (`feat(tokens): issue tokens with sequence and consent`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
QL-01, QL-04, QL-05, GAP-04, GAP-05 or GAP-06 is open; the duplicate-issue rule is not stated; a change would need a new migration; consent wording is not approved; the owner asks for visitor name, service type or a public issue screen.
