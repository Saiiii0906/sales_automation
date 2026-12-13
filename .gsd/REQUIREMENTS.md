---
milestone: v1.0
updated: 2026-12-13T14:37:16+05:30
---

# Requirements

## Overview
Requirements derived from [SPEC.md](./SPEC.md) for the VenturelyHub Sales Automation v1.0 baseline.

---

## Functional Requirements

| ID | Requirement | Source | Phase | Status |
|---|---|---|---|---|
| REQ-01 | Initialize GSD structure, locked specification, phased roadmap, and state tracking in `sales_automation` without application code | Setup & Design | Phase 1 | Complete |
| REQ-02 | Implement Google Sheets `Leads`, `Activity_Log`, `Error_Queue`, and `Config_Lookup` schema with exact 10-stage pipeline and data minimization | SPEC Goal 1 | Phase 2 | Complete |
| REQ-03 | Enforce deterministic duplicate detection by normalized `contact_email` then `contact_phone`, merging updates without duplicate rows | SPEC Goal 1, 4 | Phase 2 | Complete |
| REQ-04 | Provide safe manual capture workflow for the two WhatsApp numbers (`whatsapp_business_manual`, `whatsapp_personal_manual`) without connecting either WhatsApp account | SPEC Goal 2 | Phase 2 | Complete |
| REQ-05 | Verify Google account Meet transcript / Gemini notes capability; implement Google Calendar discovery sync and manual call-notes fallback (plus automated Drive/Docs transcript summarization only if supported) | SPEC Goal 3 | Phase 3 | Pending |
| REQ-06 | Verify Operaa forwarding/IMAP and website form notification email capabilities; wire conditional intake Zap only for verified paths (keeping unverified paths manual) | SPEC Goal 2 | Phase 3 | Pending |
| REQ-07 | Verify Canva template integration capability; implement draft-only proposal generation (Canva if supported, else Google Docs) leaving unapproved pricing, scope, and terms blank/marked | SPEC Goal 3 | Phase 4 | Pending |
| REQ-08 | Implement draft-only follow-up generation and human review gates across all external communications | SPEC Goal 3 | Phase 4 | Pending |
| REQ-09 | Implement `Lost` reminder suppression + reopening workflow, `Nurture` scheduled reminder/draft workflow, and `Error_Queue` handling | SPEC Goal 4 | Phase 5 | Pending |
| REQ-10 | Validate end-to-end pipeline using synthetic data (`is_synthetic = TRUE`) and prepare `Won` → Operaa handoff checklist (or API integration only if verified & approved) | SPEC Goals 1–4 | Phase 5 | Pending |

---

## Constraints

| ID | Constraint | Source | Impact |
|---|---|---|---|
| CON-01 | Google Sheets is the v1.0 system of record (no silent CRM replacement) | Confirmed Requirement | All Phase 2–5 data flows write to Google Sheets |
| CON-02 | Do not automate or connect regular WhatsApp Business app or personal WhatsApp | Confirmed Requirement | WhatsApp capture stays manual via intake form/sheet |
| CON-03 | Do not modify, bypass, or submit the live website contact form | Confirmed Requirement | Website intake depends on verified email notification or manual entry |
| CON-04 | Do not invent pricing, service scope, or terms | Confirmed Requirement | Proposal drafts use explicit blank/owner-review placeholders |
| CON-05 | Never auto-send proposals or follow-up messages | Confirmed Requirement | All outbound Zaps stop at Drafts or internal reminders |
| CON-06 | Do not assume Operaa is Gmail or has an API | Phase 0 + Confirmed Requirement | Operaa forwarding/handoff gated behind verification |
| CON-07 | Test exclusively with synthetic data (`is_synthetic = TRUE`) | Confirmed Requirement | Zero real prospect data accessed or contacted |

---

## Traceability Matrix

| Requirement | Phase | Verification Method | Status |
|---|---|---|---|
| REQ-01 | Phase 1 | GSD files present, `git status` clean of app code, consistency check | Complete |
| REQ-02 | Phase 2 | Schema & validation inspection on `VenturelyHub_Sales_Tracker_v1` | Complete |
| REQ-03 | Phase 2 | Synthetic duplicate email & phone lookup + merge (`Activity_Log` logged) | Complete |
| REQ-04 | Phase 2 | Manual WhatsApp capture SOP (`docs/manual-whatsapp-capture.md`) & synthetic rows | Complete |
| REQ-05 | Phase 3 | Capability check log + synthetic Calendar event & manual/Doc call summary test | Pending |
| REQ-06 | Phase 3 | Capability check log + synthetic forwarded email test (if unlocked) | Pending |
| REQ-07 | Phase 4 | Synthetic proposal draft generated with blank/marked pricing/scope/terms | Pending |
| REQ-08 | Phase 4 | Synthetic follow-up verified in Drafts only (0 sent emails) | Pending |
| REQ-09 | Phase 5 | Synthetic `Lost` suppression, `Lost` reopen, `Nurture` due-date draft, and `Error_Queue` test | Pending |
| REQ-10 | Phase 5 | Full synthetic pipeline UAT + `Won` handoff verification | Pending |
