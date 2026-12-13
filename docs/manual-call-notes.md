# Manual Call-Notes Fallback & Conditional Intake Verification (v1.0)

> **Status:** Active fallback for discovery & sales call capture (`meet_transcripts_enabled = FALSE`)
> **System of Record:** `VenturelyHub_Sales_Tracker_v1` (Google Sheets)
> **Constraint:** No automated Meet transcripts or Gemini *"Take notes for me"* exist on `srisaikiranktambalkar@gmail.com` today (`Meet Recordings` folder not present in Drive). Do **not** enable recording/transcription without explicit owner approval.

---

## 1. Google Calendar Scheduling Context vs. Call Content

- **Google Calendar (`Google Calendar` Zapier connection active):** Only used for **scheduling context** (e.g., matching external attendee email / event date / meeting title to mark `stage = Discovery booked`).
- **Strict boundary:** Calendar event descriptions and titles must **never** be treated as a source of call content or transcripts.

---

## 2. Active Manual Call-Notes Workflow (< 2 minutes post-call)

After every discovery or sales call:

1. **Identify the Lead (Two-Step Lookup — Never rely solely on `dedupe_key` Col `U`):**
   - Normalize attendee email (`trim().toLowerCase()`) and search **`Leads!F` (`contact_email`)** first.
   - If no email match exists (or email was not captured), normalize phone (`+<countrycode><digits>`, **never inventing a country code**) and search **`Leads!G` (`contact_phone`)** separately.
   - **Collision / phone-change rule:** If `> 1` row matches, stop and log an `open` review item in `Error_Queue`. If email matches but phone changed, keep the existing phone and log a review item in `Error_Queue` + `Leads.notes`.
2. **Capture Structured Sales Fields Only (Data Minimization):**
   - **Problem / Need:** 1–2 concise lines on prospect goals and pain points.
   - **Requested Service Vertical (`service_interest`):** Align with VenturelyHub services; **do not invent pricing, scope commitments, or terms**.
   - **Timeline / Urgency & Fit:** Brief qualification note (`Qualified`, `Proposal drafting`, `Nurture`, or `Lost`).
   - **Next Step & Date (`next_step`, `next_step_date`):**
     - If `Lost`: record optional `lost_reason` and **clear `next_step_date`** (stops reminders).
     - If `Nurture`: keep lead open and set a **future** `next_step_date` (`YYYY-MM-DD` > today).
3. **Update `Leads` & Log `Activity_Log`:**
   - Update `stage`, `last_activity_at` (ISO-8601 UTC), `last_activity_summary`, `next_step`, `next_step_date`, and append `[YYYY-MM-DD Call] <summary>` to `notes`.
   - Append an `Activity_Log` row with `event_type = call_summary`, `channel = google_meet_manual`, `actor = Owner` (or handler role), and `is_synthetic = FALSE` (`TRUE` for tests).
4. **No Auto-Sent Emails:** Do not send automated follow-ups or calendar invitations; follow-up email drafting belongs to Phase 4 (draft-only with human review).

---

## 3. Future Automated Transcript Path (Currently Disabled: `FALSE`)

If the owner later upgrades to an eligible Google Workspace edition / AI plan with Gemini *"Take notes for me"* or Meet Transcripts enabled (saving Google Docs into Drive's `Meet Recordings` folder):
1. `Google Drive` (`New File in Folder` on `Meet Recordings`) + `Export File` (`text/plain`) will feed an extraction step for only the agreed sales fields above.
2. Pre-write validation + two-step `Col F` → `Col G` lookup will apply before updating `Leads`.

---

## 4. Exact Questions to Resolve Blocked Conditional Intakes

### A. For Website Owner / Backend Admin (`BLK-01`: `https://venturelyhub.com/contact`)
1. When `POST /api/queries` succeeds after email OTP verification, **does the backend send an admin notification email**? If yes:
   - What is the exact **From** address, **To** address, **Subject** format, and **body template** (field labels for `clientName`, `clientEmail`, `companyName`, `serviceType`, `phone`, `description`, `referralCode`)?
   - Can that admin mailbox forward a copy (or BCC) of verified `/api/queries` notifications to a dedicated intake alias (without exposing unrelated inbox mail)?
2. Alternatively, can the backend developer add a signed outbound `POST` webhook to a Zapier `Catch Hook` URL on successful `/api/queries` submission?

### B. For Operaa Administrator (`BLK-02`: Operaa Email Suite / `operaa.venturelyhub.com`)
1. Which underlying mail server / hosting stack powers Operaa Email Suite (and which domain handles inbound MX for `info@venturelyhub.com`)?
2. Does Operaa support **server-side selective forwarding** (or filter rules) to forward only sales enquiry emails to Gmail for Zapier parsing while keeping Operaa as the primary email home?
3. If forwarding is not available, does Operaa expose **IMAP (`993` SSL/TLS) and SMTP (`465`/`587`)** credentials for a dedicated sales inbox (plus hostnames and whether 2FA/app-passwords are required)?
