# Week 3 Pipeline Decisions — DuitWise MY

Version: 1.3 (S03–S04 added and Bahasa Malaysia page numbers removed after the Topic 4 audit; S05 KWSP and S06–S10 AKPK added for FR2 and FR3; split amounts and years repaired with a second PDF reader, and rule V3 added)
Diagram: [`week3_pipeline_diagram.png`](week3_pipeline_diagram.png) (editable source: [`week3_pipeline_diagram.drawio`](week3_pipeline_diagram.drawio))
Notebook: [`notebooks/week3_pipeline.ipynb`](../notebooks/week3_pipeline.ipynb)
Sources: [`week3_data_inventory.md`](week3_data_inventory.md)

## Summary of Decisions

| Item | Decision |
|---|---|
| **Topic 2 requirements** | FR1, FR2, FR3, FR4 / RAI2, FR5 / RAI5, FR6, NFR3, NFR5, RAI4 |
| **Selected sources** | LHDN PDFs S01–S04 (YA 2024–2025, English and Bahasa Malaysia); text captures of KWSP's account restructuring page (S05) and five AKPK pages (S06–S10) |
| **Pathway** | A (PDF/TXT) only. The knowledge source is official PDF documents and web-page text, so no other pathway applies. |
| **Chosen configuration** | Remove repeated page headers and page numbers (English and Bahasa Malaysia), then fixed 1,000-character chunks with 100-character overlap |
| **Accepted limitation** | Chunks can start mid-sentence, and some caps are stored apart from their heading |
| **ETL or ELT** | ETL |
| **Batch or streaming** | Batch |
| **Output location** | `data/processed/prepared_text.jsonl` (Part B), `data/pipeline_v1/documents/` (Part C) |
| **Provenance / access caveat** | LHDN's rulings prohibit reproduction, KWSP requires written consent, and LHDN and AKPK reserve all rights, so full text and source files stay out of the public repo |

## Step B3 — Comparison of Preparation Approaches

The same four PDFs were used for every configuration in the tables below; the six text captures are summarised after them.

- **RM lost:** RM amount occurrences no longer complete in any chunk.
- **Cut numbers:** boundaries falling inside a number.
- **Kept together:** known heading and cap pairs stored in the same chunk, out of 3.

| Configuration | S01 | S02 | S03 | S04 |
|---|---|---|---|---|
| | chunks / <50 / RM lost / cut / kept | chunks / <50 / RM lost / cut / kept | chunks / <50 / RM lost / cut / kept | chunks / <50 / RM lost / cut / kept |
| A. Paragraph-aware 500 (lab default) | 212 / 13 / 1 / 2 / 1 | 294 / 9 / 2 / 21 / 1 | 239 / 13 / 1 / 7 / 1 | 309 / 7 / 3 / 10 / 1 |
| B. Fixed 500 | 163 / 0 / 1 / 5 / 1 | 223 / 0 / 0 / 6 / 1 | 183 / 0 / 4 / 5 / 2 | 232 / 0 / 3 / 9 / 2 |
| C. Paragraph-aware 1,000 + header removal | 111 / 2 / 0 / 1 / 2 | 130 / 2 / 2 / 2 / 1 | 126 / 4 / 0 / 3 / 1 | 130 / 2 / 0 / 5 / 2 |
| D. Fixed 1,000 + header removal | 81 / 0 / 0 / 1 / 2 | 98 / 0 / 0 / 1 / 2 | 91 / 0 / 1 / 2 / 2 | 101 / 0 / 1 / 1 / 2 |
| **E. Fixed 1,000, overlap 100 + header removal** | **90 / 0 / 0 / 0 / 2** | **108 / 0 / 0 / 1 / 2** | **101 / 0 / 0 / 0 / 2** | **112 / 0 / 0 / 0 / 1** |

| Approach / Configuration A | Approach / Configuration B | Observed Evidence | Selected Approach and Trade-off |
|---|---|---|---|
| Paragraph-aware 500 (lab default) | Fixed 1,000, overlap 100, header removal | **A** (all four PDFs): 1,054 chunks, 42 tiny fragments, 7 RM amounts lost, 40 cut numbers. **E:** 411 chunks, no fragments, no RM amounts lost, 1 cut number (still whole in the neighbouring chunk because of the overlap). | **Selected E.** **Benefit:** it is the only configuration that loses no RM amount on all four PDFs, which supports NFR3, and chunk offsets give page references for FR4. **Accepted limitation:** chunks can start mid-sentence and overlap duplicates some text. |

**Text captures (S05–S10):** every configuration loses 0 RM amounts and cuts 0 numbers on these sources, because they are short, clean text. E produces 16 chunks for S05 and 21 for S06–S10, and keeps 5 of 8 probe pairs together (both misses are on AKPK pages S08 and S09). The same configuration is used for all sources so that every chunk has the same size and overlap.

