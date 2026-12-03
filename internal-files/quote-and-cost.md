# Cost — QueueLess

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹26,500
- Total in paise for payment APIs: 2650000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,300 | 530000 |
| Implement the approved pilot workflow | ₹14,575 | 1457500 |
| Acceptance tests and defect corrections | ₹3,975 | 397500 |
| Deployment instructions and handover | ₹2,650 | 265000 |
| **Total** | **₹26,500** | **2650000** |

## Payment schedule
- Advance, on accepted quote: ₹13,250 (1325000 paise)
- Final, on the agreed review gate: ₹13,250 (1325000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Government system integration, kiosks/hardware, guaranteed wait times, multiple sites. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| QL-01 token prefix/reset/sequence/duplicate/recall | Client center manager | Open — blocker | M1; blocks tokens |
| QL-02 SMS sender/template registration/provider/trigger/retry/webhook | Client center manager + provider | Open — blocker | M1; blocks SMS |
| QL-03 public display fields/reconnect/stale/branding | Client center manager | Open — blocker | M1; blocks display |
| QL-04 government/site authorization/visitor consent/retention | Client center manager | Open — blocker | M1; blocks token/SMS privacy |
| QL-05 counter permissions/concurrency/serving/skip/complete | Client center manager | Open — blocker | M1; blocks counters |
| QL-06 queue/contact fixtures, acceptance signatory and provider test mode | Client owner | Open — blocker | M2/M3; blocks acceptance |
| QL-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
