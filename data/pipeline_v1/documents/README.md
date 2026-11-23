# Executed V1 Pipeline Output — documents (Part C)

| Item | Value |
|---|---|
| Pipeline | `notebooks/week3_pipeline.ipynb`, Cells 7, 8A and 9 (Google Colab run, 23 Nov 2026) |
| Run manifest | [`pipeline_manifest.json`](pipeline_manifest.json) |
| Executed output | `prepared_text.jsonl`: 448 chunks from 10 sources, 700,642 bytes |
| Output SHA-256 | `02e9cc2e518c0751d6c0e025fef7882e00770e77d15841a16655826492113a9f` |
| Configuration | `chunk_size` 1000, `overlap` 100, `method` fixed, `remove_page_headers` true |
| Execution result | `SUCCESS: documents, Inputs: 10, Outputs: 1` |
| Repeatability (Cell 9) | `PASS`: source fingerprints, prepared output and mapping match on rerun; Part B and Part C outputs identical |

## Why the output file is not in this repository

The executed output is byte-identical to the Part B output (same SHA-256) and contains the full text of four LHDN documents and six KWSP/AKPK web pages, whose usage terms do not permit reproduction or redistribution (see [`../../processed/README.md`](../../processed/README.md)). It is held in **private storage outside the public repository** (the student's local storage).

`pipeline_manifest.json` is the non-sensitive execution evidence. It records:
- the configuration and processing method;
- source paths and SHA-256 values;
- the output path, SHA-256 and size;
- the source-to-output mapping;
- inspection counts and usage terms per source.
