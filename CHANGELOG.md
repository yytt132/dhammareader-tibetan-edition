# Changelog

## 2026-12-17 (Layer F Derge-verified tsheg/orthographic errata and Sungbum deduplication)

Applies **Layer F** witness-verified ACIP syllable-boundary (tsheg) and orthographic errata corrections across **937**
public-domain works (**3,072** segments, **3,223** standoff edits) non-destructively in
`tibetan_unicode_clean`, promotes **2,465** Derge-verified apparatus decisions (`reviewer: user_20261215`) in
`apparatus/`, removes **54** newly identified hidden Sungbum duplicate streams (**5,528** segments across **7** works),
and regenerates valid TEI-XML P5 encodings for all modified works. The diplomatic layers (`acip_original`,
`tibetan_unicode`, `tibetan_unicode_corrected`) and `crosswalk/` remain untouched.

- **Layer F witness-verified ACIP errata (`3,072` segments across Kangyur `361`, Tengyur `1,984`, Sungbum `727`)**:
  - `TD04019` (*Āryalaṅkāvatāravṛtti* / `D4019`): **5** segments (`6` edits) verified against Derge (`དོན་དམ་བར་→དོན་དམ་པར་`, `རྣམ་བར་→རྣམ་པར་`, `ཚོགས་ཀྱིས་→ཚོགས་ཀྱི་ས་`, `རིགས་ཀྱིས་→རིགས་ཀྱི་ས་`, `ཉན་ཐོས་ཀྱིས་→ཉན་ཐོས་ཀྱི་ས་`).
  - Kangyur & Tengyur high-risk `A11_tsheg_position_differs` waves (`F2_derge_a11_tsheg_verified`: **2,625** standoff edits): context-audited Derge witness resolutions covering negation-inverting `ལམ→ལ་མ`, instrumental/genitive `ཀྱིས↔ཀྱི་ས` (`གྱིས↔གྱི་ས`, `གིས↔གི་ས`, `ཡིས↔ཡི་ས`), `བདག→བ་དག`, `གནས→ག་ནས`, `བསྟན→བ་སྟན`, `གཞན→ག་ཞན`, `གལ→ག་ལ`, `འོན→འོ་ན`, and `བདེ→བ་དེ`.
  - Sungbum morphological & orthographic errata: **43** segments (`44` edits, `F3_sungbum_morphological_tsheg`, e.g., `རྟགས་ལམ་ལྟོས་པར→རྟགས་ལ་མ་ལྟོས་པར`) and **528** segments (`548` edits, `F4_sungbum_ortho_bar_to_par`: `རྣམ་བར་→རྣམ་པར་` and `དོན་དམ་བར་→དོན་དམ་པར་`).
  - Every edit is recorded in `paratext_standoff` (`stage: layer_f_witness_errata_20261215`) with **0 round-trip failures** across all **1,570,757** segments.
- **`apparatus/` (2,465 entries across 678 files)**: updated `2,463` `A11_tsheg_position_differs` entries and `2` `TD04019` `A08_particle_witness_grammatical` entries from `proposed` (`witness_alignment`) to `accepted` (`reviewer: user_20261215`) with decision timestamps and philological notes.
- **Sungbum hidden duplicate stream removal (`54` streams, `5,528` segments across `7` works)**:
  - Removed duplicate streams from `S00347E` (`306 → 160`), `S05301E` (`860 → 777`), `S05392L` (`7,707 → 3,854`), `S05977E` (`5,524 → 4,224`), `S05977M` (`2,622 → 2,586`), `S06363E` (`511 → 479`), and `S06380E` (`549 → 471`), preserving primary streams (`0` empty works).
  - Logged all `54` excluded streams in `catalog/left_out.tsv` and updated `catalog/works.tsv`, `reports/verification_report.json`, `reports/paratext_extracted.jsonl.gz`, and `reports/source_gaps.jsonl.gz` to exact reconciled total **1,570,757** segments across **5,562** works.
