---
milestone: v1.0 — VenturelyHub Sales Automation
version: 1.0.0
updated: 2026-12-13T14:37:16+05:30
---

# Roadmap

> **Current Phase:** 5 - Lost / Nurture Lifecycle, Error Handling & End-to-End Dry Run
> **Status:** complete (v1.0 dry run verified; blockers remain before live use)

## Must-Haves (from SPEC)

- [x] GSD initialized and `SPEC.md` / `ROADMAP.md` / `STATE.md` aligned with confirmed constraints
- [x] Google Sheets `Leads`, `Activity_Log`, `Error_Queue`, and `Config_Lookup` system of record with deduplication
- [x] Safe manual capture SOP/form for both WhatsApp numbers (no WhatsApp account automation)
- [x] Calendar discovery tracking + Meet transcript capability check & manual call-notes fallback
- [x] Conditional verification of Operaa email forwarding & website admin notifications (no backend changes)
- [x] Proposal-draft local Markdown blueprint & 5-point human-review gates (Canva autofill verified unsupported; blank pricing/scope/terms; follow-up emails out of scope per `DEC-02`)
- [x] `Lost` suppression/reopening, `Nurture` scheduled review drafts, and `Error_Queue` tested synthetically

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
**Status:** ✅ Complete
**Objective:** Build the `VenturelyHub_Sales_Tracker_v1` Google Sheet (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`), authorize Google Sheets in Zapier, and build + test the manual capture SOP and synthetic verification rules for the two WhatsApp numbers (no Zaps created in Phase 2).
**Depends on:** Phase 1 approval
**Requirements:** REQ-02, REQ-03, REQ-04
**Plans:**
- [x] Plan 2.1: Authorize Google Sheets (`GoogleSheetsV2CLIAPI`) and create `VenturelyHub_Sales_Tracker_v1` (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`)
- [x] Plan 2.2: Document manual WhatsApp capture SOP and run synthetic verification (`is_synthetic = TRUE`)
**Completion Check:**
- Submit 2 synthetic manual intake entries (`whatsapp_business_manual` and `whatsapp_personal_manual`) with `is_synthetic = TRUE` → 2 clean rows in `Leads`.
- Re-submit a synthetic duplicate (matching email first, then a second test matching phone-only) → **0 duplicate rows** created; existing row updated and `dedupe_merge` logged in `Activity_Log`.
**Owner Actions Required:**
- Approve Phase 2 start (`/plan 2`).
- Create or grant access to the target Google Drive folder / Google Sheet in Zapier (`Google Sheets` OAuth connection).
- Confirm the two WhatsApp handlers' names/roles for the `owner` dropdown.

---

### Phase 3: Calendar Sync, Call Notes & Conditional Intake Verification
**Status:** ✅ Complete
**Objective:** Verify Google account Meet transcript/Gemini notes capability, evaluate Calendar triggers for scheduling context only, document manual call-notes fallback (`docs/manual-call-notes.md`), prepare a disabled/unpublished Zapier draft workflow (`VenturelyHub Call Notes & Discovery Sync (Draft)`), and document safe admin verification questions for Website (`BLK-01`) and Operaa (`BLK-02`) without creating real Calendar events or activating triggers.
**Depends on:** Phase 2
**Requirements:** REQ-05, REQ-06
**Plans:**
- [x] Plan 3.1: Verify Meet/Website/Operaa routes safely and document active manual call-notes fallback (`docs/manual-call-notes.md`)
- [x] Plan 3.2: Build and synthetically test a disabled/unpublished Zapier workflow draft (`is_synthetic = TRUE`) enforcing pre-write validation and two-step dedupe
**Completion Check:**
- Documented verification proof for Meet transcripts (`srisaikirantambalkar@gmail.com`, no `Meet Recordings` folder), Website (`BLK-01`), and Operaa (`BLK-02`), with `Config_Lookup` conditional flags kept `FALSE`.
- Active manual call-notes SOP documented in `docs/manual-call-notes.md` (Calendar triggers evaluated for scheduling context only; zero real Calendar events created).
- Disabled/unpublished Zapier workflow draft tested via `run_workflow_draft` with `is_synthetic = TRUE` inputs (valid call-notes update, pre-write validation failure, and shared collision), leaving workflow `enabled: false` and `triggers: []`.
**Owner Actions Required:**
- Review `docs/manual-call-notes.md` and ask the Website owner (`BLK-01`) & Operaa admin (`BLK-02`) the documented verification questions.
- Confirm if you plan to upgrade to Google Workspace / Google AI plan for automated Meet transcripts later (`BLK-03`), or keep manual call notes for v1.0.

