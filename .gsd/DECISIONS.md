# DECISIONS.md — Architecture Decision Records

> **Purpose**: Log significant technical decisions and their rationale.

---

## Decisions

## [DECISION-001] Google Sheets as v1.0 System of Record
**Date**: 2026-12-13
**Status**: Accepted

### Context
VenturelyHub does not yet have a verified CRM API on `teams.venturelyhub.com` / `operaa.venturelyhub.com` and needs a low-friction, auditable pipeline tracker for two handlers and the owner.

### Decision
Use a structured Google Sheets workbook (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`) as the v1.0 system of record.

### Rationale
Confirmed by the owner, natively supported by Zapier, transparent for manual WhatsApp entry and human review, and avoids premature CRM lock-in.

### Consequences
Requires disciplined normalization (`dedupe_key`) and Zapier upsert logic to prevent duplicate rows.

### Alternatives Considered
- Adopting HubSpot/Pipedrive immediately (rejected: owner selected Google Sheets for v1.0).
- Writing directly to `teams.venturelyhub.com` (blocked: HTTP 401 Basic Auth / no verified API).

---

## [DECISION-002] Manual WhatsApp Capture in v1.0
**Date**: 2026-12-13
**Status**: Accepted

### Context
Enquiries arrive on two separate numbers: one regular WhatsApp Business app and one personal WhatsApp account. Neither uses WhatsApp Business Platform (Cloud API).

### Decision
Keep both numbers manual in v1.0 and capture enquiries into Google Sheets via a lightweight manual intake form/staging tab.

### Rationale
Personal WhatsApp has no supported API/Zapier connector, and automating consumer WhatsApp interfaces violates platform/project safety constraints.

### Consequences
Handlers spend ~60 seconds logging each new WhatsApp enquiry manually; zero risk of account ban or brittle scraping.

---

## [DECISION-003] Draft-Only Outbound & Blank Commercial Placeholders
**Date**: 2026-12-13
**Status**: Accepted

### Context
Approved pricing, service scope, and legal terms do not yet exist, and external client communications require founder/handler oversight.

### Decision
All proposal and follow-up automations must stop at Draft state (`Gmail` Draft, `Google Docs` Draft, or conditional `Canva` design) with explicit `[TBD — OWNER REVIEW]` placeholders for pricing, scope, and terms.

### Rationale
Prevents hallucinated pricing/terms and eliminates accidental unreviewed external emails.

---

## [DECISION-004] Gate Conditional Integrations Behind Explicit Verification
**Date**: 2026-12-13
**Status**: Accepted

### Context
Website admin email notifications, Operaa forwarding/IMAP, Google Meet transcripts, Canva template autofill, and Operaa `Won` project handoff are currently unverified or blocked.

### Decision
Model each conditional integration with explicit `Config_Lookup` feature flags (`FALSE` by default) and mandatory manual fallbacks until verified and approved in Phases 3–5.

### Rationale
Keeps Phase 2 deliverable independently valuable without stalling on external blockers.

---

*Last updated: 2026-12-13*
