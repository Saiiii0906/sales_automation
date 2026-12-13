---
milestone: v1.0 — VenturelyHub Sales Automation
version: 1.0.0
updated: 2026-12-13T14:37:16+05:30
---

# Roadmap

> **Current Phase:** 2 - System of Record & Manual WhatsApp Capture
> **Status:** paused (awaiting Google Sheets OAuth authorization)

## Must-Haves (from SPEC)

- [x] GSD initialized and `SPEC.md` / `ROADMAP.md` / `STATE.md` aligned with confirmed constraints
- [ ] Google Sheets `Leads`, `Activity_Log`, `Error_Queue`, and `Config_Lookup` system of record with deduplication
- [ ] Safe manual capture SOP/form for both WhatsApp numbers (no WhatsApp account automation)
- [ ] Calendar discovery tracking + Meet transcript capability check & manual call-notes fallback
- [ ] Conditional verification of Operaa email forwarding & website admin notifications (no backend changes)
- [ ] Draft-only proposal & follow-up workflows (Canva if verified, else Google Docs; blank pricing/scope/terms)
- [ ] `Lost` suppression/reopening, `Nurture` scheduled review drafts, and `Error_Queue` tested synthetically

---

## Phases

### Phase 1: Project Setup & Architecture Design
**Status:** ✅ Complete
**Objective:** Initialize GSD in `sales_automation`, formalize the Google Sheets data model, manual WhatsApp path, conditional intake gates, human-review checkpoints, and phased v1.0 roadmap without writing application code or connecting live accounts.
**Requirements:** REQ-01
**Plans:**
- [x] Plan 1.1: Initialize GSD extension assets and structure
- [x] Plan 1.2: Author `SPEC.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `DECISIONS.md`
**Completion Check:** All `.gsd/` planning files exist, pass GSD Doctor structural/artifact checks, match every confirmed requirement, and `git status` shows zero application code or live integration config.
**Owner Actions Required:**
- Review Phase 1 deliverables and explicitly approve starting Phase 2.
- Confirm Zapier plan tier (`DEC-01`) and preferred draft destination (`DEC-02`) before Phase 2.

---

### Phase 2: System of Record & Manual WhatsApp Capture
**Status:** 🔄 In Progress (Paused at Google Sheets Authorization Gate)
**Objective:** Build the `VenturelyHub_Sales_Tracker_v1` Google Sheet (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`), authorize Google Sheets in Zapier, and build + test the manual capture SOP and synthetic verification rules for the two WhatsApp numbers (no Zaps created in Phase 2).
**Depends on:** Phase 1 approval
**Requirements:** REQ-02, REQ-03, REQ-04
**Plans:**
- [ ] Plan 2.1: Authorize Google Sheets (`GoogleSheetsV2CLIAPI`) and create `VenturelyHub_Sales_Tracker_v1` (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`)
- [ ] Plan 2.2: Document manual WhatsApp capture SOP and run synthetic verification (`is_synthetic = TRUE`)
**Completion Check:**
- Submit 2 synthetic manual intake entries (`whatsapp_business_manual` and `whatsapp_personal_manual`) with `is_synthetic = TRUE` → 2 clean rows in `Leads`.
- Re-submit a synthetic duplicate (matching email first, then a second test matching phone-only) → **0 duplicate rows** created; existing row updated and `dedupe_merge` logged in `Activity_Log`.
**Owner Actions Required:**
- Approve Phase 2 start (`/plan 2`).
- Create or grant access to the target Google Drive folder / Google Sheet in Zapier (`Google Sheets` OAuth connection).
- Confirm the two WhatsApp handlers' names/roles for the `owner` dropdown.

---

### Phase 3: Calendar Sync, Call Notes & Conditional Intake Verification
**Status:** ⬜ Not Started
**Objective:** Check Google account Meet transcript/Gemini notes capability, verify whether Operaa supports forwarding/IMAP and whether the website form sends parseable admin notifications, wire Google Calendar discovery tracking + manual call-notes fallback (plus automated Drive/Docs transcript or email intake only if verified).
**Depends on:** Phase 2
**Requirements:** REQ-05, REQ-06
**Plans:**
- [ ] Plan 3.1: Capability verification (Google Meet transcripts/Gemini notes, Operaa forwarding/IMAP, website notification email check) and conditional gate updates in `Config_Lookup`
- [ ] Plan 3.2: Build Google Calendar discovery linkage + manual call-notes summary & follow-up draft flow (plus conditional Drive transcript / email intake Zap if verified)
**Completion Check:**
- Documented verification proof for Meet transcripts, Operaa forwarding/IMAP, and website email notifications.
- Create a synthetic `[TEST] Discovery Call` Calendar event matching a synthetic lead → `stage` advances to `Discovery booked`.
- Submit synthetic manual call notes (and synthetic Drive Doc if Meet transcripts are supported) → structured summary appended to `Leads.notes` and follow-up saved **only as a Draft** (0 emails sent).
**Owner Actions Required:**
- Connect Google Calendar (and Google Drive / Gmail if used) in Zapier.
- Check Operaa Email Suite settings for forwarding rules or IMAP/SMTP availability (`BLK-02`).
- Check admin inbox to confirm whether `venturelyhub.com/contact` emits a structured notification email (`BLK-01`).
- Confirm Google Workspace Meet transcript / Gemini notes availability (`BLK-03`) without enabling live recording prematurely.

---

### Phase 4: Proposal Drafting & Human-Review Gates
**Status:** ⬜ Not Started
**Objective:** Verify Canva template integration support (falling back to Google Docs if unsupported), implement draft-only proposal generation triggered on `Proposal drafting`, and enforce blank/marked placeholders for unapproved pricing, scope, and terms alongside human-review follow-up drafts.
**Depends on:** Phase 3
**Requirements:** REQ-07, REQ-08
**Plans:**
- [ ] Plan 4.1: Verify Canva integration / Brand Template autofill capability (or finalize Google Docs template)
- [ ] Plan 4.2: Build `Proposal drafting` workflow saving draft URL to `Leads.draft_link` with blank commercial placeholders
**Completion Check:**
- Move a synthetic `Qualified` lead to `Proposal drafting` → draft URL written to `Leads.draft_link` within target run time.
- Inspect generated draft → client name/company/service interest populated; pricing, scope, and terms are explicitly blank/marked `[TBD — OWNER REVIEW]`; **0 external messages sent**.
**Owner Actions Required:**
- Confirm Canva plan and share existing proposal template references if testing Canva integration (`BLK-04`).
- Optionally supply approved pricing, service scope, and terms if ready (`BLK-05`); otherwise confirm placeholder format.

---

### Phase 5: Lost / Nurture Lifecycle, Error Handling & End-to-End Dry Run
**Status:** ⬜ Not Started
**Objective:** Implement `Nurture` scheduled reminder/draft creation, `Lost` reminder suppression + reopening logic, `Error_Queue` alerting, manual `Won` handoff checklist (or conditional Operaa API handoff if verified & approved), and full synthetic UAT.
**Depends on:** Phase 4
**Requirements:** REQ-09, REQ-10
**Plans:**
- [ ] Plan 5.1: Build `Nurture` scheduler (draft-only), `Lost` suppression & reopen handling, and `Error_Queue` alert path
- [ ] Plan 5.2: End-to-end synthetic UAT + `Won` handoff procedure + cleanup of synthetic test rows
**Completion Check:**
- Synthetic `Lost` lead receives 0 reminders when scheduler runs; synthetic inbound return on same `dedupe_key` reopens lead and increments `reopened_count` without duplicating rows.
- Synthetic `Nurture` lead with `next_step_date = today` creates 1 reminder/draft for review and sends 0 external messages.
- Malformed synthetic payload triggers an `Error_Queue` row with `resolution_status = open`.
- Synthetic `Won` lead produces handoff checklist (or verified Operaa draft if `BLK-06` is unlocked and approved).
**Owner Actions Required:**
- Confirm whether `teams.venturelyhub.com` / `operaa.venturelyhub.com` exposes an API for `Won` handoff (`BLK-06`) or keep `Won` handoff as a manual checklist for v1.0.
- Review synthetic UAT report before switching any Zap from test mode to live production use.

---

## Progress Summary

| Phase | Status | Plans | Complete |
|---|---|---|---|
| 1 - Project Setup & Architecture Design | ✅ Complete | 2/2 | 100% |
| 2 - System of Record & Manual WhatsApp Capture | ⬜ Not Started | 0/2 | — |
| 3 - Calendar Sync, Call Notes & Conditional Intake | ⬜ Not Started | 0/2 | — |
| 4 - Proposal Drafting & Human-Review Gates | ⬜ Not Started | 0/2 | — |
| 5 - Lost / Nurture Lifecycle & End-to-End Dry Run | ⬜ Not Started | 0/2 | — |

---

## Timeline

| Phase | Started | Completed | Duration |
|---|---|---|---|
| 1 | 2026-12-13 | 2026-12-13 | Phase 1 setup & design |
| 2 | — | — | — |
| 3 | — | — | — |
| 4 | — | — | — |
| 5 | — | — | — |
