# Week 3 Pipeline Decisions — DuitWise MY

Version: 1.0
Diagram: [`week3_pipeline_diagram.png`](week3_pipeline_diagram.png) (editable source: [`week3_pipeline_diagram.drawio`](week3_pipeline_diagram.drawio))
Notebook: [`notebooks/week3_pipeline.ipynb`](../notebooks/week3_pipeline.ipynb)
Sources: [`week3_data_inventory.md`](week3_data_inventory.md)

## Summary of Decisions

| Item | Decision |
|---|---|
| **Topic 2 requirements** | FR1, FR4 / RAI2, FR5 / RAI5, NFR3, NFR5 |
| **Selected sources** | S01 `Nota_BE_e.pdf` (YA 2024) and S02 `pr-7-2025.pdf` (YA 2025), both from LHDN |
| **Pathway** | A (PDF/TXT) only. The knowledge source is official PDF documents, so no other pathway applies. |
| **Chosen configuration** | Remove repeated page headers, then fixed 1,000-character chunks with 100-character overlap |
| **Accepted limitation** | Chunks can start mid-sentence, and some caps are stored apart from their heading |
| **ETL or ELT** | ETL |
| **Batch or streaming** | Batch |
| **Output location** | `data/processed/prepared_text.jsonl` (Part B), `data/pipeline_v1/documents/` (Part C) |
| **Provenance / access caveat** | Reuse terms are not verified, so full text and PDFs stay out of the public repo |

## Step B3 — Comparison of Preparation Approaches

The same two PDFs were used for every configuration.

- **RM lost:** RM amount occurrences no longer complete in any chunk.
- **Cut numbers:** boundaries falling inside a number.
- **Kept together:** known heading and cap pairs stored in the same chunk, out of 3.

**S01 `Nota_BE_e.pdf`** (no lines repeated often enough to count as page headers)

| Configuration | Chunks | Under 50 chars | RM lost | Cut numbers | Kept together |
|---|---:|---:|---:|---:|---:|
| A. Paragraph-aware 500 (lab default) | 212 | 13 | 1 | 2 | 1/3 |
| B. Fixed 500 | 163 | 0 | 1 | 5 | 1/3 |
| C. Paragraph-aware 1,000 + header removal | 111 | 2 | 0 | 1 | 2/3 |
| D. Fixed 1,000 + header removal | 81 | 0 | 0 | 1 | 2/3 |
| **E. Fixed 1,000, overlap 100 + header removal** | **90** | **0** | **0** | **0** | **2/3** |

**S02 `pr-7-2025.pdf`** (6 repeated header lines removed)

| Configuration | Chunks | Under 50 chars | RM lost | Cut numbers | Kept together |
|---|---:|---:|---:|---:|---:|
| A. Paragraph-aware 500 (lab default) | 294 | 9 | 2 | 21 | 1/3 |
| B. Fixed 500 | 223 | 0 | 2 | 8 | 1/3 |
| C. Paragraph-aware 1,000 + header removal | 130 | 2 | 2 | 2 | 1/3 |
| D. Fixed 1,000 + header removal | 98 | 0 | 2 | 3 | 2/3 |
| **E. Fixed 1,000, overlap 100 + header removal** | **108** | **0** | **0** | **1** | **2/3** |

| Approach / Configuration A | Approach / Configuration B | Observed Evidence | Selected Approach and Trade-off |
|---|---|---|---|
| Paragraph-aware 500 (lab default) | Fixed 1,000, overlap 100, header removal | **A:** 506 chunks in total, 22 tiny fragments, 3 RM amounts lost, 23 cut numbers. **E:** 198 chunks, no fragments, no RM amounts lost, 1 cut number (still whole in the neighbouring chunk because of the overlap). | **Selected E.** **Benefit:** no RM amount is lost on either PDF, which supports NFR3, and chunk offsets give page references for FR4. **Accepted limitation:** chunks can start mid-sentence and overlap duplicates some text. |

**Why paragraph-aware lost here:** blank lines in these PDFs do not reliably mark paragraphs. They fall inside tables and sentences, which creates tiny fragments, and long sections are still hard-cut at the size limit. This result applies to these two PDFs, not to documents in general.

**Limits of this comparison:**
- "Kept together" uses only 6 hand-picked pairs, so it is a spot-check rather than a quality score.
- In the selected configuration, the Lifestyle relief cap (RM2,500) is stored apart from its heading in both PDFs. A question about that cap may need better retrieval or smarter chunking later.
- The RM check covers RM amounts only, not percentages or ages.
- None of this measures answer quality, because no retrieval or model exists yet.

