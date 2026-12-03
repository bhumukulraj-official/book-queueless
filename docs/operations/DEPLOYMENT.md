# Deployment, integrations and operations — QueueLess

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, SMS provider, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded SMS worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and support for the approved live-display update mechanism, one PostgreSQL database and one counter device plus one public display device/browser.
- One approved SMS provider/sender ID with registered template, trigger, retry and delivery webhook (QL-02). Client center manager supplies token prefix/reset/sequence/duplicate/recall rules (QL-01), public display fields/reconnect/stale/branding (QL-03), government/site authorization/visitor consent/notice/retention (QL-04), counter permissions/concurrent counters/serving/skip/complete rules (QL-05), representative queue/contacts and acceptance signatory.
- The client pays SMS, hosting and message fees directly. No government/site integration, payment or appointment account is required.

## Provider-specific readiness

Close QL-01 to QL-05 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` in provider test mode: sender/template registration, one opt-in SMS, delivery webhook and failure retry. Test the anonymous display and counter devices, and confirm no visitor identity is public. An SMS failure must remain visible and must not change token state or fabricate delivery.

## Environment separation

Use separate synthetic development, staging and production centers, databases, SMS senders and display URLs. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and counter sessions.
- `TOKEN_PREFIX`, `TOKEN_DAILY_RESET`, `TOKEN_DUPLICATE_RULE`, `TOKEN_RECALL_RULE` — approved token behavior.
- `COUNTER_PERMISSIONS`, `COUNTER_CONCURRENCY_RULE`, `SERVING_SKIP_COMPLETE_RULE` — counter operations.
- `PUBLIC_DISPLAY_FIELDS`, `DISPLAY_STALE_AFTER_SECONDS`, `CENTER_BRANDING` — anonymous display and reconnect.
- `SMS_PROVIDER`, `SMS_API_BASE_URL`, `SMS_API_KEY`, `SMS_SENDER_ID`, `SMS_TEMPLATE_ID`, `SMS_WEBHOOK_SECRET`, `SMS_TRIGGER_RULE`, `SMS_MAX_ATTEMPTS` — approved SMS path.
- `VISITOR_CONSENT_TEXT`, `VISITOR_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — consent/retention and sanitized logging.

Never commit visitor contacts, queue payloads, SMS keys, credentials or session secrets. Use synthetic visitors until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed SMS worker with `npm run worker`. Configure the SMS test webhook with signature verification where supported. Run F1–F4 smoke and failure cases: duplicate token/recall, concurrent counter conflict, display disconnect, missing consent and failed SMS.
4. Verify token sequence/reset, counter serving/skip/complete, anonymous display/reconnect/stale label and one opt-in SMS with provider status. Replay token/SMS requests and confirm no duplicate token/message; confirm public fields contain no visitor identity.
5. Deploy production only after client approval. Record version, migration, token/SMS/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client center manager/technical contact owns database backups, SMS account recovery and visitor/contact retention. Proposed baseline until QL-04/QL-06 close: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Token/visitor/consent/SMS retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe token/counter errors, display disconnects/stale projections, SMS failures/old jobs, provider errors, database health and backup age. Alert through one client-approved channel without visitor identity/contact payloads or secrets. Track SMS/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **SMS outage/expired credential:** pause sends, preserve queued messages, rotate/re-authorize and replay idempotently; verify no duplicate SMS and no token-state change.
- **Incorrect token/counter state:** pause counter mutations, preserve audit evidence, correct the rule and reconcile affected tokens with the center manager.
- **Visitor/data exposure:** revoke affected sessions/display access/provider keys, stop public sharing, preserve sanitized evidence and notify the center manager under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
