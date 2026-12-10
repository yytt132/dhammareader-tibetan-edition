# Datasheet: Dhammareader Scholarly Clean Tibetan Canon Edition

## 1. Motivation & Scope
- **Purpose**: Provide an archival, DOI-citable, clean Tibetan canonical source corpus covering the **Kangyur**, **Tengyur**, and **Sungbum** where woodblock plate captions (도상설명), folio/WordPerfect control artifacts, TBRC scan input forms, unconverted ACIP Latin residue, mojibake, and stray `pyewts` slash brackets (`༼...༽`) are cleanly separated from canonical text without destroying diplomatic provenance.
- **Total Public Scope**: **5,562 works · 1,576,285 semantic segments** (5,707 DB works minus 145 copyright-excluded works = 5,562 public works; matches `catalog/works.tsv` 100%)
  - Kangyur: 565 works · 378,276 segments (cleaned: 165 · flagged_unresolved: 0)
  - Tengyur: 3,384 works · 768,199 segments (cleaned: 1,590 · flagged_unresolved: 5)
  - Sungbum: 1,613 works · 429,810 segments (cleaned: 11,445 · flagged_unresolved: 40)

## 2. Non-Destructive Two-Layer Architecture
Every segment preserves:
1. `bo_diplomatic`: Exact baseline (`COALESCE(tibetan_unicode_corrected, tibetan_unicode)` from Stage 6 `library.sqlite`).
2. `bo_clean`: Clean canonical Tibetan text.
3. Standoff arrays (`extracted_paratext`, `source_gaps`, `editorial_normalizations`, `acip_fixes`) with exact offsets/substrings such that applying them to `bo_diplomatic` reproduces `bo_clean` **byte-for-byte** (`roundtrip_failures = 0`).

## 3. Cleaning Operations Summary
- Total segments cleaned/annotated: **12,287**
- Total extracted paratext spans: **6,712**
- Total source gap / uncertain reading anchors: **7,450**
- Breakdown by category:
```json
{
  "uncertain_reading": 7218,
  "empty_bracket_marker": 3127,
  "marginal_outline_tag": 3060,
  "post_edit_typography": 2524,
  "acip_unicode_fix": 2192,
  "folio_ornament": 1698,
  "folio_control_artifact": 1683,
  "pyewts_slash_bracket_unwrapped": 1061,
  "stray_brace_removed": 262,
  "illegible": 189,
  "cover_title": 163,
  "editorial_brace_unwrapped": 127,
  "stray_bracket_removed": 95,
  "folio_header": 57,
  "encoding_garbage": 44,
  "woodblock_plate_caption": 26,
  "modern_editorial_metadata": 19,
  "encoding_control_artifact": 6,
  "missing_or_damaged": 1
}
```

## 4. Automated Verification & Quality Assurance
- Round-trip traceability failures: **0** / 1,576,285 (100.00% lossless)
- TEI-XML P5 well-formedness verified: **5,562** / 5,562 works (**0** errors)
- License violations: **0** (100% ALL/ACIP public-domain verified; 733 excluded/duplicate parts logged)
- Residual defects remaining in non-unresolved `bo_clean` (after Layer E polish pass: 1,571 segments across 263 files):
```json
{
  "curly": 0,
  "gug": 0,
  "mojibake": 0,
  "latin": 0,
  "qmark": 0,
  "sanskrit_plus_stacks": 0,
  "verified_sanskrit_ksha": 0
}
```
- Empty-after-clean segments (183) carry explicit `render_role` (`cover_title`: 157, `metadata_skip`: 14, `punctuation_only`: 11, `plate_caption`: 1); 18 previously blank Sungbum segments with full canonical ACIP (`S00120M`, `S00168E`, `S00507E`) were recovered via `pyewts`; `flagged_unresolved` reduced from 440 to **45** (Kangyur 0, Tengyur 5, Sungbum 40).

## 5. Stratified 200-Segment Gold Evaluation
- **Sample**: 200 stratified segments (100 edited + 100 unedited controls across Kangyur, Tengyur, Sungbum; `seed=20261210`)
- **Round 1 (Blind Pre-Hardening Audit)**: Precision `0.92` | Recall `0.9892` | F1 `0.9534` | Canonical Integrity `0.96`
- **Round 2 (Post-Hardening Re-Verification after fixing Codex `?` & `B4` slash-pairing bugs)**: Precision `0.99` | Recall `0.99` | F1 `0.99` | Canonical Integrity `0.995`
- **Independent High-Risk Audit**: 163 targeted segments (all 17 woodblock captions + medium-confidence/dirty items) audited by Neon (`136` philological overrides applied; `1` Sanskrit colophon false positive reverted)
- **Details**: `reports/gold_eval_200.json`

## 6. Known Limitations
- Segments marked `clean_status: "flagged_unresolved"` contain severe upstream encoding corruption or unreadable xylograph passages that require direct physical woodblock/witness collation and are intentionally NOT guessed.
- Korean translations are intentionally omitted from this source-only DOI package.