- **`tei/` & release assets**: regenerated and validated TEI-XML P5 for all **937** modified works (`5,562 / 5,562` valid, **0** XML errors) and attached updated flat tabular mirrors (`kangyur_segments.tsv.gz`, `tengyur_segments.tsv.gz`, `sungbum_segments.tsv.gz`) to the `2026-12-17` GitHub Release.

## 2026-12-10 (scholarly clean layer, paratext separation, TEI-XML P5 and Derge locators)

Adds Derge volume/folio/line locators (`derge`, `catalog/derge_volumes.tsv`), a non-destructive scholarly clean
canonical text layer with 100% lossless standoff paratext separation (`tibetan_unicode_clean`, `clean_status`,
`paratext_standoff`), valid TEI-XML P5 encodings for all 5,562 works (`tei/`), and an independent stratified
200-segment gold evaluation (`DATASHEET.md`, `reports/gold_eval_200.json`). The diplomatic layers (`acip_original`,
`tibetan_unicode`, `tibetan_unicode_corrected`), `apparatus/` and `crosswalk/` are unchanged.
Archived on Zenodo: [10.5281/zenodo.25038864](https://doi.org/10.5281/zenodo.25038864).

- `text/`: new fields `tibetan_unicode_clean` (present on the 12,287 cleaned/annotated segments; `null` where the
  diplomatic baseline is already clean), `clean_status` (`unchanged` / `cleaned` / `flagged_unresolved`), and
  `paratext_standoff` (exact offset/substring records for every separated paratext span, source gap, editorial
  normalization, and ACIP conversion fix). Applying `paratext_standoff` to `COALESCE(tibetan_unicode_corrected,
  tibetan_unicode)` reproduces `tibetan_unicode_clean` byte-for-byte with **0 round-trip failures** across all
  1,575,713 segments.
- **Paratext separation & ACIP residue cleanup (12,287 segments across Kangyur 136, Tengyur 965, Sungbum 11,186)**:
  - Woodblock portrait captions (`woodblock_plate_caption`): 26 spans separated via Stage 0 ↔ Stage 6 cross-mapping,
    LLM span disambiguation, and philological audit (Lhasa Kangyur `KL00001E`, `KL00008E`, `KL00119E`, `KL00360` and
    Sungbum `S05587`, `S12170E`, `S12190E`, `S12215E`, `S19085E`).
  - Modern TBRC / Beijing print scan metadata (`modern_editorial_metadata`): 19 segments separated.
  - Mid-sentence folio ornaments & WordPerfect/ACIP header control codes (`folio_ornament` 1,697,
    `folio_control_artifact` 1,683, `folio_header` 57, `cover_title` 163, `encoding_control_artifact` 6): `H༄༅`
    residue reduced to **0**.
  - Residual ACIP/Latin conversion bugs (`acip_unicode_fix`, 2,188 fixes including `རVཨ→རྭ`, unconverted `E`/`O`/`OM`,
    `AA'O→ཨའོ`, Sanskrit visargas/diphthongs): residual Latin reduced from 2,962 segments to **1**.
  - Uncertain/illegible markers (`?` 6,988, `{྾}`/`{?}` 189, encoding garbage 44) moved to standoff `source_gaps`
    (`<unclear>` / `<gap>` in TEI); stray `pyewts` slash-paired `༼...༽` brackets safely unwrapped (1,061) or tagged
    as marginal outline markers (3,060) with zero canonical text loss.
- **Layer E polish pass (1,571 segments across 263 files; 0 round-trip failures across all 1,576,285 segments matching `catalog/works.tsv`)**:
  - Recovered **18** blank Sungbum segments (`S00120M`, `S00168E`, `S00507E`) that held full canonical ACIP text; separated 1 slipped 1989 modern publisher colophon (`SP06954:s000007774`).
  - Resolved **1,085** residual ACIP Sanskrit `+` subjoined stacks (`ར+ཡ→རྱ` etc.), **3** verified Sanskrit `ཀྴ→ཀྵ` (`པླཀྴ`, `ཀྴེཏྲ`, `ཡཀྴ`; preserving *Pakshi*/*Bakshi*/*Trakshad*), **16** residual `?` markers, **3,443** stray/numbered `༼/༽` brackets, and **91** verifiable ACIP Latin `E/O/H/EH/OH/V` residues (`flagged_unresolved` reduced from **440 → 45**: Kangyur 0, Tengyur 5, Sungbum 40).
  - Added explicit `render_role` on all **183** empty-after-clean segments (`cover_title` 157, `metadata_skip` 14, `punctuation_only` 11, `plate_caption` 1) and reconciled the 572-segment Sungbum count (`S00049L`, `S05275M`, `S06814I`) so `text/`, `catalog/works.tsv`, and `reports/verification_report.json` match 100% (`1,576,285`).
- `tei/` (new): valid **TEI-XML P5** files (`tei/<collection>/<work>.xml.gz`) for all **5,562 works**
  (`5,562 / 5,562` verified well-formed, **0 XML errors**), encoding woodblock captions in `<figure><figDesc>`,
  folio ornaments in `<fw>`, gaps/uncertain readings in `<gap>`/`<unclear>`, ACIP pages in `<pb>`, and Derge
  locators in `<milestone>`.
- `reports/` & `DATASHEET.md` & `codemeta.json` (new): machine-readable indexes of all extracted paratext
  (`reports/paratext_extracted.jsonl.gz`) and source gaps (`reports/source_gaps.jsonl.gz`), automated verification
  report (`reports/verification_report.json`), and stratified 200-segment gold evaluation (`reports/gold_eval_200.json`,
  `seed=20261210`): Round 1 blind pre-hardening Precision 0.920 / Recall 0.989 / F1 0.953 / Canonical Integrity 0.960;
  Round 2 post-hardening re-verification Precision **0.990** / Recall **0.990** / F1 **0.990** / Canonical Integrity
  **0.995**.
- `text/` field `derge` and `catalog/derge_volumes.tsv` (from unreleased branch `derge-lines`): Derge volume, folio
  and line locators for Kangyur (97.4%) and Tengyur (99.1%) from Esukhia Derge syllable alignment (citation locators
  only; no Esukhia witness text redistributed), plus 316 Derge volume listings.
- Release assets: flat tabular mirrors (`kangyur_segments.tsv.gz`, `tengyur_segments.tsv.gz`,
  `sungbum_segments.tsv.gz`) attached to the GitHub Release for direct Pandas/DuckDB/Parquet ingestion.

## 2026-11-17 (segments, plain conversion, pages)

The text is cut into new segments, the plain conversion takes the fixes of the older converter run, nearly all
witness corrections left unapplied in 2026-11-14 now apply, and each segment gives the pages of the input it spans
(see *Segments*, *From the 2026-11-14 release* and *The plain conversion* in the README). The ACIP text is unchanged.
Archived on Zenodo: [10.5281/zenodo.24294566](https://doi.org/10.5281/zenodo.24294566).

- `text/`: 848,576 segments that followed the page blocks of the ACIP input become 1,576,285 segments cut at
  headings, stanzas, mantra runs, speech turns and sentence ends; 2,996 boundaries had to be forced
  (`boundary_status` `review_required`). New fields `block_type`, `boundary_status` and `children` (sentences, verse
  lines, mantra phrases).
- New SIDs: each work continues after its last old SID; no old SID is given to other text.
- `crosswalk/` (new): every old SID and character range, with the new segments that hold it.
- `apparatus/`: all 1,825,583 entries anchored on the new segments (`sid`, `span_start`, `span_end`, `base_sha256`;
  `end_sid` for 1,710 spans that run on into a later segment); `old_sid` keeps the SID of 2026-11-14.
- `tibetan_unicode`: converted again from the same input; taken are the long vowel as U+0F71 instead of U+0FB0
  (14,297 places), retroflex letters the older run dropped (2,780), the wa-zur apostrophe of rule `P03` and Latin
  leftovers; everything else keeps the published reading. Apparatus offsets on the Unicode text are moved with it.
- `tibetan_unicode_corrected`: built from the accepted entries alone, clause by clause, instead of converting whole
  segments again. Seventeen accepted normalizations and eleven removals that run over a new boundary are split between
  the two segments.
- 1,631 of the 1,635 accepted Derge-witness entries that 2026-11-14 left unapplied now apply (19 were already given by
  a rule correction): their lemma, from the syllable alignment, lacks the base's shads and spaces, so the reading's
  changes are made on the base and its punctuation is kept. Most are Sanskrit stacks the converter left as `+`
  (ར+ཡ → རྱ); `+` in the reading text goes from 4,070 to 2,571. 4 stay unapplied: they would remove a shad.
- New rule `W05` (`apparatus/rules.tsv`): ACIP `KSH` in a Sanskrit word is kṣa, `Ksh` (ཀྵ, not ཀྴ); 356 accepted
  entries. *Pakshi*/*Bakshi* and *Trakshad* keep ka over sha. ཀྴ in the reading text: 514 → 138.
- Rule `W01` (stray lowercase upper-cased) had also upper-cased the Sanskrit lowercase of retroflex letters and the
  anusvara: 21 entries keep the `sh` of kṣa (`AAKshI`, not `AAKSHI`), 40 keep the lowercase the corpus clearly
  attests (`H'Um`, not `H'UM`), and 9 are `rejected` where a Derge-witness entry corrects the same word. The old
  reading or status is in each entry's `note`.
- 14,444 segments read differently from 2026-11-14, all of them in the kinds above, spaces and tshegs (823) and a few
  modern dates the cleaned input leaves out.
- `text/`: new field `pages`, the page markers of the ACIP input (`@2B`) each segment spans, with the offsets in
  `acip_original` and `tibetan_unicode` where each page begins: 350,960 page breaks; the page is unknown in 5,868
  segments, all but 10 in the Sungbum.
- Checked against 2026-11-14: the same 5,562 works and the same ACIP text in order; the same apparatus entries
  besides the `W05` entries and the 70 revised `W01` entries; every old SID in the crosswalk. Page breaks checked
  against the ACIP files in 40 random streams (1,700 breaks).
- `catalog/works.tsv`: the columns `sids` and `corrected_sids` are now `segments` and `corrected_segments`.

## 2026-11-14 (known issue)

- `README.md`: known issue on segment boundaries. Segments follow the page blocks of the ACIP input, not sentences;
  a re-segmentation, with a table from the current SIDs to the new segments, is in preparation. Data unchanged.

## 2026-11-14 (public release)

- The repository is public, with the edition as one commit; the earlier history is not published.
- `CITATION.cff` and `.zenodo.json` added: author Yoon, Insang (Dhammareader, ORCID 0009-0003-5325-5875). Releases
  are archived on Zenodo with a DOI: 10.5281/zenodo.24213725 for all releases, 10.5281/zenodo.24213726 for the
  release of 2026-11-14.
- `README.md`: Sungbum counts brought up to date (1,613 works; 145 left out for copyright).

## 2026-11-14 (modern works left out)

- 17 Sungbum works of authors who died in 1955 or later, and of modern compilers, left out for copyright: they had
  escaped the modern-author list and were found by author dates, ACIP file-name dates and modern title pages (works
  of Khri byang rin po che, Rta mgrin rab brtan, Bka' chen Blo bzang bzod pa, Tre hor Rdo rje bkra shis, Ldan ma Blo
  bzang rdo rje; Shakabpa's political history; the 1992 *Gangs can mkhas grub rim byon ming mdzod*). Their text and
  apparatus files are removed and they are listed in `catalog/left_out.tsv`; `catalog/titles.tsv` now has 5,562
  works.
- `NOTICE.md`: the ACIP public-domain dedication covers the Sungbum download as well; it does not waive the authors'
  own copyright, which is why modern works are left out.

## 2026-11-10 (authors and titles)

- `catalog/persons.tsv`: Tengyur authors are now the rKTs standard attribution where rKTs gives one (2,421 rows), else
  the colophon name. The Derge catalogue had taken the colophon's last name as the author, which for D3824
  (Mūlamadhyamakakārikā) and D3829 is the buddha Nāgārjuna is to become; D3829, held anonymous by rKTs, now has no
  author. New column `colophon_name`; the column `name_wylie` is now `name`, since standard names are in IAST.
- `catalog/titles.tsv`: S0466I has its title from the text's title line (its file name held none), and KL00504 the ACIP
  title instead of a shortened Wylie one.
- Sungbum author P297 named (rgyal mkhan po grags pa rgyal mtshan, BDRC P297).
- R00003E (*Shes bya'i gter mdzod*, 3 volumes) left out for copyright: a compilation of biographies by Mi rigs dpe
  mdzod khang (BDRC W19837), a 1980s publication. Its text and apparatus files are removed and it is listed in
  `catalog/left_out.tsv`; `catalog/titles.tsv` now has 5,579 works.

## 2026-11-10 (person names)

- `catalog/persons.tsv`: Korean readings of Kangyur and Tengyur names corrected (2,581 of 3,657 distinct rKTs names).
  Indian names written without Sanskrit marks had been split and read as Tibetan (까마 라 실라 → 까말라실라); titles,
  places and clan names are now written apart from the name. Malformed BDRC ids removed (63 `#`; 9 double ids keep the
  first).
- `catalog/titles.tsv`: 16 Korean title readings corrected (*ng* inside Sanskrit words: 간가이 → 강가이), and the
  Sanskrit title "n.a." of one work dropped.

## 2026-11-09 (titles and persons)

New catalogue files; text and apparatus are unchanged.

- `catalog/titles.tsv`: 5,580 works and 264 texts of the ACIP catch-all files (`part_of`), with the titles the reading
  site publishes. Works: Tibetan script title 5,544, Sanskrit title 3,869, Korean reading of the Tibetan title 5,544
  and of the Sanskrit title 3,869; Chinese title source: established 124, parallel 178, coined 5,278.
- `catalog/persons.tsv`: 8,145 rows (authors, translators, revisors).
- Data from 20th-century publications kept apart in `catalog/sources/`: `lancaster1979/chinese_parallels.tsv` (703
  rows), `kabc/koryo_titles.tsv` (552 titles). `titles.tsv` gives rKTs translated-from-Chinese links
  (`translated_from_chinese_taisho`).
- `catalog/sources/otani1930/chinese_parallels.tsv`: 256 Kangyur parallels from the Otani concordance (title_match
  221, part_of_taisho 7, taisho_title_differs 21, no_taisho 7), in its own commit.

## 2026-11-06 (Sungbum)

Sungbum added: 1,631 works, 293,271 segments; 127 works left out for copyright.

- Corrected segments: 23,683 (text changed in 2,043). Rebuild hash
  `f6ad5bd415baf6803a5418b9b6f43d5db7a7f59ba4ca608ce99fe335f66af9cc`.
- Converter fix P03: 1,899 places in 1,500 segments.
- Kangyur and Tengyur files are unchanged.

## 2026-11-06

First data release: Kangyur (Lhasa, ACIP) and Tengyur (Derge, ACIP) corrected text and apparatus.

- Corrected segments: Kangyur 18,413 (text changed in 16,646), Tengyur 74,524 (text changed in 59,569).
- Rebuild hashes: Kangyur `d37473054d9d048c8f7411ccd80ef46fcf7e939d15081fb5748c58727d440915`,
  Tengyur `3cddf959c07b5f84d2bac7519f71b5c477de58f49d6c71523acb256ce75ddeb3`.
- Converter fix P03 (wa-zur + apostrophe): Kangyur 607 places in 504 segments, Tengyur 949 in 788.
