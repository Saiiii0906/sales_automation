# Won Lead → Manual Operaa Project Handoff Checklist (v1.0)

> **Status:** Manual procedure only (`operaa_handoff_enabled = FALSE` in `Config_Lookup`)
> **Blocker (`BLK-06`):** `teams.venturelyhub.com` (HTTP 401 Basic Auth) and `operaa.venturelyhub.com` (custom Express SPA) expose no verified public/documented project-creation API or Zapier connector. Do **not** automate Operaa writes until an authorized internal API is documented and explicitly approved by the owner.

---

## 1. Prerequisites Before Marking a Lead `Won`
1. Confirm the 5-point Human-Review Gate in [proposal-blueprint.md](./proposal-blueprint.md) is complete.
2. Confirm final approved pricing, scope, delivery dates, and legal terms (`MSA` / `NDA` / payment terms) have been agreed with the client.

## 2. Update `VenturelyHub_Sales_Tracker_v1`
1. Locate the lead in **`Leads`** using the Phase 2 two-step lookup (`contact_email` Col `F` first, `contact_phone` Col `G` second).
2. Set `stage` = **`Won`**.
3. Update `last_activity_at`, `last_activity_summary` (e.g., `"Proposal approved; manual Operaa handoff initiated"`), and clear active sales follow-up `next_step_date` (or set `next_step = "Manual Operaa onboarding complete"`).
4. Append an **`Activity_Log`** row (`event_type = stage_change`, `channel = manual_handoff`, `is_synthetic = FALSE`).

## 3. Manual Operaa / Team Portal Onboarding
1. Log into `https://teams.venturelyhub.com/` / `https://operaa.venturelyhub.com/` manually.
2. Create the client/project record using the approved scope, timeline, and owner assignments from `Leads.notes` and the approved proposal.
3. Record confirmation in `Leads.notes` (without storing passwords, OTPs, or payment credentials in the Sheet).
