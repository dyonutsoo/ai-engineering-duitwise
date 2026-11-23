# Prepared Data — Part B (Pathway A: PDF)

| Item | Value |
|---|---|
| Prepared output | `prepared_text.jsonl` |
| Produced by | `notebooks/week3_pipeline.ipynb`, Cell 5A2 |
| Sources | S01 `Nota_BE_e_YA2024.pdf` (LHDN, YA 2024), S02 `pr-7-2025.pdf` (LHDN, YA 2025, English), S03 `Nota_BE_e_YA2025.pdf` (LHDN, YA 2025), S04 `ku-7-2025.pdf` (LHDN, YA 2025, Bahasa Malaysia) |
| Records | 411 chunks (S01 90, S02 108, S03 101, S04 112); 299 English, 112 Bahasa Malaysia |
| Size | 646,964 bytes |
| SHA-256 | `fefeb78d1ea9fc0f8c76c0c398c89f4763aa1043b9ffe440f3d99ccdecdeed4f` |
| Method | Remove repeated page headers and page numbers (English and Bahasa Malaysia), then fixed 1,000-character chunks with 100-character overlap |
| Fields per record | `record_id`, `text`, `source_id`, `source`, `source_sha256`, `agency`, `title`, `applies_to`, `language`, `url`, `page_start`, `page_end`, `processing` |
| Lineage | [`../week3_manifest.json`](../week3_manifest.json) |

## Why the full file is not in this repository

`prepared_text.jsonl` contains the full text of four LHDN documents.
- **S02 and S04 (Public Rulings):** each document states that one copy may be made for personal use and that "systemic or multiple reproduction, distribution… or modification of the content" is prohibited.
- **S01 and S03 (BE explanatory notes):** these fall under the LHDN website notice "All Rights Reserved".

The file is therefore held in **private storage outside the public repository** (the student's local storage).

## Evidence published instead

- [`prepared_text_sample.jsonl`](prepared_text_sample.jsonl) — the first 3 records of each source with all metadata fields. The text preview (300 characters) is shown only for S01 and S03; for the two Public Rulings it is withheld.
- [`../week3_manifest.json`](../week3_manifest.json) — source and output SHA-256 values, method, version and usage terms per source.
- The executed notebook's Part B outputs (record counts, validation results and the comparison table).

The SHA-256 above identifies the exact file. The notebook regenerates an identical file from the public LHDN URLs: the Google Colab run and two local runs from empty folders produced the same SHA-256.
