---
phase: 4
level: 1.5
updated: 2026-12-13T23:05:00+05:30
---

# Phase 4 Discovery & Research

## 1. Canva Connection & Live Capability Verification (Zapier MCP)

- **Connected account:** `Canva` (`SriSaiKiran Tambalkar`, connection ID `02e6f48e-9957-8ef8-9298-aa3c4cd18d9a`, set as default).
- **Available Zapier Canva actions (`12` total, `0` triggers):**
  - Read/Search (`5`): `find_design`, `get_asset_upload_job`, `get_design_autofill_job`, `get_design_export_job`, `get_design_import_job`.
  - Write (`7`): `create_asset_upload_job`, `create_design`, `create_design_autofill_job_v2`, `create_design_export_job`, `create_design_import_job`, `move_folder_item`, `_zap_raw_request`.
- **Empirical Canva account checks (read-only):**
  1. `GET https://api.canva.com/rest/v1/brand-templates` (`run_4f14862f`): returned `{"items": []}` (**0 Brand Templates** exist on the account).
  2. `GET https://api.canva.com/rest/v1/users/me/capabilities` (`run_9e3c3919`): returned `{"capabilities": ["design_generation", "image_generation", "image_to_design_imports"]}` (**no `autofill` capability** on this Canva account/plan).
  3. `inspect_zapier_actions` on `canva_autofill_design_from_brand_template` returned `params: []`, confirming no Brand Templates are available to autofill.
  4. `canva_create_design` only creates blank preset/custom designs with optional image asset insertion—it cannot populate text placeholders in an existing proposal template.
  5. `canva_find_design` (`query: "proposal"`, `run_63ca1960`) returned only 2 unrelated files (`Smart_Phone_Project_Business_Model_Canvas.pdf`, `SIH2026-IDEA-Presentation-Format.pptx.pptx`).

## 2. Decision & Fallback Path

- **Canva Blocker (`BLK-04`):** Automated Canva template drafting is **not supported** on the current Canva account/plan (`canva_autofill_enabled` remains `FALSE` in `Config_Lookup`).
- **Fallback implemented:** Per Phase 4 instructions, **no Zapier workflow draft** is created in Phase 4 and neither Gmail nor Google Docs is substituted without owner approval. Instead, the repository provides:
  1. `docs/venturelyhub-services-catalog.md` — Verbatim VenturelyHub public service verticals from `https://venturelyhub.com/contact`.
  2. `docs/proposal-blueprint.md` — Local Markdown proposal-content blueprint (`DRAFT — HUMAN REVIEW REQUIRED`) with `[TBD — OWNER REVIEW]` commercial placeholders and the 5-point human-review checklist.
- **Follow-up emails:** Kept out of scope (`DEC-02` still undecided).
