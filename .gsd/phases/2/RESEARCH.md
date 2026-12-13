---
phase: 2
level: 1.5
updated: 2026-12-13T17:35:41+05:30
---

# Phase 2 Discovery & Research

## 1. Zapier MCP Route Verification (Read-Only)

- **`Google Sheets` (`GoogleSheetsV2CLIAPI`):**
  - Available in Zapier catalog (`read: 7`, `write: 21`, `search: 8`).
  - Enabled actions on MCP server (`inspect_zapier_actions`): `[]` (not enabled yet).
  - Connected Google accounts (`list_zapier_connections`): `[]` (0 connections).
  - OAuth connection URL (`manage_zapier_connections` without `default_connection_id`): `https://mcp.zapier.com/api/v1/connect-auth/GoogleSheetsV2CLIAPI?accountId=29633274`.
  - Expected Google OAuth permissions requested by Zapier for Google Sheets: Google Sheets read/write access (`spreadsheets`) and Google Drive file listing/management (`drive` / `drive.file`) so Zapier can locate, create, read, and update spreadsheets. Exact consent screen scopes are shown during user OAuth sign-in.

- **`Google Forms` (`GoogleFormsCLIAPI`):**
  - Available in Zapier catalog (`read: 2`, `write: 1`, `search: 0`).
  - Triggers (`search_triggers`): `new_form_response`, `updated_form_response`.
  - Connected accounts (`list_zapier_connections`): `[]` (0 connections).
  - **Limitation:** Zapier's `GoogleFormsCLIAPI` only reads/triggers on responses and writes a response — it does not create, configure, or publish a new Google Form. Per Phase 2 instructions (*do not publish or share a form; if Forms is unavailable or requires unapproved access, use the Sheet's manual-entry process and note the difference*), Phase 2 uses the **Google Sheet's manual-entry process** rather than creating a Google Form.

## 2. Phase 2 Scope Boundaries
- Do **not** create Zaps in Phase 2 (`No Zaps` scope constraint).
- Do **not** connect website, email, WhatsApp, Meet, Canva, or Operaa.
- Do **not** enter real customer data; test exclusively with `is_synthetic = TRUE` rows.
- Exact `Leads` schema from `.gsd/SPEC.md` (`A`–`V`, 22 columns) plus tabs `Activity_Log`, `Error_Queue`, `Config_Lookup` (and optional `Manual_Intake_Guide` instructions or repo documentation). Note: Confirm with user whether handler instructions live in a repo doc + Sheet notes/instructions without adding unapproved columns to `Leads`.
- Role labels for WhatsApp `owner`: `Business WhatsApp handler`, `Personal WhatsApp handler` (plus `Owner` in `Config_Lookup`).
