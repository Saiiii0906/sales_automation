---
phase: 3
level: 1.5
updated: 2026-12-13T18:45:00+05:30
---

# Phase 3 Discovery & Research

## 1. Zapier MCP Connection & Trigger Audit (Read-Only)

- **`Google Calendar` (`GoogleCalendarCLIAPI`):** Connected (`026bc532-b031-81fd-860c-9d6e6e5d7e6d`, `srisaikirantambalkar@gmail.com`). 15 actions (`Find Events`, `Find Calendars`, `Get Calendar Information`, etc.) and 7 triggers (`new_event`, `event_ended_v2`, `event_start`, `event_updated`, `event_cancelled`, `calendar`, `search`). `new_event` and `event_ended_v2` accept `calendarid` (and optional `search_term` on `event_ended_v2`) and expose scheduling metadata only (never call transcript content).
- **`Google Drive` (`GoogleDriveCLIAPI`):** Connected (`02486959-7a28-83f5-9892-a6b7983ba168`, `srisaikirantambalkar@gmail.com`). 22 actions (`Find a Folder`, `Find a File`, `Export File`, `Retrieve File or Folder by ID`, etc.) and 5 triggers (`file`, `file_in_folder_v2`, `file_in_folder_v3`, `folder`, `updated_file`).
- **`Gmail` (`GoogleMailV2CLIAPI`):** Connected (`0277e5db-2b83-864c-8fc2-89d85a14f43c`, `srisaikirantambalkar@gmail.com`). 14 actions and 8 triggers (`message`, `label_message_v2`, etc.).
- **`Google Sheets` (`GoogleSheetsV2CLIAPI`):** Connected (`024852ce-175f-8387-9113-2857c318b0b3`, `srisaikiranktambalkar@gmail.com`). 37 actions.
- **`Google Docs` (`GoogleDocsV2CLIAPI`):** Not connected (`0` connections). Not required in Phase 3 since no Meet transcript path exists today and `Google Drive` already provides `Export File` if needed later.
- **`Google Meet` (`GoogleMeetCLIAPI`):** Not connected (`0` connections) and exposes `0` triggers and `0` read actions.

## 2. Meet Transcripts & AI Notes Verification

- Connected Google account is `srisaikirantambalkar@gmail.com` (personal `@gmail.com` account, not a Google Workspace domain edition).
- Standard personal `@gmail.com` accounts do not include native Google Workspace Meet Transcripts or Gemini *"Take notes for me"* (which require eligible Business/Enterprise Google Workspace editions + Gemini add-on or a qualifying personal Google AI plan, and depend on the meeting organizer's license).
- Safe Drive folder check (`google_drive_find_a_folder` exact match for `"Meet Recordings"`, `run_d8a6c03d`) returned `[]` — confirming no `Meet Recordings` storage path exists today.
- **Conclusion:** Automated Meet transcript intake remains **disabled** (`meet_transcripts_enabled = FALSE` in `Config_Lookup`). **Manual call-note entry** is the active fallback for v1.0.

## 3. Conditional Website & Operaa Verification Routes

- **Website (`https://venturelyhub.com/contact`):** Custom Next.js OTP form (`POST /api/queries/send-otp` → `POST /api/queries`). Cannot verify whether an admin notification email is emitted without backend access, submitting the live form, or reading private admin mail. Keep `website_intake_enabled = FALSE` and document exact questions for the website admin.
- **Operaa Email Suite (`https://operaa.venturelyhub.com` / `https://teams.venturelyhub.com`):** Discontinued public "Opera Mail" client (2016) was desktop-only without server-side forwarding; VenturelyHub's custom `Opera Client Portal` has no public docs and no Zapier connector (`0` matches in Phase 0). Forwarding or IMAP/SMTP capability cannot be verified without reading mailbox contents or changing settings. Keep `operaa_forwarding_enabled = FALSE` and document exact questions for the Operaa administrator.

## 4. ROADMAP.md Constraint Alignment

- `ROADMAP.md` Phase 3 originally listed creating a synthetic Calendar event and a follow-up draft flow.
- Per current Phase 3 constraints (*do not create a real calendar event*, *keep all workflows disabled*, *do not start Phase 4*), Phase 3 aligns by:
  1. Documenting manual call-note entry (`docs/manual-call-notes.md`) as the active fallback.
  2. Evaluating Calendar triggers for scheduling context only.
  3. Staging a **disabled/unpublished** Zapier workflow draft (`manual: true`, `enabled: false`) tested solely via `run_workflow_draft` with `is_synthetic = TRUE` JSON inputs against `VenturelyHub_Sales_Tracker_v1`.
