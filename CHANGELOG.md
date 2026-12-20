# Changelog

## v3.1.0 (2026-12-20)

### Highlights
- Resolved split-word continuations (`Continues=<token_id>`, 11 cases) and cross-speaker co-completions (`CoCompletes=<token_id>`, 3 cases), and updated the CSVW schema (`csv-metadata.json`).
- Normalized `'sta` -> `sta` across 2 conversations (STIA007, STIA020).
- Moved changelog to `CHANGELOG.md` and removed legacy Antora docs.
- Regenerated affected layered EAF and linear files.

## v3.0.0 (2026-11-29)

### Breaking schema change (v2 `.vert.tsv`, 22 columns)

- Renamed `jefferson_feats` to `transcription_feats`
- Moved `SpaceAfter=No` into its own `space_after` column (`SpaceAfter=No` or `_`)
- Added `sent_id`, `iu_id`, and `head` columns (`_` placeholders)
- Removed deprecated `xpos` and `meta_label` columns
- Unified pseudonymized `@` tokens under `type = linguistic` with `Anonymized=Yes` in `transcription_feats`
- Regenerated `tsv/`, `linear-enriched/`, `linear-orthographic/` (now including `@` pseudonymized tokens), and `csv-metadata.json`

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v2.0.2...v3.0.0)

## v3.0.0 (2026-11-29)

### What's Changed

* **Breaking schema change (v2 `.vert.tsv`, 22 columns)**: renamed `jefferson_feats` to `transcription_feats`, moved `SpaceAfter=No` to the dedicated `space_after` column, added `sent_id`, `iu_id`, and `head` columns (`_` placeholders), removed deprecated `xpos` and `meta_label` columns, and unified pseudonymized `@` tokens under `type = linguistic` with `Anonymized=Yes` in `transcription_feats`.
* Regenerated `tsv/`, `linear-enriched/`, `linear-orthographic/` (now including `@` pseudonymized tokens), and `csv-metadata.json`.

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v2.0.2...v3.0.0)

## v2.0.2 (2026-11-29)

### What's Changed

* Normalized all `cioé`, `cioe'`, and unaccented `cioe` variants (including reduced forms like `c(io)é`) to standard `cioè` across `tsv/`, `eaf/`, `linear-enriched/`, and `linear-orthographic/` (9 tokens updated).

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v2.0.1...v2.0.2)

## v2.0.1 (2026-11-29)

### What's Changed

* *`pace` column in `tsv/`*: removed the bracketed span number `(N)` (aligning with the documented `Fast=<start>-<end>` / `Slow=<start>-<end>` format), fixed sequential extraction of `<...>` and `>...<` so words between two fast stretches are no longer marked `Slow` (nor words between two slow stretches marked `Fast`), and realigned character ranges to `form`.
* `csv-metadata.json` regenerated.

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v2.0.0...v2.0.1)

## v2.0.0 (2026-10-18)

### What's changed in 2.0.0

Major release: the `code_variation` column of the `tsv/` files changes format, so files read with the previous schema need updating.

* *`code_variation` column (breaking)*: `ContainsVariation=Yes` is written only for units that contain a code change; ordinary tokens have `_` (the old `ContainsVariation=No` is no longer written). `Code=`, `Language=` and `Nonce=Yes` are unchanged.
* *Character offsets after elisions*: the position of the token features `guesses`, `pace`, `volume` and `overlaps` was shifted by one character after each elision (*l'esame*); values corrected in the `tsv/` files.
* *Empty tokens*: tokens with an empty `form` (isolated brackets, markers attached to a space or to `=`) no longer exist; the transcription was corrected where needed. Token ids of the affected units were kept stable where possible.
* *Stray `#`*: tokens consisting of or containing a stray `#` were corrected in the transcription.
* Units made only of a marker (`#_`), with no content, were removed from the transcription for now; they are listed in the open issues for a decision.

.eaf, linear files, validation page and `csv-metadata.json` regenerated.

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v1.1.1...v2.0.0)

## v1.1.1 (2026-10-15)

### What's changed in 1.1.1

* Unintelligible tokens: 1 unintelligible token written `[((xxxx))]` in the original transcription (STIR019) are now `(xxx)`, with form `xxx` and type `unknown` (they were typed `nonverbalbehavior` because of the double parentheses). `.eaf` and linear files regenerated.

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v1.1.0...v1.1.1)

## v1.1.0 (2026-10-15)

### What's changed in 1.1.0

* EAF: new layered structure. Each speaker has the tiers `ref@<speaker>` (time-aligned transcription units, value = `tu_id`) and `tx@<speaker>` (enriched transcription, the only text read back), and `ft@<speaker>` (free translation). The derived word-level tiers are no longer in the files (they are generated on request). The files are valid against the official EAFv3.0 schema.
* Stable ids: unit and token ids no longer change when an `.eaf` is edited and synchronized back to the `tsv/` file. Annotations that the `.eaf` cannot carry (lemma, POS, `Language=` labels) are kept.
* Unidentified speakers: placeholders made only of question marks (`??`, `???`, ...) in order of first appearance in each conversation, each with a row in `metadata/participants.tsv`; empty `form` values are written as `_`.
* Translations: the translation tier names are corrected; a translation of an untranscribed unit is tracked in an issue.
* Corrected unit texts: stray symbols attached to the neighbouring word, glued words and punctuation inside words fixed.
* Automatic validation of the tables against the CSVW schema on every push.

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/compare/v1.0.0...v1.1.0)

## v1.0.0 (2026-10-11)

### First release of Stra-ParlaTO

Stra-ParlaTO collects conversations and semi-structured interviews recorded in Turin and its province, involving speakers of Italian as a foreign or second language. It was compiled within the "DiverSIta – Diversity in spoken Italian" project (PNRR, NextGenerationEU; PI: Caterina Mauri).

* 82 conversations with 139 speakers, anonymized; collection year 2025
* Conversation metadata include the `community` of the speakers (moroccan, romanian, peruvian)
* Some conversations have a `_trad` tier with an Italian translation of the tokens produced in the speakers' other languages
* Time-aligned ELAN files, verticalized `tsv/` files (20 columns, including the `code_variation` features), linearized `linear-enriched/` and `linear-orthographic/` texts, and CSVW metadata (`csv-metadata.json`)

[Full Changelog](https://github.com/KIParla/Stra-ParlaTO/commits/v1.0.0)
