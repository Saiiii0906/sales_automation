# VenturelyHub Sales Automation — Project Specification

> **Status**: `FINALIZED` (v1.0 Design Baseline; conditional external integrations remain gated pending verification in Phases 2–5)
>
> ⚠️ **Planning Lock**: No application code, Zap creation, or live integrations until the owner approves transition to Phase 2.

---

## Vision
Build a phased, human-in-the-loop sales automation pipeline for VenturelyHub anchored on Google Sheets as the v1.0 system of record, capturing leads from manual WhatsApp intake (and conditionally from website contact notifications and Operaa email forwarding if verified), organizing discovery calls and call summaries (Google Calendar/Meet with manual fallback), generating review-only proposal and follow-up drafts (leaving unapproved pricing, scope, and terms blank), and safely managing `Lost` and `Nurture` lifecycle states without ever auto-sending external messages or touching live customer data during setup.

---

## Goals
1. **Unified v1.0 Lead Tracker** — Establish a minimal, deduplicated Google Sheets pipeline covering `New enquiry` through `Won / Lost / Nurture` with clear ownership, next steps, and consent tracking.
2. **Zero-Risk Multi-Channel Capture** — Support safe manual capture for the two WhatsApp numbers immediately, and conditionally connect website contact notifications and Operaa email forwarding only after capability verification.
3. **Human-Reviewed Sales Workflows** — Automate internal summaries, reminders, and draft creation (call summaries, follow-up drafts, proposal drafts) while keeping all external sending and commercial terms under explicit human approval.
4. **Reliable Lifecycle & Error Handling** — Enforce deterministic deduplication, `Lost` suppression with safe reopening, `Nurture` scheduled review drafts, and visible error logging.

---

## Non-Goals (Out of Scope for v1.0)
- **No automated external sending** — Proposals, replies, and Nurture follow-ups must remain drafts for human review.
- **No WhatsApp account automation** — Neither the regular WhatsApp Business app number nor the personal WhatsApp number will be connected, scraped, or automated.
- **No website backend modification or live form submission** — Do not bypass, alter, or submit `https://venturelyhub.com/contact` (OTP-protected custom Next.js backend).
- **No invented commercial terms** — Never fabricate pricing, service scope, SLAs, or legal terms.
- **No unverified Operaa assumptions** — Do not treat Operaa as Gmail or build automated Operaa writes without a verified, owner-approved connection.
- **No live call recording/transcription activation in setup phases** — Check account capability first; never enable recording/transcription without explicit approval.
- **No silent CRM replacement** — Google Sheets is the confirmed v1.0 system of record.

---

## Users
- **Sales / Lead Handlers (2 team members)** — Capture enquiries arriving on the two WhatsApp numbers, review drafts, run discovery calls, and update deal stages.
- **Project Owner / Founder** — Approves architecture gates, supplies commercial pricing/scope/terms, reviews proposal and follow-up drafts, and authorizes any future Operaa handoff or account connections.

---

## Constraints
- **System of record (v1.0):** Google Sheets.
- **Pipeline stages (exact):** `New enquiry` → `Contacted` → `Discovery booked` → `Qualified` → `Proposal drafting` → `Proposal sent` → `Decision pending` → `Won` / `Lost` / `Nurture`.
- **Privacy & data minimization:** Store only fields needed for sales progression and consent; exclude OTPs, raw chat exports, passwords, and unnecessary PII.
- **Testing safety:** Later build/test phases must use synthetic records (`is_synthetic = TRUE`) and never contact real prospects or submit the live website form.
- **Verification before assumption:** Conditional paths (website admin emails, Operaa forwarding/IMAP, Meet transcripts, Canva template autofill, Operaa project handoff) are marked `UNVERIFIED` or `BLOCKED` until proven in their respective phase.

---

