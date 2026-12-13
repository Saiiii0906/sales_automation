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

### Step 1 — Normalize & Check for an Existing Lead (Email First, Then Phone Separately)
1. Open the **`Leads`** tab in `VenturelyHub_Sales_Tracker_v1`.
2. **Normalize incoming values first (never invent missing data):**
   - **Email:** `trim` whitespace and convert to **lowercase** (e.g., `alex@acme.com`).
   - **Phone:** strip spaces, hyphens, and parentheses (`+15550100101`). **Every phone number must include an explicit `+<countrycode>`** (E.164 format). **Never invent or guess a country code** if the prospect did not provide one—ask/confirm the country code first (or flag in `Error_Queue` if an automated source omits it).
3. **Two-step lookup (do NOT rely solely on `dedupe_key` Col `U`):**
   - **Check 1 — Email (`contact_email`, Col `F`):** If the prospect provided an email, search **Col `F` (`contact_email`)** for that normalized email. *(Why not Col `U` alone? A lead with both email and phone displays email in `U`, so a phone-only search on `U` would miss it.)*
   - **Check 2 — Phone (`contact_phone`, Col `G`):** If no email was provided—or Check 1 returned **0** matches—search **Col `G` (`contact_phone`)** separately for the normalized `+<countrycode><digits>` phone number.

*(Note: Column `U` (`dedupe_key`) is a helper/display column only. Do not edit it manually or use it as the sole lookup column.)*

### Step 2 — Handle Collisions, Existing Matches, or New Leads

#### Case A: Ambiguous / Shared Collision (> 1 Match Found in Col `F` or Col `G`)
1. **Stop — do NOT merge automatically** if a generic/shared email (e.g., `info@company.com`) or shared phone matches more than one row in `Leads`.
2. Add an `open` review entry in **`Error_Queue`** noting the shared email/phone and conflicting `lead_id`s so a human reviewer decides which record to update.

#### Case B: Exact 1 Existing Lead Found (Update & Log)
1. **Do not create a new row** in `Leads`.
2. **Check for changed vs. missing contact fields:**
   - **Matched by email, incoming phone differs from existing non-empty phone:** Do **not** overwrite the existing `contact_phone` silently. Keep the original phone, note the new phone as `Needs review` in `notes` / `last_activity_summary`, and log an `open` review item in **`Error_Queue`** + **`Activity_Log`** for human confirmation.
   - **Matched by phone on a phone-only row, incoming enquiry provides an email:** Merge **only the confirmed normalized email** into `contact_email` (Col `F`).
3. Update `last_activity_at` (ISO-8601 UTC), `last_activity_summary`, `next_step`, and `next_step_date`, and append a concise 1–2 line summary to `notes`.
4. Add a row to **`Activity_Log`** (`event_type = dedupe_merge`, `channel = whatsapp_business_manual` or `whatsapp_personal_manual`, `actor = Business WhatsApp handler` or `Personal WhatsApp handler`, `is_synthetic = FALSE` for live leads).
5. **If the existing lead's `stage` is `Lost` and the prospect reached back out:**
   - Change `stage` from `Lost` to `New enquiry` (or `Contacted`).
   - Increment `reopened_count` by `1`.
   - Record the reopen in `Activity_Log` (`event_type = reopened`) while preserving `lost_reason` history, and set a fresh `next_step` + `next_step_date`.

#### Case C: No Match Found (Create New Lead)
Add one row at the bottom of **`Leads`** with:
- `lead_id`: `VH-YYYYMMDD-NNN` (unique sequential ID)
- `created_at` & `last_activity_at`: current ISO-8601 UTC timestamp
- `source`: **`whatsapp_business_manual`** (Business WhatsApp) or **`whatsapp_personal_manual`** (Personal WhatsApp)
- `source_detail`: brief context (e.g., `Inbound WA enquiry`)
- `contact_name`: prospect name (required)
- `contact_email` and/or `contact_phone`: at least one required; lowercase trimmed email in Col `F`, `+<countrycode><digits>` in Col `G` (Col `G` is Plain Text formatted so `+` is preserved)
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

Valid pipeline stages (enforced by UI dropdown in `Leads!J`):
`New enquiry` → `Contacted` → `Discovery booked` → `Qualified` → `Proposal drafting` → `Proposal sent` → `Decision pending` → `Won` / `Lost` / `Nurture`

### `Lost` Rules
1. Set `stage` = `Lost`.
2. Select `lost_reason` (`budget`, `timing`, `no_response`, `competitor`, `scope_mismatch`, `other`) if known.
3. **Clear `next_step_date`** (and clear/close `next_step`). The Sheet's UI validation rejects any non-blank `next_step_date` when `stage = Lost`, ensuring follow-up reminders stop.
4. Log `stage_change` in `Activity_Log`.
5. If the prospect later returns, reopen the existing row (do not add a duplicate) and increment `reopened_count`.

### `Nurture` Rules
1. Set `stage` = `Nurture`.
2. **Keep the lead open** and enter a concrete `next_step` plus a **future** `next_step_date` (`YYYY-MM-DD` > today). The Sheet's UI validation rejects blank or past/today dates when `stage = Nurture`.
3. Never auto-send follow-ups; any future reminder or draft requires human review before sending.

---

## 4. Note for Future Zapier Automations (Phases 3–5)

Because Google Sheets API `values.*` writes bypass the spreadsheet's UI `strict: true` Data Validation, all future Zapier workflows must perform normalization, two-step multi-row lookups (`find_many_rows` on `contact_email` Col `F`, then `contact_phone` Col `G`), country-code verification (never inventing one), collision checks (`> 1` match → `Error_Queue`), and pre-write field/stage validation in Zapier Filters/Paths before writing to Google Sheets.

---

## 5. Synthetic Test Isolation Rule

All non-production testing must set `is_synthetic = TRUE` on `Leads`, `Activity_Log`, and `Error_Queue` (rows highlight light blue automatically). Never mix synthetic test rows into real pipeline counts or real prospect outreach.