---

### Phase 4: Proposal Drafting & Human-Review Gates
**Status:** ✅ Complete
**Objective:** Verify Canva template integration availability (`brand-templates` = `[]`, `autofill` capability absent -> `BLK-04`), implement the local Markdown proposal-content blueprint (`docs/proposal-blueprint.md`) + verified service catalog (`docs/venturelyhub-services-catalog.md`) without substituting Gmail/Google Docs, keep follow-up emails out of scope (`DEC-02`), enforce `Proposal drafting` + `is_synthetic = TRUE` guards + `[TBD — OWNER REVIEW]` commercial placeholders, and verify all 4 synthetic test cases.
**Depends on:** Phase 3
**Requirements:** REQ-07 (REQ-08 deferred pending `DEC-02`)
**Plans:**
- [x] Plan 4.1: Confirm Canva OAuth authorization and verify Brand Template autofill capability
- [x] Plan 4.2: Build local Markdown proposal-content blueprint + 5-point human-review checklist and pass 4 synthetic test cases
**Completion Check:**
- Canva route verified (either authorized & inspected, or documented blocker `BLK-04` using local Markdown blueprint fallback).
- Proposal draft stops at saved draft / local blueprint marked `DRAFT — HUMAN REVIEW REQUIRED` with `[TBD — OWNER REVIEW]` placeholders (no invented pricing/scope/terms, no follow-up emails, 0 external sends).
- All 4 synthetic test cases pass (`Proposal drafting` + blank commercial fields, wrong stage rejected, `is_synthetic = FALSE` rejected, missing/ambiguous service info flagged for human review).
**Owner Actions Required:**
- Approve Canva OAuth connection (`https://mcp.zapier.com/api/v1/connect-auth/App205891CLIAPI?accountId=29633274`) OR instruct to skip Canva and use the local Markdown blueprint fallback.
- Supply approved pricing, service scope, and terms when ready (`BLK-05`).

---

### Phase 5: Lost / Nurture Lifecycle, Error Handling & End-to-End Dry Run
**Status:** ✅ Complete
**Objective:** Implement disabled/unpublished `Lost` & `Nurture` lifecycle workflow draft (`01a2708c-5aec-7efb-873e-3112939bc7f4`), `docs/won-handoff-checklist.md` (manual `Won` → Operaa procedure), and execute the full 7-part synthetic dry run (`is_synthetic = TRUE`) while keeping all conditional/blocked integrations disabled.
**Depends on:** Phase 4
**Requirements:** REQ-09, REQ-10
**Plans:**
- [x] Plan 5.1: Build disabled Lost/Nurture lifecycle Zapier draft & manual Won handoff checklist
- [x] Plan 5.2: Execute 7-part synthetic dry run, GSD verification, and feature-branch Git handoff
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
| 2 - System of Record & Manual WhatsApp Capture | ✅ Complete | 2/2 | 100% |
| 3 - Calendar Sync, Call Notes & Conditional Intake | ✅ Complete | 2/2 | 100% |
| 4 - Proposal Drafting & Human-Review Gates | ✅ Complete | 2/2 | 100% |
| 5 - Lost / Nurture Lifecycle & End-to-End Dry Run | ✅ Complete | 2/2 | 100% |

---

## Timeline

| Phase | Started | Completed | Duration |
|---|---|---|---|
| 1 | 2026-12-13 | 2026-12-13 | Phase 1 setup & design |
| 2 | 2026-12-13 | 2026-12-13 | Phase 2 build & synthetic verification |
| 3 | 2026-12-13 | 2026-12-13 | Phase 3 verification & disabled draft |
| 4 | 2026-12-13 | 2026-12-13 | Canva check & local proposal blueprint |
| 5 | 2026-12-13 | 2026-12-13 | Disabled lifecycle draft & 7-part dry run |