**Why paragraph-aware lost here:** blank lines in these PDFs do not reliably mark paragraphs. They fall inside tables and sentences, which creates tiny fragments, and long sections are still hard-cut at the size limit. This result applies to these four PDFs, not to documents in general.

**Limits of this comparison:**
- "Kept together" uses only 12 hand-picked pairs, so it is a spot-check rather than a quality score.
- In the selected configuration, the Lifestyle relief cap (RM2,500) is stored apart from its heading in all four PDFs, and in S04 the parents relief (6.2) is also split from its cap.
- The RM check compares chunks with the extracted text, so it cannot detect amounts the extractor itself misreads. That is now covered by rule V3, which compares two PDF readers (see Failure Points, F5).
- These figures are measured after the split-amount repair (F5).
- The RM check covers RM amounts only, not percentages or ages.
- None of this measures answer quality, because no retrieval or model exists yet.

## Evidence from the Executed Pipeline

| Check | Result |
|---|---|
| Inputs verified against the source register | S01–S10 checksums match |
| Chunks exported | 448 (S01 90, S02 108, S03 101, S04 112, S05 16, S06–S10 21); 700,634 bytes |
| B3 content checks | Required fields (including `language`) present, record IDs unique, page ranges valid, 0 RM amounts lost |
| Split amounts and years repaired (confirmed by pdfminer) | 10: in S04 "RM1 2,000", "RM1,0 00", "RM8,0 00", "RM1,4 50" and "TT 202 1"; in S02 five years such as "YA 202 5" |
| V3 cross-reader check (pypdf vs pdfminer) | 654 RM amounts on 205 PDF pages, 0 disagreements |
| Cell 6B lineage validation | PASS, 10 records |
| Cell 9 repeatability | PASS |
| Part B vs Part C output | Identical |
| Two local runs from empty folders | Identical. Prepared-output SHA-256: `0bf558217e98cc0530a4159eba4a5b4c87c956dbaec6983a81856eae19d46313` |
| Separate page-reference audit (outside the notebook code) | 411 of 411 PDF records consistent with their pages (4 confirmed by hand because their text runs across a page break); the 37 text-capture records are single-page |

**Where this ran:** the saved notebook outputs come from a local Python run on 29 December 2026 (Cell 1 shows the runtime); a Colab run of this version is still to be made. That rerun hides source passages in the published outputs and gave the same SHA-256. Both readers are pinned (`pypdf==6.21.4`, `pdfminer.six==20250506`), and the previous version gave the same SHA-256 in Colab and locally. PDF text is cached within a run, so Cell 9 repeats the preparation from the same extracted text. Cell 9's check is a repeatability smoke test, not proof of full cross-environment reproducibility.

## Pipeline Workflow (as executed)

| Stage | Notebook cells | What happens |
|---|---|---|
| Source | Cell 2 | Source register: file, agency, title, year, language, URL, expected SHA-256 and usage terms for S01–S10 |
| Ingest | Cells 2–3 | LHDN PDFs retrieved from their official URLs; KWSP and AKPK text captures placed in `data/raw/`; presence and SHA-256 verified for all |
| Inspect | Step A3, Cell 8A | Pages, empty pages, characters, repeated lines, RM amounts and year mentions per source |
| Prepare / transform | Cells 5A1–5A2, 8A | Repeated page headers and page numbers removed; text chunked (fixed 1,000, overlap 100); agency, year, language, link and page range attached |
| Validate | B3, Cells 7, 9 | Required fields, unique IDs, valid page ranges, 0 RM amounts lost, output exists and is non-empty, repeat run identical |
| Store | Cells 5A2, 8A | `data/processed/prepared_text.jsonl` and `data/pipeline_v1/documents/prepared_text.jsonl` |
| Record lineage | Cells 6A–6B, 7 | `data/week3_manifest.json` and `data/pipeline_v1/documents/pipeline_manifest.json` |

## ETL / ELT Decision

**ETL.** Text is extracted and transformed (header removal, chunking, metadata) before the prepared data is stored for the application. V1 has ten small, stable sources and one known target format, so there is no need to load raw data into a warehouse and transform it later. Raw PDFs remain re-downloadable, the text captures are kept privately, and both are verified by checksum, so the transformation can be rerun if the chunking choice changes, as it was when the Bahasa Malaysia page-number rule was added.

## Batch / Streaming Rationale

**Batch.** The sources change rarely: tax documents update around once a year, and rulings occasionally. Nothing needs real-time processing. A rerun when a document changes is enough for NFR5. The checksum check tells the operator when that rerun is needed, but only when the pipeline is run; it does not monitor LHDN's website.

