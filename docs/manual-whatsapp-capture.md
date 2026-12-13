# Manual WhatsApp Lead Capture SOP (v1.0)

> **Applies to:** `Business WhatsApp handler` and `Personal WhatsApp handler`
> **System of Record:** `VenturelyHub_Sales_Tracker_v1` (Google Sheets)
> **Scope Rule:** Keep both WhatsApp numbers manual in v1.0. Do **not** connect, scrape, or automate either WhatsApp account, and do **not** publish a Google Form in Phase 2 (Zapier's `GoogleFormsCLIAPI` only reads/submits responses and cannot create/configure Forms, so handlers enter enquiries directly into the Google Sheet).

---

## 1. Data Minimization Rules (Before Entering Anything)

Record only business-relevant lead and progression fields. **Never** copy or paste:
- Full personal WhatsApp chat threads or forwarded private conversations
- Verification/OTP codes, passwords, payment details, or personal ID numbers
- Unapproved pricing, scope promises, or legal terms

---

## 2. Step-by-Step Capture Workflow (< 60 seconds)

### Step 1 — Check for an Existing Lead (Email First, Then Phone)
1. Open the **`Leads`** tab in `VenturelyHub_Sales_Tracker_v1`.
2. **Primary check (Email):** If the prospect shared an email address, normalize it (`trim` whitespace + `lowercase`, e.g., `alex@acme.com`) and search Column **`F` (`contact_email`)** or Column **`U` (`dedupe_key`)** using `Cmd+F` / `Ctrl+F`.
3. **Secondary check (Phone):** If no email match exists (or the prospect has not shared an email), normalize the phone number to E.164 digits with country code (strip spaces, hyphens, and parentheses, e.g., `+919876543210` or `+15550100101`) and search Column **`G` (`contact_phone`)** or Column **`U` (`dedupe_key`)**.

*(Note: Column `U` (`dedupe_key`) is auto-computed by the Sheet from normalized `contact_email` first, falling back to normalized `contact_phone` when email is blank. Do not overwrite Column `U` manually. Any accidental duplicate `dedupe_key` highlights light red.)*

### Step 2 — Update Existing Lead OR Create a New Lead

#### Case A: Existing Lead Found (Deduplicate & Merge)
1. **Do not create a new row** in `Leads`.
2. Fill in any missing contact fields (e.g., add `contact_email` or `company` if previously phone-only).
3. Update `last_activity_at` (ISO-8601 UTC, e.g., `2026-12-13T12:30:00Z`), `last_activity_summary`, `next_step`, and `next_step_date`.
4. Append a concise 1–2 line summary to `notes` (do not delete prior context).
5. Add a row to the **`Activity_Log`** tab with:
   - `event_id`: e.g. `EVT-YYYYMMDD-NNN`
   - `lead_id`: matching `Leads.lead_id`
   - `timestamp`: ISO-8601 UTC
   - `event_type`: `dedupe_merge`
   - `channel`: `whatsapp_business_manual` or `whatsapp_personal_manual`
   - `summary`: concise summary of the new enquiry
   - `actor`: `Business WhatsApp handler` or `Personal WhatsApp handler`
   - `is_synthetic`: `FALSE` (`TRUE` for synthetic tests)
6. **If the existing lead's `stage` is `Lost` and the prospect reached back out:**
   - Change `stage` from `Lost` to `New enquiry` (or `Contacted`).
   - Increment `reopened_count` by `1`.
   - Keep the previous `lost_reason` documented in `Activity_Log` (`event_type = reopened`) and set a fresh `next_step` + `next_step_date`.

#### Case B: No Match Found (Create New Lead)
Add one row at the bottom of **`Leads`** with:
- `lead_id`: `VH-YYYYMMDD-NNN` (unique sequential ID)
- `created_at` & `last_activity_at`: current ISO-8601 UTC timestamp
- `source`: **`whatsapp_business_manual`** (Business WhatsApp) or **`whatsapp_personal_manual`** (Personal WhatsApp)
- `source_detail`: brief context (e.g., `Inbound WA enquiry`)
- `contact_name`: prospect name (required)
- `contact_email` and/or `contact_phone`: at least one required; enter phone with leading `'` if needed or `+countrycode` digits so E.164 format is preserved
- `company`: company name if provided
- `service_interest`: requested VenturelyHub service vertical/topic
- `stage`: `New enquiry`
- `owner`: **`Business WhatsApp handler`** or **`Personal WhatsApp handler`**
- `last_activity_summary`: 1-line summary of enquiry
- `next_step` & `next_step_date`: concrete next action and `YYYY-MM-DD` date
- `notes`: concise 1–2 line scope/context summary only
- `consent_preferences`: `allowed`, `pending_confirmation`, or `opted_out`
- `reopened_count`: `0`
- `is_synthetic`: `FALSE` (`TRUE` only for test rows)

Then log a matching `event_type = intake` row in **`Activity_Log`**.

---

## 3. Pipeline Stages & Lost / Nurture Rules

Valid pipeline stages (enforced by dropdown in `Leads!J`):
`New enquiry` → `Contacted` → `Discovery booked` → `Qualified` → `Proposal drafting` → `Proposal sent` → `Decision pending` → `Won` / `Lost` / `Nurture`

### `Lost` Rules
1. Set `stage` = `Lost`.
2. Select `lost_reason` (`budget`, `timing`, `no_response`, `competitor`, `scope_mismatch`, `other`) if known.
3. **Clear `next_step_date`** (and clear/close `next_step`). The Sheet's validation rule rejects any non-blank `next_step_date` when `stage = Lost`, ensuring follow-up reminders stop.
4. Log `stage_change` in `Activity_Log`.
5. If the prospect later returns, reopen the existing row (do not add a duplicate) and increment `reopened_count`.

### `Nurture` Rules
1. Set `stage` = `Nurture`.
2. **Keep the lead open** and enter a concrete `next_step` plus a **future** `next_step_date` (`YYYY-MM-DD` > today). The Sheet's validation rule rejects blank or past/today dates when `stage = Nurture`.
3. Never auto-send follow-ups; any future reminder or draft requires human review before sending.

---

## 4. Synthetic Test Isolation Rule

All non-production testing must set `is_synthetic = TRUE` on `Leads`, `Activity_Log`, and `Error_Queue` (rows highlight light blue automatically). Never mix synthetic test rows into real pipeline counts or real prospect outreach.