## Evidence from the Executed Pipeline

| Check | Result |
|---|---|
| Inputs verified against the source register | S01 and S02 checksums match |
| Chunks exported | 198 (S01 90, S02 108); 308,052 bytes |
| B3 content checks | Required fields present, record IDs unique, page ranges valid, 0 RM amounts lost |
| Cell 6B lineage validation | PASS, 2 records |
| Cell 9 repeatability | PASS |
| Part B vs Part C output | Identical |
| Two local runs from empty folders + one Colab run | Identical. Prepared-output SHA-256: `19ae9f1932ccbbfb8f0740e730d1bfdf46c5136751e8e92d8c31814240ac31fc` |
| Separate page-reference audit (outside the notebook code) | 198 of 198 records consistent with their PDF pages. An earlier version over-reported 7 page ranges, which was found and fixed. One record was flagged only because its opening text runs across a page break; checked by hand and correct. |

**Where this ran:** the pipeline was run in Google Colab and in local Python 3.9, both with the pinned `pypdf==6.21.4`. Both gave the same prepared-output SHA-256 (`19ae9f19…c31fc`), and Cell 9 passed in Colab. The runtime line in Cell 1 shows which environment produced the saved notebook outputs. Cell 9's check is a repeatability smoke test, not proof of full cross-environment reproducibility.

## Pipeline Workflow (as executed)

| Stage | Notebook cells | What happens |
|---|---|---|
| Source | Cell 2 | Source register: file, agency, title, year, URL and expected SHA-256 for S01 and S02 |
| Ingest | Cells 2–3 | PDFs retrieved from the official LHDN URLs into `data/raw/`; presence and SHA-256 verified |
| Inspect | Step A3, Cell 8A | Pages, empty pages, characters, repeated lines, RM amounts and year mentions per source |
| Prepare / transform | Cells 5A1–5A2, 8A | Repeated page headers removed; text chunked (fixed 1,000, overlap 100); agency, year, link and page range attached |
| Validate | B3, Cells 7, 9 | Required fields, unique IDs, valid page ranges, 0 RM amounts lost, output exists and is non-empty, repeat run identical |
| Store | Cells 5A2, 8A | `data/processed/prepared_text.jsonl` and `data/pipeline_v1/documents/prepared_text.jsonl` |
| Record lineage | Cells 6A–6B, 7 | `data/week3_manifest.json` and `data/pipeline_v1/documents/pipeline_manifest.json` |

## ETL / ELT Decision

**ETL.** Text is extracted and transformed (header removal, chunking, metadata) before the prepared data is stored for the application. V1 has two small, stable documents and one known target format, so there is no need to load raw data into a warehouse and transform it later. Raw PDFs remain re-downloadable and are verified by checksum, so the transformation can be rerun if the chunking choice changes.

## Batch / Streaming Rationale

**Batch.** The sources change rarely: tax documents update around once a year, and rulings occasionally. Nothing needs real-time processing. A rerun when a document changes is enough for NFR5. The checksum check tells the operator when that rerun is needed, but only when the pipeline is run; it does not monitor LHDN's website.

## Step C3 — Stage Contracts

| Stage | Contract / evidence | Failure response |
|---|---|---|
| **Ingest** | Both PDFs exist and match the SHA-256 in the source register (Cell 3). Public download; reuse terms recorded as not verified. | Stop for a missing file or changed checksum. |
| **Inspect** | Text is extractable, and page counts, empty pages, repeated lines and RM amounts are reported (Step A3, Cell 8A). | Stop if there is no extractable text (possible OCR need). |
| **Prepare** | The chosen method produces chunks with agency, year, link and page fields (Cells 5A2, 8A). | Stop if no chunks are produced. |
| **Validate** | Output exists and is non-empty, with SHA-256 and size recorded. B3 also checks fields, page ranges and RM amounts. | Stop for a missing or empty file, missing fields, or any lost RM amount. |
| **Record lineage** | Each source links to its exact output, with both checksums, the method and the version (Cells 6A, 6B, 7). | Stop on a missing file or checksum mismatch. |

**Note:** the deeper content checks run in Part B (B3). Part C's own validation covers existence, size and fingerprints, and Cell 9 then confirms that Part C's output is identical to Part B's validated output.

## Failure Points and Responses

