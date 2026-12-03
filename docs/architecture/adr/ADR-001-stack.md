# ADR-001 — Next.js full-stack application with SMS worker

- **Status:** Accepted
- **Context:** QueueLess needs a counter UI, anonymous live display and one SMS trigger for one authorized center.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded SMS worker. Use the simplest maintained polling/SSE mechanism approved for the display; no government/site integration or separate realtime platform by default.
- **Consequences:** One deployment fits ₹26,500. The client must approve hosting, display refresh and SMS provider. Government integration or multi-center realtime requires a new ADR and scope/price review.
