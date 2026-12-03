# ADR-004 — One consented, idempotent SMS trigger

- **Status:** Accepted
- **Context:** SMS sender/template registration and consent are required, and provider sends/callbacks can repeat or time out after acceptance.
- **Decision:** Use the approved SMS provider, sender ID and template with server-side credentials. Persist an SMS record and idempotency key before sending, verify delivery callbacks where available and store provider reference/status/sanitized error. Send only to consented eligible tokens, honor opt-out and enforce one SMS per token/trigger under QL-02. No service-time guarantee is included.
- **Consequences:** Provider failure leaves visible retryable state and no false success. The client must close sender/template/consent decisions. Additional SMS triggers or channels require new scope and review.