## Step C3 — Stage Contracts

| Stage | Contract / evidence | Failure response |
|---|---|---|
| **Ingest** | All ten sources exist and match the SHA-256 in the source register (Cell 3). Usage terms recorded per source. | Stop for a missing file or changed checksum. |
| **Inspect** | Text is extractable, and page counts, empty pages, repeated lines and RM amounts are reported (Step A3, Cell 8A). | Stop if there is no extractable text (possible OCR need). |
| **Prepare** | The chosen method produces chunks with agency, year, language, link and page fields (Cells 5A2, 8A). | Stop if no chunks are produced. |
| **Validate** | Output exists and is non-empty, with SHA-256 and size recorded. B3 also checks fields, page ranges and RM amounts. | Stop for a missing or empty file, missing fields, or any lost RM amount. |
| **Record lineage** | Each source links to its exact output, with both checksums, the method, the version and the usage terms (Cells 6A, 6B, 7). | Stop on a missing file or checksum mismatch. |

**Note:** the deeper content checks run in Part B (B3). Part C's own validation covers existence, size and fingerprints, and Cell 9 then confirms that Part C's output is identical to Part B's validated output.

## Failure Points and Responses

| # | Failure point | Likely impact | Response in the pipeline |
|---|---|---|---|
| F1 | A source PDF is replaced or updated by LHDN, or the wrong year is assumed (the `eBE2025` URL holds **YA 2024** notes) | Outdated relief amounts presented as current (FR5, RAI5) | Cell 3 stops on any SHA-256 mismatch until the new version is reviewed and registered; `applies_to` is read from the document text, not the URL |
| F2 | Chunking cuts an RM amount or separates it from its context; repeated page headers land mid-sentence | Wrong number in an answer (NFR3) | Header removal before chunking; 100-character overlap keeps cut numbers whole in the neighbouring chunk; B3 stops if any RM amount is lost |
| F3 | A PDF has no text layer (scanned document) | No usable text; empty knowledge source | Inspection raises an error when no text can be extracted; OCR would be needed (outside Topic 3) |
| F4 | A source cannot be retrieved automatically (KWSP and AKPK sites block automated access; LHDN URL unavailable) | FR2 and FR3 have no data; pipeline cannot start | Their pages are captured as text in a browser, verified line by line against the live page, and placed in `data/raw/`; Cell 3 stops when a registered file is missing |
| F5 | The PDF extractor itself misreads text: pypdf splits 4 RM amounts in S04 ("RM8,0 00") and 6 years across S02 and S04 ("YA 202 5") with a space | A wrong amount or year in an answer (NFR3, RAI4, FR5) | **Fixed.** A second reader (pdfminer) reads every PDF page; a split is joined only where pdfminer shows the joined value on that page, every repair is logged, and V3 stops the run if the two readers disagree on any RM amount |
| F6 | A cleaning rule written for one language misses the other ("Muka surat N daripada 65" was not matched) | Page-number noise in 73 of 114 S04 chunks; lower-quality Bahasa Malaysia data | **Fixed.** Page-number rule now matches both languages; 0 remain |
| F7 | A rule designed for multi-page PDFs misfires on another format: on a one-page text capture, every line counts as "repeated on half the pages" | All text of S05–S10 would be deleted as page headers | **Fixed before use.** Header removal only runs on documents with at least 3 pages; S01–S04 output is unchanged |
| F8 | A browser's print-to-PDF of a web page duplicates bold text and captures only open FAQ answers | Garbled, incomplete EPF data | **Avoided.** The KWSP print-to-PDF saves were not used; the page text was captured directly |

F1 and F2 are also shown on [`week3_pipeline_diagram.png`](week3_pipeline_diagram.png).

## Changes from the Lab's Template Code

| Change | Why |
|---|---|
| Cell 2 downloads the public PDFs and holds a source register | Records source identity and usage terms for FR4/FR5, and makes the run repeatable |
| Cell 3 also checks SHA-256 against the register | A silently changed PDF stops the run instead of mixing rule versions (RAI5) |
| Fixed chunks with overlap, plus header and page-number removal | Evidence-based selection (see the tables above) |
| Page start and end recorded instead of `page: None` | FR4 needs a checkable source reference |
| `language` field on every record | RAI4 (English / Bahasa Melayu parity) needs to know each chunk's language |
| `extract_pages` reads `.txt` captures (content after the `---` header) | KWSP and AKPK pages cannot be downloaded as PDFs |
| Header removal only for documents with 3+ pages | Prevents F7 |
| Second PDF reader (pdfminer.six), confirmed repairs and rule V3 | Fixes F5; amounts must agree between two independent readers (NFR3) |
| Cell 7 accepts several sources and records relative paths | All PDFs go through one run, and manifests hold no machine-specific paths |
| `pypdf` pinned to 6.21.4 | A different version could extract text differently and change the checksums |
| `WEEK3_BASE` setting in Cell 1 | Lets the notebook run outside Colab; Colab still uses the lab's default path |

