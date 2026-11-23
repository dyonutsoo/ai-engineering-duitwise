# Prepared Data — Part B (Pathway A: PDF)

| Item | Value |
|---|---|
| Prepared output | `prepared_text.jsonl` |
| Produced by | `notebooks/week3_pipeline.ipynb`, Cell 5A2 (Google Colab run, 23 Nov 2026) |
| Sources | S01 `Nota_BE_e.pdf` (LHDN, YA 2024) and S02 `pr-7-2025.pdf` (LHDN, YA 2025) |
| Records | 198 chunks (S01 90, S02 108) |
| Size | 308,052 bytes |
| SHA-256 | `19ae9f1932ccbbfb8f0740e730d1bfdf46c5136751e8e92d8c31814240ac31fc` |
| Method | Remove repeated page headers, then fixed 1,000-character chunks with 100-character overlap |
| Fields per record | `record_id`, `text`, `source_id`, `source`, `source_sha256`, `agency`, `title`, `applies_to`, `url`, `page_start`, `page_end`, `processing` |
| Lineage | [`../week3_manifest.json`](../week3_manifest.json) |

## Why the full file is not in this repository

`prepared_text.jsonl` contains the full text of the two LHDN documents. LHDN's reuse and redistribution terms could not be verified, so the file is held in **private storage outside the public repository** (the student's local storage), as allowed for data that cannot be shared.

## Evidence published instead

- [`prepared_text_sample.jsonl`](prepared_text_sample.jsonl) — the first 3 records of each source, with all metadata fields and a 300-character text preview.
- [`../week3_manifest.json`](../week3_manifest.json) — source and output SHA-256 values, method, version and access rights.
- The executed notebook's Part B outputs (record counts, validation results and the comparison table).

The SHA-256 above identifies the exact file. The notebook regenerates an identical file from the public LHDN URLs: Colab and local runs produced the same SHA-256.
