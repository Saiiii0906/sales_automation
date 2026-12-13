# VenturelyHub Proposal-Content Blueprint (Local Fallback)

> **Header Status:** `DRAFT — HUMAN REVIEW REQUIRED`
> **Canva Blocker (`BLK-04`):** Automated Canva Brand Template autofill is unavailable on the connected Canva account (`brand-templates` = `[]`, `autofill` capability absent, and `Create Design` only initializes blank designs without text-field population). Per Phase 4 rules, this local Markdown blueprint is the active fallback; Gmail/Google Docs are **not** substituted, and **follow-up emails remain out of scope** (`DEC-02` open).

---

## 1. Eligibility & Safety Gates (Before Creating Any Draft)

A proposal draft may be generated **only** when every gate below passes:
1. **Stage Gate:** `Leads.stage` must equal **`Proposal drafting`**. Any other stage (`New enquiry`, `Contacted`, `Discovery booked`, `Qualified`, `Proposal sent`, `Decision pending`, `Won`, `Lost`, `Nurture`) **refuses to draft**.
2. **Test Isolation Gate:** During Phase 4 synthetic validation, `Leads.is_synthetic` must equal **`TRUE`**. Non-synthetic records (`FALSE`) are **refused** during test runs.
3. **Deduplication & Contact Integrity (Phase 2 Rules):**
   - If reading or updating `Leads`, normalize and check `contact_email` (`Col F`) first (`trim().toLowerCase()`), then `contact_phone` (`Col G`) separately (`+<countrycode><digits>`; **never invent a country code**).
   - Do **not** rely solely on `dedupe_key` (`Col U`).
   - Route ambiguous/shared collisions (`> 1` match) or changed phone numbers on email matches to `Error_Queue` (`open`) for human review.
4. **Service Clarity Gate:** `Leads.service_interest` must clearly match an approved service in [venturelyhub-services-catalog.md](./venturelyhub-services-catalog.md). If `service_interest` is blank, vague, or ambiguous, **stop and log an `open` human-review flag in `Error_Queue`**—never invent scope or capabilities.
5. **Commercial Guardrail (`BLK-05`):** Leave all unapproved commercial fields blank or explicitly marked **`[TBD — OWNER REVIEW]`**. Never invent pricing, discounts, delivery dates, guarantees, project scope, or legal terms.

---

## 2. Proposal Markdown Template

```markdown
# DRAFT — HUMAN REVIEW REQUIRED

**Document Status:** DRAFT — HUMAN REVIEW REQUIRED (Do NOT send or share externally until approved)
**Lead ID:** {{lead_id}}
**Prepared Date:** {{YYYY-MM-DD}}
**Prepared By:** {{owner}}
**Synthetic Test Record:** {{is_synthetic}}

---

## 1. Prospect & Company Overview
- **Prospect Name:** {{contact_name}}
- **Company:** {{company_or_TBD}}
- **Primary Contact:** {{contact_email_or_phone}}
- **Requested Service Vertical:** {{verified_service_interest}} *(from VenturelyHub Services Catalog)*

## 2. Qualified Context (From Intake & Discovery Notes Only)
- **Summary of Requirements:** {{notes_summary_without_unverified_claims}}

## 3. Proposed Scope & Deliverables
- **Service Category / Vertical:** {{verified_service_interest}}
- **Detailed Deliverables & In-Scope Work:** `[TBD — OWNER REVIEW]`
- **Out-of-Scope Exclusions:** `[TBD — OWNER REVIEW]`
- **Client Dependencies / Assumptions:** `[TBD — OWNER REVIEW]`

## 4. Timeline & Milestones
- **Target Kickoff Date:** `[TBD — OWNER REVIEW]`
- **Estimated Delivery Dates / Phases:** `[TBD — OWNER REVIEW]`

## 5. Commercials & Terms
- **Pricing / Fee Structure:** `[TBD — OWNER REVIEW]`
- **Discounts (if any):** `[TBD — OWNER REVIEW]`
- **Payment Schedule:** `[TBD — OWNER REVIEW]`
- **Legal Terms, MSA / NDA & Guarantees:** `[TBD — OWNER REVIEW]`

---

## 6. Mandatory Human-Review Gate Checklist (Complete Before Sharing)
- [ ] Confirmed correct prospect name, contact details, and company.
- [ ] Confirmed service vertical and scope match the qualified lead notes.
- [ ] Confirmed pricing, delivery dates, assumptions, and legal terms are approved (`[TBD — OWNER REVIEW]` placeholders replaced).
- [ ] Confirmed zero unsupported capabilities, guarantees, or unfilled placeholders remain.
- [ ] Explicit owner approval obtained before converting/exporting or sharing externally.
```

---

## 3. Mandatory Human-Review Checklist (Operational Gate)

Before any proposal moves from `Proposal drafting` to `Proposal sent` (or leaves the repository/workspace):
1. **Correct prospect and company:** Verify `contact_name`, `company`, `contact_email`, and `contact_phone` match the confirmed `Leads` record.
2. **Service and scope match the qualified lead:** Verify `service_interest` matches [venturelyhub-services-catalog.md](./venturelyhub-services-catalog.md) and reflects actual discovery call notes.
3. **Pricing, dates, assumptions, and terms are approved:** Replace every `[TBD — OWNER REVIEW]` placeholder only with owner-approved commercial content.
4. **No unsupported claims or unfilled commercial placeholders remain:** Confirm zero invented guarantees, SLAs, discounts, or leftover `[TBD — OWNER REVIEW]` tags.
5. **Proposal is approved before it is shared externally:** Obtain explicit human/owner sign-off; automation must **never** send or share proposals automatically.