| # | Failure point | Likely impact | Response in the pipeline |
|---|---|---|---|
| F1 | A source PDF is replaced or updated by LHDN, or the wrong year is assumed (the `eBE2025` URL holds **YA 2024** notes) | Outdated relief amounts presented as current (FR5, RAI5) | Cell 3 stops on any SHA-256 mismatch until the new version is reviewed and registered; `applies_to` is read from the document text, not the URL |
| F2 | Chunking cuts an RM amount or separates it from its context; repeated page headers land mid-sentence | Wrong number in an answer (NFR3) | Header removal before chunking; 100-character overlap keeps cut numbers whole in the neighbouring chunk; B3 stops if any RM amount is lost |
| F3 | A PDF has no text layer (scanned document) | No usable text; empty knowledge source | Inspection raises an error when no text can be extracted; OCR would be needed (outside Topic 3) |
| F4 | A source cannot be retrieved automatically (KWSP site bot check; LHDN URL unavailable) | FR2 has no data; pipeline cannot start | Cell 3 stops when a registered file is missing; S03 (KWSP) is recorded as not ingested in the inventory |

F1 and F2 are also shown on [`week3_pipeline_diagram.png`](week3_pipeline_diagram.png).

## Changes from the Lab's Template Code

| Change | Why |
|---|---|
| Cell 2 downloads the public PDFs and holds a source register | Records source identity for FR4/FR5, and makes the run repeatable |
| Cell 3 also checks SHA-256 against the register | A silently changed PDF stops the run instead of mixing rule versions (RAI5) |
| Fixed chunks with overlap, plus header removal | Evidence-based selection (see the tables above) |
| Page start and end recorded instead of `page: None` | FR4 needs a checkable source reference |
| Cell 7 accepts several sources and records relative paths | Both PDFs go through one run, and manifests hold no machine-specific paths |
| `pypdf` pinned to 6.21.4 | A different version could extract text differently and change the checksums |
| `WEEK3_BASE` setting in Cell 1 | Lets the notebook run outside Colab; Colab still uses the lab's default path |

## Requirements Traceability Update

| Objective | Requirement | Evaluation Criterion | Architecture Element | Week 3 Evidence | Status |
|---|---|---|---|---|---|
| O1 | FR1, NFR2 | Answer correctness | Knowledge Source | 198 prepared chunks from S01 and S02 | Data ready for tax reliefs; correctness not yet tested |
| O1 | FR4, RAI2 | Source citation and support | Knowledge Source metadata | Agency, title, year, link and pages on every record; page audit passed | Data ready; citation behaviour not yet tested |
| O2 | FR5, RAI5 | Outdated-information flagging | Year metadata | `applies_to` on every record, read from the document | Data ready; flagging not yet built |
| O3 | NFR3 | Numerical accuracy | Knowledge Source | 0 RM amounts lost in chunking | Partial: covers RM amounts in preparation only |
| O3 | NFR5 | Update time, no code changes | Document Update Process | Repeatable pipeline; new sources are added in the register | **Partial:** adding a source edits the notebook's register, so it is not yet "0 code changes"; update time not measured |
| O1 | FR2, FR3 | Answer correctness | Knowledge Source | None | **Not started:** no KWSP or AKPK data yet |

**Correction to Week 2:** `week2_architecture_decisions.md` says the Knowledge Source keeps "tables and numbers intact". Week 3 shows the numbers survive, but table layout does not: text extraction flattens S01's tables. This should be revisited in Topic 4.

## Reflection

The most important lesson from Week 3 is that a preparation method has to be chosen from evidence on the actual documents, not by default. The lab's paragraph-aware splitter looked like the safer choice for preserving context, but on these LHDN PDFs it performed worst: 22 tiny fragments, 23 numbers cut at chunk boundaries and 3 RM amounts lost. Blank lines in the PDFs fall inside tables and sentences, so they do not mark real paragraphs. Measuring the outcomes that matter for DuitWise MY (whole RM amounts for NFR3, page references for FR4) made the decision clear, and fixed chunks with overlap lost no amounts.

The second lesson is that metadata can be wrong even when it looks official. The `eBE2025` URL suggested YA 2025, but the document itself covers YA 2024. If the year had been taken from the URL, the knowledge source would have presented the wrong year's reliefs as current, which is exactly the risk RAI5 is meant to prevent. Reading the year from the document and fixing each source to a SHA-256 turned this into a checkable rule.

The main limitations carried forward are:
- only LHDN tax documents are prepared, so FR2 (EPF) and FR3 (budgeting) have no data yet;
- table layout is flattened by text extraction, and the Lifestyle relief cap is stored apart from its heading;
- the checks prove that the data is complete and traceable, not that answers built on it will be correct, which needs retrieval and evaluation in later topics.