## Success Criteria
- [ ] All confirmed leads (starting with manual WhatsApp capture) land in the Google Sheets `Leads` tab with zero duplicate rows for matching normalized email/phone.
- [ ] Every external communication (proposal draft, follow-up, Nurture message) stops at a human-review draft state with zero automatic sends.
- [ ] Unapproved pricing, scope, and terms remain explicitly blank/marked for owner review in all generated proposal drafts.
- [ ] `Lost` leads stop automated follow-up reminders while preserving `lost_reason` and cleanly supporting reopening if the prospect returns.
- [ ] `Nurture` leads remain open with a future `next_step_date` and generate a review-only reminder or draft when due.
- [ ] All automation failures route to `Error_Queue` rather than failing silently, verified via synthetic test runs.

---

## 1. Minimum Google Sheets Data Model (v1.0)

Workbook name (planned for Phase 2): `VenturelyHub_Sales_Tracker_v1`

### Tab 1: `Leads` (Primary System of Record)

| Column | Field Name | Type / Format | Required | Minimization & Validation Rule |
|---|---|---|---|---|
| A | `lead_id` | String (`VH-YYYYMMDD-NNN`) | Yes | System-generated immutable ID |
| B | `created_at` | ISO-8601 UTC | Yes | Timestamp of first capture |
| C | `source` | Enum | Yes | `website_form` \| `operaa_email` \| `whatsapp_business_manual` \| `whatsapp_personal_manual` \| `other` |
| D | `source_detail` | String | No | e.g., handler name (`WA-Biz`, `WA-Personal`) or email subject ref; no raw message dump |
| E | `contact_name` | String | Yes | Prospect full name or display name |
| F | `contact_email` | String (lowercase) | Conditional | Normalized lowercase trimmed (`trim().toLowerCase()`); primary dedupe lookup column; at least email or phone required |
| G | `contact_phone` | String (E.164) | Conditional | Plain-text E.164 digits with explicit `+<countrycode>` (never invent country code); secondary dedupe lookup column; at least email or phone required |
| H | `company` | String | No | Organization name if known |
| I | `service_interest` | String / Enum | Yes | VenturelyHub service vertical or brief topic |
| J | `stage` | Enum | Yes | `New enquiry`, `Contacted`, `Discovery booked`, `Qualified`, `Proposal drafting`, `Proposal sent`, `Decision pending`, `Won`, `Lost`, `Nurture` |
| K | `owner` | Enum / String | Yes | `Business WhatsApp handler`, `Personal WhatsApp handler`, or `Owner` |
| L | `last_activity_at` | ISO-8601 UTC | Yes | Updated on every stage change, note, or touchpoint |
| M | `last_activity_summary` | String (<=240 chars) | Yes | Concise summary of latest event |
| N | `next_step` | String | Conditional | Required for open/Nurture leads; cleared when `Lost` or `Won` |
| O | `next_step_date` | Date (`YYYY-MM-DD`) | Conditional | Drives Nurture/follow-up reminders; must be blank when `stage = Lost` |
| P | `notes` | String (concise) | No | Key qualification context / call summary only (no sensitive personal info or raw chat logs) |
| Q | `consent_preferences` | Enum + Note | Yes | `allowed` \| `pending_confirmation` \| `opted_out` + optional preferred channel (`email` / `whatsapp` / `call`) |
| R | `lost_reason` | String | Conditional | Optional when `stage = Lost` (e.g., `budget`, `timing`, `no_response`, `competitor`, `scope_mismatch`, `other`) |
| S | `reopened_count` | Integer | Yes (default `0`) | Incremented when a `Lost` lead returns and reopens |
| T | `draft_link` | URL | No | Link to Google Doc / Canva / Gmail draft awaiting human review |
| U | `dedupe_key` | String (Helper/Display) | Yes | Auto-computed helper/display key (normalized email if present, else normalized phone); **display only — never use as the sole duplicate lookup** |
| V | `is_synthetic` | Boolean (`TRUE`/`FALSE`) | Yes (default `FALSE`) | Must be `TRUE` for all test runs so synthetic rows never mix with real pipeline metrics |

