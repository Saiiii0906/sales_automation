---
phase: 5
level: 1.5
updated: 2026-12-13T23:28:00+05:30
---

# Phase 5 Discovery & Research

## 1. Current System Baseline (Phases 1–4)

- **System of record:** `VenturelyHub_Sales_Tracker_v1` (`1AEI0UHv56bRiL_4qyO0T7nKpQPh3xU7mfwqhP5LXvtQ`) with exact 4 tabs (`Leads`, `Activity_Log`, `Error_Queue`, `Config_Lookup`) and 22 columns (`A`–`V`) on `Leads`.
- **Active Zapier connections:** `Google Sheets`, `Google Calendar`, `Google Drive`, `Gmail`, and `Canva`.
- **Disabled Zapier drafts:** `VenturelyHub Call Notes & Discovery Sync (Draft)` (`01a26f8a-03d4-7b6b-ae7f-c1bea51d01e5`, `enabled: false`, `triggers: []`, `is_private: true`).
- **Repository documentation:** `docs/manual-whatsapp-capture.md`, `docs/manual-call-notes.md`, `docs/proposal-blueprint.md`, `docs/venturelyhub-services-catalog.md`. Zero repository application code exists.

## 2. Phase 5 Design Decisions

- **Lost & Nurture Lifecycle Verification:** Implement a **disabled, unpublished** Zapier workflow draft (`VenturelyHub Lost & Nurture Lifecycle (Draft)`, `manual: true`, `enabled: false`, `is_synthetic === true` lock) to test `Lost` closure (including `force_all_fields: "true"` clearing `COL$N` & `COL$O` `next_step_date` while leaving `COL$U` blank for `ARRAYFORMULA`), `Lost` suppression + reopening (`reopened_count + 1`), and `Nurture` future-date validation + review-only reminder logging (`Activity_Log`) with **zero external sends**.
- **Won Handoff (`BLK-06`):** Keep `operaa_handoff_enabled = FALSE` and provide a manual `Won` Operaa handoff checklist (`docs/won-handoff-checklist.md`) until an Operaa API/webhook is verified and approved.
- **Safety & No-Code Discipline:** Do not write application code merely to trigger CodeRabbit; report CodeRabbit review truthfully as not applicable for Markdown/GSD documentation. Keep all synthetic rows flagged `is_synthetic = TRUE`.
