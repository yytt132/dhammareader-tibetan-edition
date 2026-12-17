# Dhammareader Tibetan Canon Edition

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24213725.svg)](https://doi.org/10.5281/zenodo.24213725)

A corrected Unicode edition of the ACIP Tibetan Kangyur (Lhasa edition), Tengyur (Derge edition) and Sungbum, with an
apparatus that records every correction, its type, its evidence and what is still unresolved.
Reading site: [dhammareader.com](https://dhammareader.com). 한국어 요약은 아래에 있다.
Release announcement: [English](ANNOUNCEMENT.md) · [한국어](ANNOUNCEMENT.ko.md).

## What is here

| Path | Content |
|---|---|
| `text/<collection>/<work>.jsonl.gz` | One line per segment (SID), in reading order: `block_type`, `boundary_status`, `acip_original`, `tibetan_unicode` (plain conversion), `tibetan_unicode_corrected` (only where a correction applies), `tibetan_unicode_clean` / `clean_status` / `paratext_standoff` (scholarly clean layer separating woodblock plate captions, folio control artifacts, TBRC scan metadata, and residual ACIP bugs with 100% round-trip traceability), `pages` (the folios of the input it spans), `derge` (the Derge volume, folio and line it spans), `children` (its sentences, verse lines or mantra phrases), `toh` (see *Segments*) |
| `apparatus/<collection>/<work>.jsonl.gz` | Apparatus entries: span in the ACIP original or the Unicode text of a segment (`sid`; `end_sid` where a span runs on into a later segment), lemma, reading, type, action, rule, confidence, status (`accepted` / `proposed` / `rejected` / `unresolved`), evidence (witness and folio.line), and `old_sid`, the entry's SID in the 2026-11-14 release |
| `crosswalk/<collection>/<work>.tsv.gz` | From the SIDs of the 2026-11-14 release to the segments of this release: for every old SID, the part of its text that each new segment holds, as offsets in the ACIP and in the Unicode text on both sides |
| `apparatus/rules.tsv` | Rule table for the rule-based corrections (approved 2026-11-03) |
| `catalog/works.tsv` | Work list with ACIP id, Toh number and mapping status, counts |
| `catalog/parts.tsv` | Toh mapping of the texts gathered in the ACIP catch-all `unknown` files |
| `catalog/derge_volumes.tsv` | The Derge volumes `derge` numbers: section and volume letter, in Tibetan script and Wylie, and the Esukhia file |
| `catalog/left_out.tsv` | Parts left out: exact duplicate files, chapter files that repeat a volume, texts without a Derge counterpart, Sungbum works under copyright |
| `catalog/titles.tsv` | Titles of every work and of every text in the ACIP catch-all files (`part_of`): ACIP, Wylie, Tibetan script, rKTs standard Tibetan, Sanskrit, Chinese, Korean, and Korean readings of the Tibetan and Sanskrit titles (see *Titles and persons*) |
| `catalog/persons.tsv` | Authors, translators and revisors per work: name, Korean reading, BDRC person id, source, colophon name |
| `catalog/sources/<source>/` | Data taken from 20th-century or later publications, one folder per source (see *Sources kept apart*): `lancaster1979/chinese_parallels.tsv` (Koryŏ and Taishō parallels), `kabc/koryo_titles.tsv` (Koryŏ titles), `otani1930/chinese_parallels.tsv` (Kangyur parallels from the Otani concordance) |
| `tei/<collection>/<work>.xml.gz` | Valid **TEI-XML P5** for all 5,562 works (`<figure><figDesc>`, `<fw>`, `<note>`, `<gap>`, `<unclear>`, `<pb>`, `<milestone>`) |
| `reports/` | Extracted paratext index (`paratext_extracted.jsonl.gz`), source gaps (`source_gaps.jsonl.gz`), stratified 200-segment gold evaluation (`gold_eval_200.json`), and automated verification report (`verification_report.json`) |
| `DATASHEET.md`, `codemeta.json` | Dataset documentation, 200-segment gold evaluation Precision/Recall/F1, and CodeMeta 2.0 metadata |
| `CHANGELOG.md` | Releases |

Collections: Kangyur 565 works (Lhasa), Tengyur 3,384 works (Derge), Sungbum 1,613 works. 145 Sungbum works are
left out for copyright: works of authors who died in 1955 or later, modern compilations, and the *Bod rgya tshig mdzod
chen mo* (1985).
Korean translations are not part of this repository.

## Segments

A segment is cut on what the text says, not on the layout of the input: a work, or one source file of it, is read as
one string, with line breaks and blank lines as spaces.

- Titles (Sanskrit and Tibetan), the translator's homage, *bam po* headings (with the running title before them),
  chapter-end titles and colophons are segments of their own.
- Verse: four or more lines of the same syllable count that end in a double shad. Four lines make a stanza, and a
  stanza is one segment.
- A run of mantra or dhāraṇī is one segment.
- Prose: a new segment begins at a speech turn (… *gsol pa*, … *bka' stsal pa*) and at a discourse transition
  (*de nas* …). Inside, sentences are joined until the segment is about 300 Tibetan characters long, and it closes at
  the next sentence end: a final particle that agrees with the verb (*yod do*, *yin no*, *'gyur ro*, *pa'o*) or a
  question particle (*snyam mam*). A segment longer than about 800 characters may close at a clause that ends in a
  verb, and one longer than about 1,500 at any shad.

`block_type` names what a segment is (`prose_block`, `verse_stanza`, `mantra_dharani`, `sanskrit_title`,
`tibetan_title`, `homage`, `chapter_title`, `title`, `colophon`). `boundary_status` says how sure its end is:
`rule_confident` for headings and titles, `provisional` for sentence and stanza ends, `review_required` where a long
stretch with no sentence end was cut at a shad or, with no shad at all, between syllables (2,996 segments).

`children` are the sentences of a prose segment, the lines of a stanza and the phrases of a mantra. `start` and `end`
are offsets into `acip_original`; `unicode_start` and `unicode_end` are offsets into `tibetan_unicode`, `null` where
the shads of the two texts do not line up.

`pages` locates a segment in its source: the page in effect where the segment begins (`start` 0) and every page that
begins inside it, as `{"page": "2B", "start": 412, "unicode_start": 380}`, with `start` an offset into
`acip_original` and `unicode_start` one into `tibetan_unicode`. The labels are the page markers of the ACIP input,
taken as ACIP gives them: nearly all are folio and side (`@2B`: folio 2, side B), a few Sungbum files number pages
(`12`) or use labels of their own (`III-01`). In the Tengyur they agree with the Derge witness (see `derge`); the others
have not been checked against the printed editions here. `page` is `null` for text before the first marker of a file
and where a file numbers its pages twice over (5,868 segments, all but 10 in the Sungbum).

`derge` places a segment in the Derge edition, by the syllable alignment with the Esukhia Derge Kangyur and Tengyur
(see *How the edition is made*, step 4, run again on the new segments): the Derge line in effect where the segment
begins (`unicode_start` 0) and every line that begins inside it, as
`{"edition": "tengyur", "volume": 96, "page": "1b", "line": 3, "unicode_start": 212, "exact": true}`, with
`unicode_start` an offset into `tibetan_unicode`. `volume` is the number of the Esukhia witness volume;
`catalog/derge_volumes.tsv` gives its section and volume letter (96: *dbu ma*, *tsa*), so that this line is cited as
D 96 (*dbu ma*, *tsa*) 1b3, or by Toh number and folio. `exact` is `false` where the line begins in a stretch that reads
differently in the witness: the place is then the one at the same share of that stretch and may be some syllables off.
Volume, page and line are `null` from where the alignment loses the witness.

- Tengyur: the input is the Derge edition itself, so these are the lines of its own folios. Of the 120,360 ACIP page
  breaks, 120,017 fall exactly where line 1 of that Derge page begins, and 99 within 40 characters of it. 99.1% of the
  segments have a Derge line (98.0% of the lines exact).
- Kangyur: the input is the Lhasa edition. `derge` gives where the same text stands in the Derge Kangyur, for citing
  by Toh number and Derge folio; the folios of the Lhasa text itself are `pages`. 97.4% of the segments have a Derge
  line (93.7% exact); 5,380 lines are `null` where the two editions part.
- Sungbum, which has no witness, and works without a Toh number: `derge` is `null`.

### From the 2026-11-14 release

The segments of the 2026-11-14 release followed the page blocks of the ACIP input (the blank lines between groups of
lines). A third of them ended inside a phrase, and some ran to 110,000 characters. They are replaced here. Read in
order, the new segments of a work give exactly the ACIP text of the old ones, and every apparatus entry is kept,
anchored on the segment that now holds its span. The Unicode text changes only where the older converter was wrong
(see *The plain conversion*).

Old SIDs are not given to other text: the new segments of a work are numbered on from its last old SID (TD03824 had
`s000000001`–`s000000210`; its new segments begin at `s000000211`). `crosswalk/` follows any old SID and character
range into the new segments, and the 2026-11-14 release stays on Zenodo
([10.5281/zenodo.24213726](https://doi.org/10.5281/zenodo.24213726)). The reading site shows the new segments, with
the Korean translations moved onto them; a link to an old SID opens the segment that now holds its text.

### The plain conversion

`tibetan_unicode` of the 2026-11-14 release came from an older run of the converter. Here it is converted again from
the same input (the cleaned conversion input where there is one), and only the changes that fix the older run are
taken:

- the long vowel written as the subjoined a-chung (U+0FB0) instead of the vowel sign (U+0F71), so that the same word
  was spelt two ways (ཝྰ་ར་ཎཱ་སི / ཝཱ་ར་ཎཱ་སི): 14,297 places;
- a retroflex letter dropped before wa-zur and the long vowel: 2,780 places (`KHA tV'Am`, *khaṭvāṅga*, now
  ཁ་ཊྭཱཾ, not ཁ་ཝྰཾ);
- wa-zur followed by an apostrophe (rule `P03`: གྲྭའི, not གྲྭཱི) and Latin letters left in the text (ཝའོ, not ཝO).

Where today's converter would bring in a Latin mark or read otherwise (the apostrophe after the letter wa:
`WA'A RA n'A SI` is wā, so ཝཱ stays; brackets; spaces), the published reading is kept.

The corrected text is now built from the accepted entries alone: a rule correction converts again only the clause it
is in, and a witness correction changes only its span. The 2026-11-14 build converted whole segments again, which
also changed places that have no entry; such places now read as the plain conversion and the entries say. Entries
made on the older conversion where the new one already gives their reading change nothing.

Of the 1,635 accepted Derge-witness entries that the 2026-11-14 build left unapplied, 1,631 now apply (19 of them
were already given by a rule correction). The syllable alignment writes a lemma without the base's shads and spaces,
so the lemma did not match the text at its span (པདམའོ་ཀུན་དུ for པདམའོ། །ཀུན་དུ). The reading's changes are now
made on the base, which keeps its own punctuation; a change that would remove a shad is not made. Most of these
entries are Sanskrit stacks the converter could not build and left as `+` (`R+YA`: ར+ཡ, now རྱ, as the witness
reads); the `+` marks in the reading text go from 4,070 to 2,571.

kṣa is ACIP `Ksh`, ka over the retroflex sha (ཀྵ). Where the input has `KSH` in a Sanskrit word, ka over sha (ཀྴ:
རཀྴ for རཀྵ, ལཀྴྨཱི for ལཀྵྨཱི), rule `W05` (2026-11-16) writes it kṣa in the corrected text, one apparatus entry
per word (356 entries); the plain conversion keeps ཀྴ as the input has it. The same words have ཀྵ far more often
(རཀྵ 1,861 times, རཀྴ 83), and the Derge witness reads ཀྵ where the two were aligned, though it too writes ཀྴ in some
places, so this is a normalization of Sanskrit spelling. Words that are not Sanskrit keep ka over sha, as Tibetan
writes them: the title *Pakshi* or *Bakshi* (Mongolian *baqši*: ཀརྨ་པཀྴི) and the protector *Trakshad* (ཏྲཀྴད).
They are nearly all of the 138 places where ཀྴ is left.

Rule `W01` upper-cases stray lowercase letters (`PAs` → `PAS`), but in a Sanskrit word it had also upper-cased the
lowercase that ACIP uses for retroflex letters and the anusvara. 21 entries had turned the `sh` of kṣa into sha
(`AAkshI` → `AAKSHI`); they now read `AAKshI`. 40 more keep the lowercase where the corpus clearly attests that
spelling and the conversion changes in nothing else (`H'um` now `H'Um`, ཧཱུཾ, which occurs 81,543 times, not `H'UM`,
94; `PUshpE` now `PUshPE`, པུཥྤེ). In 9, where a Derge-witness entry corrects the same word (`KArnA`: the witness
reads ཀརྞ, `W01` had given ཀརྣ), the `W01` entry is now `rejected` and the witness entry applies. Each revised
entry keeps its old reading or status in `note`.

In all, 14,444 segments read differently from 2026-11-14: the converter fixes above, these entries, 823 spaces and
tshegs, and a few modern dates in brackets that the cleaned input leaves out and the whole-segment conversion had put
back.

### Clean canonical layer, paratext separation, and TEI-XML P5 (2026-12-10)

Building non-destructively on the diplomatic baseline (`COALESCE(tibetan_unicode_corrected, tibetan_unicode)`), the
2026-12-10 release adds a scholarly clean canonical text layer and valid TEI-XML P5 encodings across all 5,562
public-domain works (Kangyur 565, Tengyur 3,384, Sungbum 1,613):

- **`tibetan_unicode_clean`, `clean_status`, `paratext_standoff`** (`text/`): present on all 12,287 segments where
  paratext, source gaps, or unconverted ACIP residue were separated or fixed (`null` / `unchanged` elsewhere, matching
  the convention of `tibetan_unicode_corrected`). Applying `paratext_standoff` to the diplomatic baseline reproduces
  `tibetan_unicode_clean` byte-for-byte (**0 round-trip failures** across 1,575,713 segments).
  - Woodblock portrait captions (`woodblock_plate_caption`): 26 spans separated across Lhasa Kangyur (`KL00001E`,
    `KL00008E`, `KL00119E`, `KL00360`) and Sungbum (`S05587`, `S12170E`, `S12190E`, `S12215E`, `S19085E`).
  - Modern TBRC / Beijing print scan metadata (`modern_editorial_metadata`): 19 segments separated.
  - Inline folio ornaments and WordPerfect/ACIP control artifacts (`folio_ornament` 1,697, `folio_control_artifact`
    1,683, `folio_header` 57, `cover_title` 163): `H༄༅` residue reduced to **0**.
  - Unconverted ACIP/Latin residue (`acip_unicode_fix`, 2,188 fixes): residual Latin reduced from 2,962 segments to **1**.
  - Uncertain/illegible markers (`?` 6,988, `{྾}`/`{?}` 189) moved to standoff `source_gaps`; stray `pyewts`
    slash-paired `༼...༽` brackets safely unwrapped (1,061) or tagged as marginal outline markers (3,060) with zero
    canonical text loss.
- **`tei/<collection>/<work>.xml.gz`**: valid **TEI-XML P5** for all 5,562 works (`5,562 / 5,562` verified
  well-formed, **0 XML errors**), encoding woodblock captions in `<figure><figDesc>`, folio markers in `<fw>`,
  gaps/uncertain readings in `<gap>`/`<unclear>`, ACIP folios in `<pb>`, and Derge locators in `<milestone>`.
- **`reports/`, `DATASHEET.md`, `codemeta.json`**: complete machine-readable indexes (`paratext_extracted.jsonl.gz`,
  `source_gaps.jsonl.gz`), automated verification report (`verification_report.json`), and stratified 200-segment gold
  evaluation (`gold_eval_200.json`). Flat tabular mirrors (`*_segments.tsv.gz`) are attached as GitHub Release assets.

```python
import gzip, json
with gzip.open("text/kangyur/KL00119E.jsonl.gz", "rt", encoding="utf-8") as f:
    for line in f:
        r = json.loads(line)
        clean = r["tibetan_unicode_clean"] or r["tibetan_unicode_corrected"] or r["tibetan_unicode"]
```

### Layer F witness-verified errata and Sungbum deduplication (2026-12-17)

Building non-destructively on the 2026-12-10 clean layer, the `2026-12-17` release adds:

- **Derge-verified tsheg and orthographic errata (`Layer F`, `3,072` segments / `3,223` standoff edits across 937 works)**:
  - **2,465** critical apparatus entries (`2,463` high-risk `A11_tsheg_position_differs` syllable-boundary errata across Kangyur and Tengyur, plus `2` `TD04019` `A08` orthographic entries) promoted to `accepted` (`reviewer: user_20261215`) in `apparatus/` across 678 files and reflected in `tibetan_unicode_clean` with reversible standoff records (`stage: layer_f_witness_errata_20261215`).
  - **571** Sungbum segments corrected for morphological missing-tsheg (`43` segments) and orthographic `རྣམ་བར་→རྣམ་པར་` / `དོན་དམ་བར་→དོན་དམ་པར་` (`528` segments).
- **Sungbum hidden duplicate stream removal (`54` streams, `5,528` segments across 7 works)**: `S00347E`, `S05301E`, `S05392L`, `S05977E`, `S05977M`, `S06363E`, and `S06380E` deduplicated and logged in `catalog/left_out.tsv`. Reconciled corpus total: **5,562 works · 1,570,757 segments** (**0** round-trip failures, **0** TEI-XML P5 errors, **0** Korean text).

## Known issues

- 4 accepted entries are not applied: their reading would remove a shad of the base.
- `W01` readings were revised only where the evidence is clear; some may still have lost a Sanskrit lowercase letter
  (`KHAnda` reads `KHANDA`, ཁནྡ, since the retroflex spelling does not convert cleanly).
- About 25,500 Latin letters and marks are left in 13,179 segments of the reading text: `?` of uncertain-reading
  marks, `.` in numbers, `+` where the converter could not build a stack (2,571), and `&`, `~`, `H`, `O`, `E` from
  the ACIP input.

## Quick start

Each `.jsonl.gz` file is gzip-compressed JSON Lines: one JSON object per line. In `text/` a line is one segment (SID)
of the work; in `apparatus/` a line is one apparatus entry. Without programming, unpack a file (7-Zip, Bandizip,
`gunzip`) and open the `.jsonl` in a text editor; open the `catalog/*.tsv` files in a spreadsheet as UTF-8,
tab-separated.

Find a work in `catalog/titles.tsv` (Toh number, Tibetan, Sanskrit, Chinese or Korean title) or `catalog/works.tsv`.
Its `work_id` `tibetan:tengyur:TD03824` (*Mūlamadhyamakakārikā*, D3824) names the files
`text/tengyur/TD03824.jsonl.gz` and `apparatus/tengyur/TD03824.jsonl.gz`.

The corrected text, segment by segment (Python 3, standard library only):

```python
import gzip, json

with gzip.open('text/tengyur/TD03824.jsonl.gz', 'rt', encoding='utf-8') as f:
    for line in f:
        seg = json.loads(line)
        text = seg['tibetan_unicode_corrected']
        print(seg['sid'], seg['tibetan_unicode'] if text is None else text)
```

`tibetan_unicode_corrected` is `null` where no accepted correction applies; the segment then reads as
`tibetan_unicode`. It is an empty string where the corrections remove the whole segment (a note moved out of the
text, for example), so test it against `null`, not for being empty. `acip_original` is the ACIP romanized text as
published.

The verses of the same work, stanza by stanza and line by line:

```python
with gzip.open('text/tengyur/TD03824.jsonl.gz', 'rt', encoding='utf-8') as f:
    for line in f:
        seg = json.loads(line)
        if seg['block_type'] == 'verse_stanza':
            for c in seg['children']:
                print(seg['sid'], c['id'], seg['tibetan_unicode'][c['unicode_start']:c['unicode_end']])
```

The folios each segment spans, for citing the text by page:

```python
with gzip.open('text/tengyur/TD03824.jsonl.gz', 'rt', encoding='utf-8') as f:
    for line in f:
        seg = json.loads(line)
        print(seg['sid'], ' '.join(p['page'] or '?' for p in seg['pages'] or []))
```

The Derge volume, folio and line where each segment begins, with the volume's section and letter:

```python
import csv

with open('catalog/derge_volumes.tsv', encoding='utf-8') as f:
    vols = {(r['edition'], int(r['volume'])): r for r in csv.DictReader(f, delimiter='\t')}
with gzip.open('text/tengyur/TD03824.jsonl.gz', 'rt', encoding='utf-8') as f:
    for line in f:
        seg = json.loads(line)
        d = (seg['derge'] or [None])[0]
        if d and d['volume'] is not None:
            v = vols[(d['edition'], d['volume'])]
            print(seg['sid'], f"D {d['volume']} ({v['section_wylie']}, {v['volume_letter_wylie']}) "
                              f"{d['page']}{d['line']}", '' if d['exact'] else '(approximate)')
```

Where an SID of the 2026-11-14 release went:

```python
with gzip.open('crosswalk/tengyur/TD03824.tsv.gz', 'rt', encoding='utf-8') as f:
    for row in csv.DictReader(f, delimiter='\t'):
        if row['old_sid'] == 'tibetan:tengyur:TD03824:s000000001':
            print(row['new_sid'], row['old_start'], row['old_end'])
```

The accepted corrections of the same work, with their evidence:

```python
with gzip.open('apparatus/tengyur/TD03824.jsonl.gz', 'rt', encoding='utf-8') as f:
    for line in f:
        entry = json.loads(line)
        if entry['status'] == 'accepted' and entry['action'] == 'correct':
            print(entry['sid'], entry['lemma'], '->', entry['reading'], entry['rule_id'],
                  [e['locator'] for e in entry['evidence']])
```

Only `accepted` entries are applied to the corrected text. `proposed` entries are recorded but not applied: among them
the variants (`type` `V`), such as the Lhasa–Derge differences in the Kangyur. `action` says what an entry does: for
example `correct` replaces the lemma with the reading, `keep_ours` keeps our reading and records the witness's, and
`keep_tagged` leaves the text as it is and tags it (Sanskrit transliteration). `span_start` and `span_end` are character offsets (Python
string indices) into the segment's base text, named by `base_form` (`tibetan_unicode`, or `romanized_original` for
`acip_original`) and fixed by `base_sha256`. `lemma` is normally the text at that span; it is `null` for an insertion,
and for an alignment variant it gives the syllables as aligned, without punctuation.

## How the edition is made

1. **Source.** The Asian Legacy Library (ACIP) romanized texts, dedicated to the public domain
   ([downloads page](https://asianlegacylibrary.org/library/downloads/)). Archive SHA-256:
   `KANGYUR.zip` `14c06e3a…2fbc9ce1`, `TENGYUR.zip` `9b473331…4d441d37`, `SUNGBUM.zip` `68e0aefd…9a411716`.
2. **Conversion.** ACIP → EWTS → Unicode with pyewts 0.2.0 and a round-trip check. We fixed one converter bug:
   wa-zur followed by an apostrophe and a vowel was read as a long vowel (`RVA'I` → རྭཱི instead of རྭའི,
   without a warning). Affected segments are converted again (rule `P03_converter_wazur_apostrophe`). Since the
   re-segmentation, the plain conversion takes the fixes of the older run everywhere (see *The plain conversion*).
3. **Rule corrections.** Editor notes, bibliographic intrusions, folio markers, uncertain-reading marks,
   lowercase Wylie and punctuation, by the rules in `apparatus/rules.tsv`. Sanskrit transliteration is tagged, not changed.
4. **Witness alignment.** Syllable alignment with the Esukhia Derge Kangyur (commit `a582cf4`) and Tengyur
   (commit `1746531`), anchored on unique 6-syllable sequences. Tengyur: 98.65% of 49.4 million syllables aligned.
   Our Kangyur is the Lhasa edition, so where both readings are valid syllables the difference is recorded as an
   edition variant (`V`), not corrected. The Sungbum has no witness: only rule corrections and the converter fix apply.
   The same alignment, run again on the new segments, gives each syllable the witness's volume, folio and line
   (`derge`): 97% of the Kangyur and Tengyur syllables match the witness.
5. **Decisions.** High-confidence witness rules were sample-reviewed before acceptance; medium and low entries stay
   `proposed`. The corrected text is rebuilt mechanically from the accepted entries alone, clause by clause.
6. **Segments.** The text was cut again by the rules under *Segments* (see *From the 2026-11-14 release*). The rules
   were checked on 20 works of every kind (sūtra, Prajñāpāramitā, Vinaya, dhāraṇī, tantra, verse and prose treatises,
   praise, sādhana, grammar, Sungbum commentary, songs and ritual) before they were applied to the whole canon.

Unresolved (2026-11-06), share of segments flagged by the converter: Kangyur 5.42% (191 of 3,522), Tengyur 0.73%
(122 of 16,751). Sungbum: 5,257 of 293,271 segments (1.79%) carry an unresolved entry, nearly all converter warnings
that no witness can settle. Known open issue: Sanskrit-style stacks split by the converter (`PADMA` → པདམ) where no witness covers them.

## Titles and persons

A Tibetan title translates the Sanskrit title; it does not transcribe it. The Sanskrit, Tibetan and Chinese titles
of one text are therefore three different names (Kālacakra / *dus kyi 'khor lo* / 時輪), and each gets its own Korean
reading.

- `title_wylie`, `title_tibetan`: the short title shown in the reading site; `title_full_*`: the full title from the
  ACIP file. For 112 Tengyur works whose ACIP title is the opening line *rgya gar skad du* …, the rKTs standard title
  is used instead.
- `title_sanskrit`: rKTs standard Sanskrit title (`title_sanskrit_source` = `rKTs`), else the Sanskrit given with the
  ACIP file (`ACIP`). Sungbum works are Tibetan compositions and have none.
- `title_han` and `title_han_source`: `established` = the name of an extant Chinese translation, `parallel` = the name
  of a corresponding Chinese scripture, `coined` = a Chinese title made by this project because no Chinese
  translation exists. A coined title is not a historical title. Extant translations are listed in
  `catalog/sources/lancaster1979/chinese_parallels.tsv`; `translated_from_chinese_taisho` gives the Taishō number of
  the Chinese text where the Tibetan text was translated from Chinese (rKTs).
- `title_ko`: Korean title (Sino-Korean reading of `title_han`). `title_han` and `title_ko` are the titles the reading
  site publishes, including the `coined` ones, which serve as the working titles until an extant translation is found.
- `part_of`: for the 264 texts gathered in the ACIP catch-all files (`unknown`), the catch-all work they belong to; the
  reading site shows each of them as a work.
- `reading_tibetan_ko`: Korean reading of the Tibetan title by the 동국대학교 경주캠퍼스 티벳장경연구소
  「티벳어 한글 표기안」 (2010): Lhasa pronunciation, tense consonants, vowel change before d n l s. Rule-based; the
  rules reproduce 131 of the 134 examples given in that guide.
- `reading_sanskrit_ko`: Korean reading of the Sanskrit title (tense consonants, *v* read as ㅂ).
- `persons.tsv`: Kangyur and Tengyur translators and revisors come from the rKTs Derge catalogue (taken from the
  colophons). Tengyur authors are the rKTs team's standard attribution where rKTs gives one (`source` *rKTs standard
  author*, name as rKTs writes it, IAST for Indian authors: *Nāgārjuna* 나가르주나), else the colophon name; the colophon
  can name someone else, as D3824 does (the future buddha *de bzhin gshegs pa ye shes 'byung gnas 'od*), and
  `colophon_name` keeps what it says. Sungbum authors come from the ACIP author authority file. `name_ko` reads Tibetan names by the same 표기안 and Indian names written
  in Tibetan (*d+harma pA la b+ha dra*) as one Sanskrit word (다르마빨라바드라). Titles and offices (캔뽀, 로짜와,
  롭뾘, 겔롱), places (갸가르기, 카체이) and clan names (쪽로, 빠찹) are written apart; the personal name is one word
  (쪽로 뤼걜챈). A name after an Indian title (*rgya gar gyi mkhan po*, *paN+Di ta*, *slob dpon*) is read as Sanskrit
  even without Sanskrit marks (*kha che'i mkhan po ha su ma ti* → 카체이 캔뽀 하수마띠). `bdrc` keeps only well-formed
  BDRC ids (rKTs writes `#` for an unknown person).
- `sources/lancaster1979/chinese_parallels.tsv`: Toh → K → T from Lancaster's *Descriptive Catalogue* (1979,
  comparative indexes), with the Koryŏ title as Lancaster prints it. `sources/kabc/koryo_titles.tsv`: the same K
  numbers with their titles in the KABC 통합대장경 list (Dongguk University), which the reading site shows first.
  `sources/otani1930/chinese_parallels.tsv`: Kangyur parallels from the Otani concordance (西藏大藏經甘殊爾勘同目錄,
  1930-32), Peking numbers tied to Derge through rKTs. It adds Chinese translations outside the Koryŏ canon (e.g. T892
  for the *Hevajra Tantra*). `check` tells how far a Taishō number is supported: `title_match` (the book's title agrees
  with the Taishō title), `part_of_taisho` (a part of a larger Taishō text), `taisho_title_differs` (probably a misread
  number; not shown on the reading site), `no_taisho`. The `coined` Chinese titles in `titles.tsv` are left as they
  are; replacing them with the titles of these translations is a separate decision.

## Sources kept apart

Data taken from works published in the 20th century or later sits in `catalog/sources/<source>/`, one folder per
source, each with a README giving the citation and its rights status, and each added in a commit of its own. If a
rights holder asks, that folder is removed in one commit and the rest of the edition is unaffected: the main files
(`titles.tsv`, `persons.tsv`, the text and the apparatus) use only public-domain material (ACIP, Esukhia), CC0 data
(rKTs) and this project's own work (coined titles, Korean readings made by rule). 84000 English titles are prepared as
`sources/84000/` but not published.

## Status of review

Apparatus corrections were reviewed by rule-level samples (in part with an AI assistant); use `status` and
`confidence` when you need only well-supported apparatus entries. For the 2026-12-10 clean canonical layer and
paratext separation, all 163 high-risk segments (including all woodblock portrait captions) underwent targeted
philological auditing (136 overrides applied), and a stratified 200-segment gold evaluation (`seed=20261210`;
100 edited + 100 unedited controls across Kangyur, Tengyur, and Sungbum) is published in `DATASHEET.md` and
`reports/gold_eval_200.json` (Round 1 blind pre-hardening: Precision 0.920 / Recall 0.989 / F1 0.953 / Canonical
Integrity 0.960; Round 2 post-hardening re-verification: Precision 0.990 / Recall 0.990 / F1 0.990 / Canonical
Integrity 0.995).

## License and citation

Corrected text, apparatus and catalogues: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`LICENSE`).
The ACIP originals are public domain by the Asian Legacy Library's dedication; the Esukhia witnesses are public
domain reproductions. See `NOTICE.md`.

Cite as: Yoon, Insang. *Dhammareader Tibetan Canon Edition*. Dhammareader, 2026.
https://doi.org/10.5281/zenodo.24213725. `CITATION.cff` holds the same citation (GitHub: *Cite this repository*).
That DOI always leads to the latest release; each release is archived on Zenodo with a DOI of its own (2026-11-14:
[10.5281/zenodo.24213726](https://doi.org/10.5281/zenodo.24213726); 2026-11-17:
[10.5281/zenodo.24294566](https://doi.org/10.5281/zenodo.24294566); 2026-12-10:
[10.5281/zenodo.25038864](https://doi.org/10.5281/zenodo.25038864)). Cite the release DOI when you need the exact data
you used.

## 한국어 요약

ACIP 티벳대장경(칸규르 라싸판, 텐규르 델게판)과 숭붐의 교정 Unicode 원문과 교정 기록이다. 원문은 덮어쓰지 않고, 교정마다
유형·근거·상태를 기록하며, 교정본은 채택된 기록만으로 기계적으로 다시 만든다. 숭붐은 대조 판본이 없어 규칙 교정과 변환기 수정만 반영했고, 저작권이 남은 145편(1955년 이후 사망 저자의 저작, 현대 편찬물,
『장한대사전』)은 뺐다. 한국어 번역문은 이 레포에 없다.

`catalog/titles.tsv`에는 문헌마다 ACIP·와일리·티벳 문자·범어·한문·한글 제목과 티벳어·범어 제목의 한글 발음이 있다. 티벳어
제목은 범어 제목을 뜻으로 옮긴 것이라 세 제목은 서로 다른 이름이며, 한문 제목은 실제 한역본 이름(`established`), 대응
한역 경전 이름(`parallel`), 이 프로젝트가 지은 이름(`coined`)을 구별한다. 티벳어 발음은 동국대 티벳장경연구소
「티벳어 한글 표기안」(2010)을 따른다. `catalog/persons.tsv`는 저자·역자·교정자와 그 한글 표기, `catalog/sources/`는 20세기 이후 출판물에서 온 자료를 출처별 폴더로 따로 둔 것으로 저작권 요청이 있으면 그 폴더만 내린다(Lancaster 목록의
고려대장경·대정장 실제 한역본 대응, KABC 고려장 제목).

### 마디

마디는 입력본의 줄과 빈 줄이 아니라 글 자체를 보고 나눈다. 제목·역자 귀경·바모 표제·품 끝 표제·간기는 따로 한
마디이고, 게송은 같은 음절 수의 구 넷이 한 연으로 한 마디, 진언·다라니는 이어진 한 덩어리가 한 마디다. 산문은
말차례(… *gsol pa*, … *bka' stsal pa*)와 전환어(*de nas* …)에서 새 마디를 열고, 그 안에서는 문장을 이어 약 300자가
되면 다음 문장 끝(동사와 맞는 종결어미, 의문 조사)에서 닫는다. `block_type`은 마디의 종류, `boundary_status`는 경계의
확실성(`review_required`는 문장 끝이 오래 없어 쎄에서 강제로 자른 곳)이다. `children`은 산문의 문장, 게송의 구, 진언의
구절이며 `acip_original`과 `tibetan_unicode`의 글자 위치로 적는다. `pages`는 마디가 걸친 입력본의 쪽이다. 마디가
시작하는 쪽(`start` 0)과 마디 안에서 새로 시작하는 쪽마다 `{"page": "2B", "start": 412, "unicode_start": 380}`처럼
적는다. 쪽 이름은 ACIP 입력본의 쪽 표시를 그대로 옮긴 것으로 거의 모두 장과 면(`@2B`: 2장 뒷면)이고, 숭붐 몇 파일은
쪽 번호(`12`)나 저만의 표시(`III-01`)를 쓴다. 텐규르는 데르게 대조본과 맞고(아래 `derge`), 나머지는 인쇄본과 대조하지
않았다. 파일의 첫 쪽 표시 앞의 글과, 한 파일 안에서 쪽 번호가 되풀이되는 곳은 `null`이다(5,868마디, 10마디 말고는 모두
숭붐).

`derge`는 마디가 데르게판의 몇 함 몇 장 몇째 줄에 있는지다. Esukhia 데르게 칸규르·텐규르와의 음절 정렬로 얻었다. 마디가
시작하는 줄(`unicode_start` 0)과 마디 안에서 새로 시작하는 줄마다
`{"edition": "tengyur", "volume": 96, "page": "1b", "line": 3, "unicode_start": 212, "exact": true}`처럼 적는다.
`volume`은 Esukhia 대조본의 함 번호이고, `catalog/derge_volumes.tsv`가 그 부와 함 글자를 준다(96: 중관부 *dbu ma*, *tsa*
함). 그래서 위 줄은 D 96(*dbu ma*, *tsa*) 1b3, 곧 1장 뒷면 셋째 줄로 인용한다. `exact`가 `false`면 그 줄이 대조본과
글이 다른 구간에서 시작하는 것으로, 위치를 그 구간의 같은 비율 자리로 잡았으므로 몇 음절 어긋날 수 있다.
텐규르는 입력본이 데르게판 자체라서 이것이 곧 그 책의 줄이다. ACIP 쪽 바뀜 120,360곳 가운데 120,017곳이 데르게판 그
쪽 첫째 줄이 시작하는 자리와 정확히 같다. 칸규르는 입력본이 라싸판이므로, `derge`는 같은 글이 데르게 칸규르의 어디에
있는지를 준다(Toh 번호와 데르게판 장으로 인용할 때 쓴다). 라싸판 자체의 쪽은 `pages`다. 데르게 줄이 붙은 마디는
텐규르 99.1%(정확 98.0%), 칸규르 97.4%(정확 93.7%)이고, 대조본이 없는 숭붐과 Toh 번호가 없는 문헌은 `null`이다.

2026-11-14 판의 마디는 ACIP 입력본의 쪽 덩어리를 따라 나뉘어, 3분의 1이 구 가운데서 끝나고 아주 긴 마디도 있었다. 이
판에서 그 마디를 바꿨다. 새 마디를 차례로 이으면 옛 마디의 ACIP와 글자까지 같고, 교정 기록은 모두 그 자리를 담은 새
마디에 그대로 남는다(옛 번호는 `old_sid`). 유니코드는 옛 변환기가 틀린 곳만 바뀐다(아래 「기계 변환」). 옛 번호는 다른
글에 다시 쓰지 않는다. 새 마디는 문헌마다 옛 마지막 번호 다음부터 번호를 받으며(중론: 옛 `s000000001`~`s000000210`,
새 `s000000211`부터), `crosswalk/`가 옛 번호와 글자 범위를 새 마디로 잇는다. 2026-11-14 판은 Zenodo에 그대로 있다. 읽기 사이트는 새 마디를 보여 주며, 한국어 번역도
새 마디로 옮겼다. 옛 번호로 된 링크는 그 글을 담은 새 마디를 연다.

### 기계 변환

2026-11-14 판의 `tibetan_unicode`는 옛 변환기로 만들었다. 이 판에서는 같은 입력(정리한 변환 입력본이 있으면 그것)을
지금 변환기로 다시 바꾸되, 옛 변환기의 결함을 고친 변경만 받았다. 긴 모음을 아래 붙는 아추(U+0FB0)로 적어 같은
낱말이 두 가지로 섞였던 곳(ཝྰ་ར་ཎཱ་སི / ཝཱ་ར་ཎཱ་སི) 14,297곳, 와수르와 긴 모음 앞의 반전 자음을 잃었던 곳 2,780곳
(`KHA tV'Am` 카땀가: ཁ་ཝྰཾ → ཁ་ཊྭཱཾ), 와수르 뒤 아포스트로피(P03 규칙: གྲྭཱི → གྲྭའི)와 글 속에 남은 로마자(ཝO →
ཝའོ)다. 지금 변환기가 로마자 기호를 들이거나 다르게 읽는 곳(글자 ཝ 뒤의 아포스트로피: `WA'A RA n'A SI`는 wā라서
ཝཱ를 둔다, 괄호, 띄어쓰기)은 공개된 글을 그대로 둔다.

교정본은 이제 채택된 기록만으로 만든다. 규칙 교정은 그 절만 다시 변환하고 대조 교정은 그 자리만 바꾼다. 2026-11-14
판은 마디 전체를 다시 변환해서 기록이 없는 곳도 함께 바뀌었는데, 그런 곳은 이제 기계 변환과 기록이 말하는 대로
읽힌다.

2026-11-14 판에서 적용되지 않았던 데르게 대조 기록 1,635건 가운데 1,631건이 이제 적용된다(19건은 규칙 교정이 이미 같은
글을 만들어 둔 곳). 음절 정렬이 `lemma`를 쎄와 띄어쓰기 없이 적어서(པདམའོ། །ཀུན་དུ를 པདམའོ་ཀུན་དུ로) 그 자리 글과 맞지
않았던 것이다. 이제는 바뀌는 글자만 원문에 반영하고 원문의 쎄는 그대로 둔다. 쎄를 지우게 되는 바뀜은 하지 않는다.
대부분은 변환기가 겹글자를 만들지 못하고 `+`로 남긴 범어 겹글자다(`R+YA`: ར+ཡ → 대조본대로 རྱ). 읽기 글의 `+`는
4,070개에서 2,571개로 줄었다.

끄샤(kṣa)는 ACIP로 `Ksh`, 곧 까 아래 반전 샤(ཀྵ)다. 입력본이 범어 낱말에서 `KSH`(까 아래 샤, ཀྴ)로 적은 곳(རཀྴ,
ལཀྴྨཱི)은 `W05` 규칙(2026-11-16)이 교정본에서 끄샤로 고치고, 낱말마다 교정 기록을 하나씩 남긴다(356건). 기계 변환은
입력본대로 ཀྴ를 둔다. 같은 낱말이 다른 곳에서는 ཀྵ로 훨씬 많이 쓰이고(རཀྵ 1,861번, རཀྴ 83번), 데르게 대조본도 정렬된
곳에서는 ཀྵ로 읽는다. 다만 대조본도 몇 곳은 ཀྴ로 적으므로, 이것은 범어 표기를 맞춘 것이다. 범어가 아닌 낱말은 티벳
관례대로 ཀྴ를 둔다. 몽골어 칭호 파크시·박시(*baqši*: ཀརྨ་པཀྴི)와 호법신 트락샤드(ཏྲཀྴད)로, ཀྴ가 남은 138곳이 거의
모두 이 낱말이다.

`W01` 규칙은 잘못 친 소문자를 대문자로 바꾸는데(`PAs` → `PAS`), 범어 낱말에서는 ACIP가 반전 자음과 아누스와라에 쓰는
소문자까지 대문자로 바꿨다. 끄샤의 `sh`를 샤로 만든 21건(`AAkshI` → `AAKSHI`)은 `AAKshI`로 고쳤다. 40건은 말뭉치가 그
표기를 뚜렷이 뒷받침하고 변환이 그 글자 말고는 달라지지 않는 곳이라 소문자를 살렸다(`H'um` → `H'Um` ཧཱུཾ, 81,543번 쓰임,
`H'UM`은 94번; `PUshpE` → `PUshPE` པུཥྤེ). 데르게 대조 기록이 같은 낱말을 고치는 9곳(`KArnA`: 대조본 ཀརྞ, `W01`은
ཀརྣ)은 `W01` 기록을 `rejected`로 돌리고 대조 기록을 적용했다. 고친 기록마다 옛 읽기나 상태를 `note`에 적었다.

2026-11-14 판과 읽기가 다른 마디는 모두 14,444개다(위의 변환기 수정과 대조 기록, 끄샤, W01, 띄어쓰기와 음절점(tsheg)
823곳, 정리한 입력본이 뺀 괄호 속 현대 연대를 마디 전체 재변환이 되살렸던 몇 곳).

알려진 문제: 채택된 기록 4건은 바꾸면 원문의 쎄가 지워지는 곳이라 적용되지 않는다. `W01` 읽기는 근거가 뚜렷한 곳만
고쳤으므로, 범어 소문자를 잃은 곳이 더 남아 있을 수 있다(`KHAnda`는 반전 표기가 깨끗이 변환되지 않아 `KHANDA` ཁནྡ로 둠).
읽기 글의 13,179마디에 로마자와 기호가 약 25,500개 남아 있다(불확실 표시의 `?`, 숫자의 `.`, 변환기가 겹글자를 만들지
못한 `+` 2,571개, ACIP 입력의 `&` `~` `H` `O` `E` 등).

### 학술 정제본·파라텍스트 분리 및 TEI-XML P5 (2026-12-10)

2026-12-10 판([10.5281/zenodo.25038864](https://doi.org/10.5281/zenodo.25038864))에서는 기존 외교본·교감본
(`tibetan_unicode`, `tibetan_unicode_corrected`)을 한 글자도 훼손하지 않은 채, 그 위에 **순수 경전 본문 정제층**과
**전수 TEI-XML P5**를 추가했다(칸규르 565 · 텐규르 3,384 · 숭붐 1,613 = 총 5,562편).

- **`tibetan_unicode_clean` / `clean_status` / `paratext_standoff`** (`text/`): 정제나 주석 분리가 적용된 12,287마디에
  정제된 본문과 원문 오프셋 기반 분리 내역을 기록한다(변경이 없는 마디는 `tibetan_unicode_clean: null`, `clean_status: "unchanged"`).
  분리 내역(`paratext_standoff`)을 외교본에 적용하면 정제본이 바이트 단위로 100% 재현된다(라운드트립 실패 **0건**).
  - **목판 도상설명(`woodblock_plate_caption`)**: 라싸판 칸규르(`KL00001E`, `KL00008E`, `KL00119E`, `KL00360`)와
    숭붐(`S05587`, `S12170E`, `S12190E`, `S12215E`, `S19085E`)에 섞여 있던 목판화 찬탄문 26스팬을 본문에서 정밀 분리했다.
  - **현대 TBRC 스캔지·출판 판권(`modern_editorial_metadata`)**: 티벳 문자로 깨져 들어간 영문 스캔 입력지·현대 판권 19건을 분리했다.
  - **본문 중 엽머리·제어코드**: 숭붐 산문 중간의 `༄༅། །`(1,697건), `H༄༅`/`.H`(1,683건), 워드퍼펙트 바이너리(6건)를 분리해 `H༄༅` 잔존을 **0건**으로 줄였다.
  - **미변환 ACIP/라틴 버그 교정(`acip_unicode_fix`, 2,188건)**: `རVཨ→རྭ`, 자음 뒤 미변환 `E`/`O`/`OM`, `AA'O→ཨའོ`, 범어 비사르가 등을 교정해 잔여 라틴 마디를 2,962건에서 **1건**으로 줄였다.
  - **불확실·결손 표지 및 `༼...༽` 안전 정리**: 입력자 의문부호(`?` 6,988건)와 결손 기호(`{྾}`/`{?}` 189건)는 `source_gaps`로 분리하고, `pyewts`가 `/` 슬래시를 괄호로 바꾼 `༼...༽`는 본문을 한 글자도 지우지 않고 안전 해제(1,061건) 또는 단문 난외 표지(3,060건)로 분리했다.
- **`tei/<collection>/<work>.xml.gz`**: 5,562편 전수의 **TEI-XML P5** 파일(`5,562/5,562` 정형성 검증, 오류 **0건**).
  도상설명은 `<figure><figDesc>`, 엽머리·난외 표지는 `<fw>`, 결손·불확실 표지는 `<gap>`/`<unclear>`, ACIP 쪽은 `<pb>`, 데르게판 위치는 `<milestone>`으로 구조화했다.
- **독립 감사 및 200마디 골드 평가 (`DATASHEET.md`, `reports/gold_eval_200.json`)**: 고위험 163마디 전수 감사(136건 필롤로지 보정) 및 200마디 층화 표본 평가(`seed=20261210`)를 투명하게 공개했다(1차 블라인드 Precision 0.920 / Recall 0.989 / F1 0.953 / 원문 무결성 0.960 → 시스템 보강 후 2차 재검증 Precision **0.990** / Recall **0.990** / F1 **0.990** / 원문 무결성 **0.995**).

### 사용법

`.jsonl.gz`는 gzip으로 압축한 JSON Lines 파일이다. 한 줄이 JSON 객체 하나다. `text/`에서는 한 줄이 문헌의 마디(SID) 하나이고,
`apparatus/`에서는 한 줄이 교정 기록 하나다. `crosswalk/`의 `.tsv.gz`는 압축을 풀면 탭으로 나눈 표다. 프로그램 없이 보려면 반디집이나 7-Zip으로 압축을 풀고 `.jsonl`을 메모장이나
VS Code로 연다. `catalog/*.tsv`는 엑셀의 「데이터 → 텍스트/CSV에서 가져오기」로 UTF-8, 탭 구분을 골라 연다.

1. `catalog/titles.tsv`에서 Toh 번호나 티벳어·범어·한문·한글 제목으로 문헌을 찾는다. 중론은 `work_id`가
   `tibetan:tengyur:TD03824`이고, 파일은 `text/tengyur/TD03824.jsonl.gz`와 `apparatus/tengyur/TD03824.jsonl.gz`다.
2. 본문 파일의 각 줄에서 `acip_original`은 ACIP 로마자 원본, `tibetan_unicode`는 그것을 티벳 문자로 바꾼 것,
   `tibetan_unicode_corrected`는 교정한 마디에만 있는 교정본이다. 값이 `null`이면 `tibetan_unicode`가 곧 교정본이다.
   빈 문자열이면 교정에서 그 마디의 글이 모두 빠진 것이다(본문 밖 주석으로 옮긴 경우 등).
   위 *Quick start*의 첫 번째 코드가 문헌 전체의 교정본을 마디 번호와 함께 뽑는다.
3. 교정 기록의 각 줄은 어느 마디(`sid`)의 몇 번째 글자부터 몇 번째 글자까지(`span_start`, `span_end`)를 무엇에서
   (`lemma`) 무엇으로(`reading`) 고쳤는지, 근거 판본과 쪽·줄(`evidence`), 상태(`status`)를 담는다. 본문에 반영된 것은
   `accepted`뿐이다. `proposed`는 기록만 한 것으로, 라싸판과 데르게판이 갈리는 곳 같은 이본(`type` `V`)이 여기에 든다.
   `action`은 그 기록이 하는 일이다. `correct`는 `lemma`를 `reading`으로 바꾸고, `keep_ours`는 우리 읽기를 두고 대조본
   읽기를 기록하며, `keep_tagged`는 본문을 그대로 두고 표시만 한다(범어 음사).
4. 2026-12-10 학술 정제본을 쓸 때는 `tibetan_unicode_clean`이 `null`이 아니면 그 값을, `null`이면
   `tibetan_unicode_corrected` 또는 `tibetan_unicode`를 읽으면 된다. 분리된 도상설명·엽머리·결손 표지는
   같은 줄의 `paratext_standoff`와 `reports/paratext_extracted.jsonl.gz`에 그대로 보관되어 있으며,
   TEI-XML P5 원문은 `tei/`에서, 전체 평면 테이블(`*_segments.tsv.gz`)은 GitHub Release 첨부 파일에서 바로 받을 수 있다.
