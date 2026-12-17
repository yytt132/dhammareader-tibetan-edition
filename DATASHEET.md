# Datasheet: Dhammareader Scholarly Clean Tibetan Canon Edition

## 1. Motivation & Scope
- **Purpose**: Provide an archival, DOI-citable, clean Tibetan canonical source corpus covering the **Kangyur**, **Tengyur**, and **Sungbum** where woodblock plate captions (도상설명), folio/WordPerfect control artifacts, TBRC scan input forms, unconverted ACIP Latin residue, mojibake, stray `pyewts` slash brackets (`༼...༽`), and Derge-verified ACIP tsheg/orthographic errata are cleanly resolved without destroying diplomatic provenance.
- **Release**: `2026-12-17`
- **Total Public Scope**: **5,562 works · 1,570,757 semantic segments** (5,707 DB works minus 145 copyright-excluded works = 5,562 public works; matches `catalog/works.tsv` 100%; 54 newly identified Sungbum duplicate streams / 5,528 segments removed across 7 works in `2026-12-17`)
  - Kangyur: 565 works · 378,276 segments (cleaned: 526 · flagged_unresolved: 0)
  - Tengyur: 3,384 works · 768,199 segments (cleaned: 3,568 · flagged_unresolved: 5)
  - Sungbum: 1,613 works · 424,282 segments (cleaned: 12,087 · flagged_unresolved: 40)

## 2. Non-Destructive Two-Layer Architecture
Every segment preserves:
1. Diplomatic baseline (`acip_original`, `tibetan_unicode`, `tibetan_unicode_corrected`): untouched from the Esukhia-aligned edition.
2. Scholarly clean layer (`tibetan_unicode_clean` / `bo_clean`): clean canonical Tibetan text (`null` in `text/` when identical to baseline).
3. Standoff annotations (`paratext_standoff` in `text/`; split by category in `jsonl/`): exact offsets/substrings such that applying them to the diplomatic baseline reproduces the clean text **byte-for-byte** (`roundtrip_failures = 0`).

## 3. Cleaning & Witness-Errata Operations Summary
- Total segments cleaned/annotated: **16,226** (`cleaned`: 16,181 · `flagged_unresolved`: 45)
- Layer F witness-verified errata (`2026-12-17`): **3,072** segments (3,223 standoff edits across 937 works; **2,465** `user_20261215` apparatus entries accepted across 678 files in `apparatus/`)
  - Kangyur: 361 segments · Tengyur: 1,984 segments · Sungbum: 727 segments
  - Breakdown by rule: `{"F2_derge_a11_tsheg_verified": 2625, "F1_derge_witness_errata_td04019": 6, "F4_sungbum_ortho_bar_to_par": 548, "F3_sungbum_morphological_tsheg": 44}`
- Total extracted paratext spans: **6,708**
- Total source gap / uncertain reading anchors: **7,426**
- Breakdown by `paratext_type`:
```json
{
  "uncertain_reading": 7194,
  "pyewts_slash_bracket_unwrapped": 4504,
  "acip_unicode_fix": 3388,
  "empty_bracket_marker": 3127,
  "marginal_outline_tag": 3060,
  "acip_tsheg_erratum": 2673,
  "post_edit_typography": 2524,
  "folio_ornament": 1693,
  "folio_control_artifact": 1683,
  "acip_orthographic_erratum": 550,
  "stray_brace_removed": 262,
  "illegible": 189,
  "cover_title": 163,
  "editorial_brace_unwrapped": 127,
  "stray_bracket_removed": 95,
  "folio_header": 57,
  "encoding_garbage": 44,
  "woodblock_plate_caption": 26,
  "modern_editorial_metadata": 20,
  "encoding_control_artifact": 6,
  "missing_or_damaged": 1
}
```

## 4. Automated Verification & Quality Assurance
- Round-trip traceability failures: **0** / 1,570,757 (100.00% lossless)
- TEI-XML P5 well-formedness verified: **5,562** / 5,562 works (**0** errors)
- License & zero-Korean verification: **0** license violations, **0** Korean Hangul characters in any text field (787 excluded/duplicate parts logged)
- Residual defects remaining in non-unresolved canonical text:
```json
{
  "latin": 0,
  "qmark": 0,
  "gug": 0,
  "sanskrit_plus_stacks": 0,
  "verified_sanskrit_ksha": 0,
  "curly": 3,
  "mojibake": 8
}
```
- Empty-after-clean segments (183) carry explicit `render_role` (`cover_title`: 157, `metadata_skip`: 14, `punctuation_only`: 11, `plate_caption`: 1).

## 5. Stratified 200-Segment Gold Evaluation (2026-12-10 Clean Layer)
- **Sample**: 200 stratified segments (100 edited + 100 unedited controls across Kangyur, Tengyur, Sungbum; `seed=20261210`)
- **Round 1 (Blind Pre-Hardening Audit)**: Precision `0.92` | Recall `0.9892` | F1 `0.9534` | Canonical Integrity `0.96`
- **Round 2 (Post-Hardening Re-Verification)**: Precision `0.99` | Recall `0.99` | F1 `0.99` | Canonical Integrity `0.995`
- **Independent High-Risk Audit**: 163 targeted segments audited (`136` philological overrides applied; `1` Sanskrit colophon false positive reverted)
- **Details**: `reports/gold_eval_200.json`

## 6. Known Limitations
- Segments marked `clean_status: "flagged_unresolved"` (45) contain severe upstream encoding corruption or unreadable xylograph passages that require direct physical woodblock/witness collation and are intentionally NOT guessed.
- Korean translations are intentionally omitted from this source-only DOI package.
