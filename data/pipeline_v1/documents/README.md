# Executed V1 Pipeline Output — documents (Part C)

| Item | Value |
|---|---|
| Pipeline | `notebooks/week3_pipeline.ipynb`, Cells 7, 8A and 9 (Google Colab run, 23 Nov 2026) |
| Run manifest | [`pipeline_manifest.json`](pipeline_manifest.json) |
| Executed output | `prepared_text.jsonl`: 198 chunks, 308,052 bytes |
| Output SHA-256 | `19ae9f1932ccbbfb8f0740e730d1bfdf46c5136751e8e92d8c31814240ac31fc` |
| Configuration | `chunk_size` 1000, `overlap` 100, `method` fixed, `remove_page_headers` true |
| Execution result | `SUCCESS: documents, Inputs: 2, Outputs: 1` |
| Repeatability (Cell 9) | `PASS`: source fingerprints, prepared output and mapping match on rerun; Part B and Part C outputs identical |

## Why the output file is not in this repository

The executed output is byte-identical to the Part B output (same SHA-256) and contains the full text of the two LHDN documents. LHDN's reuse terms could not be verified, so it is held in **private storage outside the public repository** (the student's local storage).

`pipeline_manifest.json` is the non-sensitive execution evidence. It records:
- the configuration and processing method;
- source paths and SHA-256 values;
- the output path, SHA-256 and size;
- the source-to-output mapping;
- inspection counts per source.
