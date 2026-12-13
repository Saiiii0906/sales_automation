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
| REQ-03 | Enforce two-step duplicate detection (`contact_email` first, then `contact_phone` separately; `dedupe_key` helper-only), requiring explicit country codes, flagging collisions/phone changes for human review, and enforcing pre-write Zapier validation | SPEC Goal 1, 4 | Phase 2 | Complete |
| REQ-04 | Provide safe manual capture workflow for the two WhatsApp numbers (`whatsapp_business_manual`, `whatsapp_personal_manual`) without connecting either WhatsApp account | SPEC Goal 2 | Phase 2 | Complete |
| REQ-05 | Verify Google account Meet transcript / Gemini notes capability; evaluate Google Calendar triggers for scheduling context only; document manual call-notes fallback and prepare disabled/draft workflow | SPEC Goal 3 | Phase 3 | Complete |
| REQ-06 | Verify Operaa forwarding/IMAP and website form notification email routes safely without reading private mail or changing settings; document admin questions and keep conditional flags disabled | SPEC Goal 2 | Phase 3 | Complete |
| REQ-07 | Verify Canva template integration capability; implement local Markdown proposal-content blueprint fallback (`docs/proposal-blueprint.md`) with 5-point human-review checklist, verified-only service catalog, and `[TBD — OWNER REVIEW]` commercial placeholders (keeping follow-up emails out of scope per `DEC-02`) | SPEC Goal 3 | Phase 4 | Complete |
| REQ-08 | Follow-up email draft generation (deferred pending owner decision `DEC-02` on draft destination) | SPEC Goal 3 | Phase 4 | Deferred |
| REQ-09 | Implement `Lost` reminder suppression + reopening workflow, `Nurture` scheduled reminder/draft workflow, and `Error_Queue` handling (staged as disabled Phase 5 Zapier draft) | SPEC Goal 4 | Phase 5 | Complete |
| REQ-10 | Validate end-to-end pipeline using synthetic data (`is_synthetic = TRUE`) and prepare manual `Won` → Operaa handoff checklist (`BLK-06` gated) | SPEC Goals 1–4 | Phase 5 | Complete |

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
| REQ-03 | Phase 2 | Synthetic 5-case regression suite (`email->phone`, `email+changed phone`, `phone-only->email`, `no match`, `shared collision`) | Complete |
| REQ-04 | Phase 2 | Manual WhatsApp capture SOP (`docs/manual-whatsapp-capture.md`) & synthetic rows | Complete |
| REQ-05 | Phase 3 | Drive `Meet Recordings` folder check, `docs/manual-call-notes.md`, disabled draft workflow `run_workflow_draft` synthetic tests | Complete |
| REQ-06 | Phase 3 | Read-only route checks + admin verification checklists in `docs/manual-call-notes.md` (`Config_Lookup` flags `FALSE`) | Complete |
| REQ-07 | Phase 4 | Canva API capability verification (`brand-templates` = `[]`), `docs/proposal-blueprint.md`, and 4 synthetic Phase 4 test cases | Complete |
| REQ-08 | Phase 4 | Deferred pending `DEC-02` (Gmail Drafts vs. another destination) | Deferred |
| REQ-09 | Phase 5 | Disabled Phase 5 draft `run_workflow_draft` tests (`mark_lost`, `suppressed`, `reopen_lost`, `run_nurture_reminder_check`, `validation_error`) | Complete |
| REQ-10 | Phase 5 | 7-part end-to-end synthetic dry run + `docs/won-handoff-checklist.md` | Complete |
