# Prepared Data — Part B (Pathway A: PDF)

| Item | Value |
|---|---|
| Prepared output | `prepared_text.jsonl` |
| Produced by | `notebooks/week3_pipeline.ipynb`, Cell 5A2 |
| Sources | LHDN PDFs: S01 `Nota_BE_e_YA2024.pdf` (YA 2024), S02 `pr-7-2025.pdf` (YA 2025, English), S03 `Nota_BE_e_YA2025.pdf` (YA 2025), S04 `ku-7-2025.pdf` (YA 2025, Bahasa Malaysia). Web-page text captures: S05 KWSP account restructuring FAQ; S06–S10 five AKPK debt-management and financial-planning pages |
| Records | 448 chunks (S01 90, S02 108, S03 101, S04 112, S05 16, S06–S10 21); 336 English, 112 Bahasa Malaysia |
| Size | 700,634 bytes |
| SHA-256 | `0bf558217e98cc0530a4159eba4a5b4c87c956dbaec6983a81856eae19d46313` |
| Method | Read PDFs with pypdf, repair space-split amounts and years only where a second reader (pdfminer.six) confirms them, remove repeated page headers and page numbers (English and Bahasa Malaysia), then fixed 1,000-character chunks with 100-character overlap |
| Fields per record | `record_id`, `text`, `source_id`, `source`, `source_sha256`, `agency`, `title`, `applies_to`, `language`, `url`, `page_start`, `page_end`, `processing` |
| Lineage | [`../week3_manifest.json`](../week3_manifest.json) |

## Why the full file is not in this repository

`prepared_text.jsonl` contains the full text of four LHDN documents and six KWSP/AKPK web pages.
- **S02 and S04 (Public Rulings):** each document states that one copy may be made for personal use and that "systemic or multiple reproduction, distribution… or modification of the content" is prohibited.
- **S01 and S03 (BE explanatory notes):** these fall under the LHDN website notice "All Rights Reserved".
- **S05 (KWSP):** KWSP's Terms & Conditions state that site content may not be used without EPF's prior written consent.
- **S06–S10 (AKPK):** the AKPK website states "All Rights Reserved".

The file is therefore held in **private storage outside the public repository** (the student's local storage).

## Evidence published instead

- [`prepared_text_sample.jsonl`](prepared_text_sample.jsonl) — the first 3 records of each source with all metadata fields. The text preview (300 characters) is shown only for S01 and S03; it is withheld for the two Public Rulings and for the KWSP and AKPK pages.
- [`../week3_manifest.json`](../week3_manifest.json) — source and output SHA-256 values, method, version and usage terms per source.
- The executed notebook's Part B outputs (record counts, validation results and the comparison table).

The SHA-256 above identifies the exact file. The notebook regenerates an identical file from the public LHDN URLs plus the six captured text files: two local runs from empty folders produced the same SHA-256.