## Requirements Traceability Update

| Objective | Requirement | Evaluation Criterion | Architecture Element | Week 3 Evidence | Status |
|---|---|---|---|---|---|
| O1 | FR1, NFR2 | Answer correctness | Knowledge Source | 411 prepared chunks from S01–S04 | Data ready for tax reliefs (YA 2024–2025); correctness not yet tested |
| O1 | FR4, RAI2 | Source citation and support | Knowledge Source metadata | Agency, title, year, language, link and pages on every record; page audit passed | Data ready; citation behaviour not yet tested |
| O2 | FR5, RAI5 | Outdated-information flagging | Year metadata | `applies_to` on every record; S01 marked as superseded by S03 | Data ready; flagging not yet built |
| O1 | FR7, RAI4 | Language parity | Knowledge Source | S02 (English) and S04 (Bahasa Malaysia) are parallel versions; S04 amounts repaired | Data ready; KWSP and AKPK in English only |
| O3 | NFR3 | Numerical accuracy | Knowledge Source | 0 RM amounts lost in chunking; V3: all 654 PDF amounts agree between two readers | Data ready for RM amounts; percentages and ages not yet checked |
| O3 | NFR5 | Update time, no code changes | Document Update Process | Eight sources added by extending the register | **Partial:** adding a source edits the notebook's register, so it is not yet "0 code changes"; update time not measured |
| O1 | FR2 | Answer correctness | Knowledge Source | S05: 16 chunks covering account structure, contribution split and all 26 FAQ answers | Data ready; correctness not yet tested |
| O1 | FR3 | Answer correctness | Knowledge Source | S06–S10: 21 chunks on debt management and AKPK services | **Partial:** budgeting is covered only briefly |

**Correction to Week 2:** `week2_architecture_decisions.md` says the Knowledge Source keeps "tables and numbers intact". Week 3 shows the numbers survive chunking, but table layout does not: text extraction flattens the BE notes' tables. This should be revisited in later topics.

## Reflection

The most important lesson from Week 3 is that a preparation method has to be chosen from evidence on the actual documents, not by default. The lab's paragraph-aware splitter looked like the safer choice for preserving context, but on these LHDN PDFs it performed worst: across the four sources it produced 42 tiny fragments, cut 40 numbers at chunk boundaries and lost 7 RM amounts. Blank lines in the PDFs fall inside tables and sentences, so they do not mark real paragraphs. Measuring the outcomes that matter for DuitWise MY (whole RM amounts for NFR3, page references for FR4) made the decision clear, and fixed chunks with overlap lost no amounts.

The second lesson is that metadata can be wrong even when it looks official. The `eBE2025` URL suggested YA 2025, but the document itself covers YA 2024. If the year had been taken from the URL, the knowledge source would have presented the wrong year's reliefs as current, which is exactly the risk RAI5 is meant to prevent. Reading the year from the document and fixing each source to a SHA-256 turned this into a checkable rule.

Adding the Bahasa Malaysia ruling after the Topic 4 audit showed a third lesson: a pipeline built and tested on one language can quietly treat another language worse. The page-number rule only knew "Page N of M", so 73 Bahasa Malaysia chunks kept page-number noise, and the extractor splits some Bahasa Malaysia amounts that it reads correctly in English. Both were invisible until the two language versions were compared.

Fixing the split amounts showed why a single extractor is not enough: once a second reader was added, it confirmed the four Bahasa Malaysia amounts and also exposed five split years in the English ruling that no earlier check had noticed. Checking every amount against two independent readers turned a hidden extraction risk into a measurable rule (V3).

Closing the EPF and budgeting gaps added a fourth lesson about formats. The first attempt at the KWSP page, a browser print-to-PDF, repeated bold text four times and missed the collapsed FAQ answers, and a header rule written for long PDFs would have deleted every line of a one-page text capture. Capturing the page text directly, then checking every line against the live page, gave a cleaner and verifiable source.

The main limitations carried forward are:
- FR3 data covers debt management well but budgeting only briefly, and KWSP and AKPK are captured in English only;
- table layout is flattened by text extraction, and some caps are stored apart from their heading;
- amounts are checked by two readers, but other extraction errors in ordinary words (such as "p ublications") remain;
- the checks prove that the data is complete and traceable, not that answers built on it will be correct, which needs retrieval and evaluation in later topics.