### Supporting Tabs
- **`Activity_Log`** (append-only audit trail): `event_id`, `lead_id`, `timestamp`, `event_type` (`intake`, `dedupe_merge`, `call_summary`, `draft_created`, `stage_change`, `reopened`, `error`), `channel`, `summary`, `actor`, `is_synthetic`.
- **`Error_Queue`** (dead-letter / failure log): `error_id`, `timestamp`, `workflow_name`, `source`, `dedupe_key_or_ref`, `error_message`, `resolution_status` (`open` \| `resolved` \| `ignored`), `is_synthetic`.
- **`Config_Lookup`** (reference enums): Valid `stage` values, `source` values, `owner` list, `lost_reason` codes, and automation feature flags (`website_intake_enabled = FALSE`, `operaa_forwarding_enabled = FALSE`, `meet_transcripts_enabled = FALSE`, `canva_autofill_enabled = FALSE`, `operaa_handoff_enabled = FALSE`).

### Duplicate Lead Detection Rules
1. **Normalize before lookup (never invent missing country codes):**
   - Email: `trim().toLowerCase()`.
   - Phone: strip spaces, dashes, and parentheses; **must include an explicit `+<countrycode>`** (E.164, e.g., `+919876543210`). Never invent or assume a default country code—if absent, prompt the handler or route automated payloads to `Error_Queue`.
   - `Leads!U` (`dedupe_key`) is a **helper/display column only**; never rely on it as the sole duplicate lookup (an existing row with both email and phone displays email in `U`, so a phone-only enquiry would miss `U`).
2. **Two-step separate lookup order on every intake (multi-row check):**
   - **Step 1 (Email first):** If normalized `contact_email` is non-empty, search **all** rows in `Leads` matching `Leads!F` (`contact_email`) (e.g., `find_many_rows` on `COL$F`).
   - **Step 2 (Phone second):** Only if Step 1 finds **0** matches (or incoming email is empty) and normalized `contact_phone` is non-empty, search **all** rows in `Leads` matching `Leads!G` (`contact_phone`) (e.g., `find_many_rows` on `COL$G`).
3. **Collision, Merge vs. Create behavior:**
   - **Ambiguous / shared collision (> 1 matching row in Step 1 or Step 2):** Do **not** merge automatically. Log an `open` review item in `Error_Queue` (and flag in `Activity_Log` if needed) for human resolution.
   - **Exact 1 match found:** Do **not** create a new row.
     - If matched by email and incoming `contact_phone` differs from an existing non-empty `contact_phone`, **preserve the existing phone** and flag the changed phone number for human review (`notes`, `Activity_Log`, and `Error_Queue`).
     - If matched by phone on a phone-only row and incoming enquiry provides a confirmed `contact_email`, merge only the confirmed email (plus append dated summary to `notes` and update `last_activity_at` / `last_activity_summary`) and log `dedupe_merge` in `Activity_Log`.
   - **No match found (0 rows in Step 1 and Step 2):** Create 1 new `Leads` row (`stage = New enquiry`, `reopened_count = 0`) and log `intake` in `Activity_Log`.
   - **Special case — Matched lead has `stage = Lost`:** Do not overwrite history silently. Reopen only on an explicit new enquiry/inbound touchpoint (or manual handler trigger): set `stage = New enquiry` (or `Contacted`), increment `reopened_count`, preserve previous `lost_reason` in `Activity_Log` (`reopened`), and set a new `next_step` / `next_step_date`.
4. **Pre-write API validation rule for future Zaps:**
   - Google Sheets API v4 `values.*` writes bypass the spreadsheet's UI `strict: true` Data Validation. Every future Zapier workflow (Phases 3–5) **must** normalize fields, require explicit country codes on phones, execute the two-step `COL$F` → `COL$G` multi-row check, and validate all enums/required/`Lost`/`Nurture` rules via Zapier Filters/Paths **before** writing to `Leads` (routing invalid payloads to `Error_Queue`).

---

## 2. Safe Manual Capture Path (Two WhatsApp Numbers)

- **Scope & safety rule:** Regular WhatsApp Business app (Number 1) and personal WhatsApp (Number 2) remain purely manual in v1.0. No unofficial APIs, browser scraping, or WhatsApp consumer UI automation.
- **Capture interface:** Direct manual entry into the `VenturelyHub_Sales_Tracker_v1` Google Sheet (`Leads` + `Activity_Log`), guided by `Config_Lookup!K1:L7` and `docs/manual-whatsapp-capture.md` (Zapier's `GoogleFormsCLIAPI` cannot create forms, and no form is published in v1.0 Phase 2).
- **Required fields on manual entry (target < 60 seconds):**
  - `source`: `whatsapp_business_manual` or `whatsapp_personal_manual`
  - `owner`: `Business WhatsApp handler`, `Personal WhatsApp handler`, or `Owner`
  - `contact_name`, `contact_phone` (explicit `+<countrycode>` + digits, never invented), optional `contact_email` (lowercase trimmed) & `company`
  - `service_interest`, `consent_preferences`, `next_step`, `next_step_date`
  - Concise 1–2 line summary in `notes` (never paste full personal chat transcripts)
- **Processing:** Handlers perform the two-step check (`contact_email` Col `F` first, then `contact_phone` Col `G` separately—never relying solely on helper `dedupe_key` Col `U`), flagging ambiguous collisions or changed phones for human review rather than merging blindly.

---

## 3. Conditional Intake Paths (Blocked / Unverified)

### 3A. Website Contact Form (`https://venturelyhub.com/contact`)
- **Status:** `BLOCKED / UNVERIFIED`
- **Verified facts (Phase 0):** Custom Next.js form requiring email OTP (`POST /api/queries/send-otp` → `POST /api/queries`). Owner has no backend/source access.
- **Conditional integration design:**
  - **Condition to unlock:** Owner confirms `/api/queries` dispatches an admin notification email with structured lead fields, **and** that mailbox can forward copies to an automation inbox.
  - **If confirmed:** Forward notification emails → `Email Parser by Zapier` / `Gmail` trigger → parse `{clientName, clientEmail, companyName, serviceType, phone, description}` → deduplicate & upsert into `Leads` (`source = website_form`).
  - **If unconfirmed / blocked:** Website enquiries follow the manual capture form (`source = website_form`) until backend webhook access (`POST` to Zapier `Catch Hook`) or structured notification forwarding becomes available.

### 3B. Operaa Email Suite
- **Status:** `UNVERIFIED`
- **Constraint:** Operaa remains the primary email home; do not assume Operaa is Gmail.
- **Conditional integration design:**
  - **Condition to unlock:** Owner verifies whether Operaa supports (a) **rule-based auto-forwarding** (or manual forwarding) of sales enquiry emails to a dedicated Gmail automation address, or (b) **IMAP/SMTP** credentials (`IMAP by Zapier` `New Email`).
  - **If forwarding to Gmail is supported:** Filter forwarded sales enquiries in Gmail (`label: sales-intake`) → Zapier `Gmail` trigger → deduplicate & upsert into `Leads` (`source = operaa_email`) → optionally create a Gmail **draft** reply for human review (with Reply-To / sending kept manual in Operaa unless Gmail sending is explicitly approved).
  - **If IMAP is supported (and preferred):** `IMAP by Zapier` (`New Email`) → filter/parse → upsert into `Leads`.
  - **If neither is supported:** Manual entry via the intake form (`source = operaa_email`).

---

## 4. Google Meet Transcripts & Manual Call-Notes Fallback

- **Status:** `UNVERIFIED (Meet Transcripts)` / `AVAILABLE VIA MANUAL FALLBACK`
- **Verified facts (Phase 0):** Zapier's `Google Meet` app has **0 triggers** and cannot read transcripts directly. Today, no Meet transcripts or AI notes exist on the account.
- **Calendar linkage (available once authorized):**
  - `Google Calendar` (`New Event` / `Event Updated` / `Event Ended`) matches booked discovery calls by external attendee email against `Leads.contact_email` and updates `stage` → `Discovery booked` (logging to `Activity_Log`).
- **Conditional transcript path (only if authorized & supported):**
  1. In Phase 3, check whether the Google account's Workspace edition supports Meet Transcripts or Gemini *"Take notes for me"* saving Google Docs into Google Drive (e.g., *Meet Recordings*). Do not enable recording/transcription without owner confirmation.
  2. If supported and authorized: trigger Zapier `Google Drive` (`New File in Folder`) on the designated notes folder → match meeting title/date/attendees to `Leads` → extract structured summary (problem, scope signals, objections, next step) → update `Leads.notes` & `last_activity_*` → generate a **draft** follow-up email for human review.
- **Mandatory v1.0 fallback (active when transcripts are unavailable):**
  - Handler submits a short post-call entry (via structured Call Notes Form or Sheet update) capturing key takeaways, stage outcome (`Qualified`, `Proposal drafting`, `Nurture`, or `Lost`), and `next_step_date`.
  - Optionally triggers an AI-assisted **draft** follow-up email (never auto-sent) using only the handler's approved notes.

---

## 5. Proposal-Drafting Path (Canva Conditional + Blank Commercial Fields)

- **Status:** `UNVERIFIED (Canva API/Autofill Support)` / `BLOCKED ON COMMERCIAL CONTENT (Pricing, Scope, Terms)`
- **Hard commercial guardrail:** Approved pricing, service scope, and terms do not exist yet. Every generated draft **must leave these fields blank or explicitly marked**:
  - `[TBD — OWNER REVIEW: APPROVED SCOPE]`
  - `[TBD — OWNER REVIEW: PRICING]`
  - `[TBD — OWNER REVIEW: PAYMENT & LEGAL TERMS]`
- **Trigger:** Human moves `Leads.stage` to `Proposal drafting` (or clicks/triggers a manual draft request).
- **Conditional Canva path (Phase 4 verification):**
  - Verify whether the owner's Canva plan and existing templates support programmatic autofill (Canva Brand Templates with tagged data fields via Canva MCP / Zapier Canva integration).
  - **If verified:** Populate only safe prospect metadata (`client_name`, `company`, `date`, `service_interest`, `prepared_by`) into a copy of the Canva template, leaving pricing/scope/terms fields blank/placeholdered, and write the Canva edit URL into `Leads.draft_link`.
  - **If unsupported (fallback):** Generate a structured **Google Docs** proposal draft from a clean template with the same prospect metadata and blank `[TBD — OWNER REVIEW]` commercial blocks, saving the Doc link in `Leads.draft_link`.
- **Human checkpoint:** Owner/handler fills approved pricing/scope/terms, exports/reviews the proposal, and manually sends it before updating `stage` to `Proposal sent`.

---

## 6. Error Handling, Deduplication, Human Review & Lost/Nurture Testing

### Error Handling
- Wrap multi-step Zaps with explicit filter guards (e.g., ignore `consent_preferences = opted_out`, ignore rows missing both email and phone, ignore internal domain test noise unless `is_synthetic = TRUE` during test runs).
- Route Zapier execution errors / malformed intake rows into the `Error_Queue` tab and create an internal owner alert (never silent drops).
- Require pre-write Zapier Filters/Paths and idempotent two-step `COL$F` → `COL$G` multi-row deduplication checks (`find_many_rows`) before row creation/update, because Google Sheets API `values.*` writes bypass the spreadsheet's UI Data Validation rules.

### Human Review Checkpoints
1. **No Auto-Send Gate:** All outbound emails/proposals remain drafts (`Gmail` Draft / `Google Docs` Draft / Canva Edit Draft). Only a human clicks Send.
2. **Commercial Terms Gate:** Pricing, scope, and terms stay blank until owner provides an approved catalog.
3. **Consent Gate:** If `consent_preferences = opted_out` (or `stage = Lost`), no follow-up drafts or reminders are generated.
4. **Operaa Handoff Gate (`Won`):** Marking a lead `Won` generates a manual handoff checklist by default; automated Operaa project creation is disabled unless a supported API/webhook is verified and approved.

### Lost / Nurture Behavior & Synthetic Testing
- **`Lost` behavior:**
  - Setting `stage = Lost` records optional `lost_reason`, clears `next_step_date` (stopping reminders), logs `stage_change` in `Activity_Log`, and suppresses any scheduled Nurture/follow-up Zapier filters (`Filter: stage != Lost AND stage != Won`).
  - Reopening: New inbound activity on a matching `dedupe_key` (or manual reopen) moves `stage` to `New enquiry` / `Contacted`, increments `reopened_count`, preserves prior `lost_reason` in `Activity_Log`, and sets a new `next_step_date`.
- **`Nurture` behavior:**
  - Setting `stage = Nurture` requires a future `next_step_date` and `next_step`.
  - Daily/scheduled check filters rows where `stage = Nurture` AND `next_step_date <= today` AND `consent_preferences != opted_out`.
  - Action: creates an internal reminder row/notification and/or a **review-only Gmail draft**; advances/awaits human confirmation before scheduling the next date.
- **Synthetic testing plan:**
  - Use synthetic records flagged `is_synthetic = TRUE` (e.g., `Synthetic Test Lead 1`, `synthetic+test1@example.com`, `+15550100101`).
  - Verify `Lost` stops scheduled checks on synthetic `Lost` rows, verify reopening increments `reopened_count` without creating a duplicate row, and verify `Nurture` with `next_step_date = today` produces a draft/reminder without sending any external email.
  - Clean up or archive synthetic rows after verification proofs are captured.

---

## 7. Open Decisions and Blockers

| ID | Category | Item / Question | Current State | Owner Action Needed to Resolve |
|---|---|---|---|---|
| **BLK-01** | Website Intake | Does `/api/queries` send a structured admin notification email when a visitor submits the OTP-verified contact form? | `UNVERIFIED / BLOCKED` (no backend access) | Check admin inbox for past form notifications (without sharing PII—just confirm field structure & sender) or provide backend webhook access |
| **BLK-02** | Email (Operaa) | Does Operaa Email Suite support rule-based forwarding to Gmail or IMAP/SMTP access? | `UNVERIFIED` | Check Operaa admin/mail settings for forwarding rules or IMAP/SMTP credentials |
| **BLK-03** | Meet Transcripts | Does the Google account's Workspace edition support Meet Transcripts or Gemini *"Take notes for me"*? | `UNVERIFIED` | Confirm Google Workspace plan/settings in a later phase before enabling anything |
| **BLK-04** | Proposal Templates | Are Canva templates set up as Brand Templates with autofill fields, and is Canva integration supported on your Canva plan? | `UNVERIFIED` | Confirm Canva plan (Pro/Teams/Enterprise) and whether Canva MCP/Zapier integration may be verified in Phase 4 |
| **BLK-05** | Commercial Content | Approved pricing, service scope definitions, and standard terms do not yet exist | `BLOCKED` | Supply approved pricing, scope, and terms (until then, drafts leave these blank) |
| **BLK-06** | Operaa Handoff (`Won`) | Does `teams.venturelyhub.com` / `operaa.venturelyhub.com` expose a documented API/webhook for creating project/work records on `Won`? | `BLOCKED` (HTTP 401 Basic Auth / custom Express SPA) | Confirm whether an internal API exists and whether automated `Won` handoff is desired after v1.0 |
| **DEC-01** | Zapier Plan | Confirm whether the Zapier account is on a paid tier supporting multi-step Zaps, Paths/Filters, Schedule, and Webhooks | `OPEN` | Confirm Zapier subscription tier before Phase 2 build |
| **DEC-02** | Draft Email Home | When creating follow-up drafts for human review, confirm whether Gmail drafts (connected to forwarded/sales alias) are acceptable while Operaa remains the email home | `OPEN` | Confirm draft creation destination (Gmail Drafts vs. Google Docs text snippets pasted into Operaa) |

---

*Last updated: 2026-12-13*
