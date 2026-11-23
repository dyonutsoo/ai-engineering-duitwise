# Week 3 Data Inventory — DuitWise MY

Version: 1.1 (S03 and S04 added after the Topic 4 audit)
Notebook: [`notebooks/week3_pipeline.ipynb`](../notebooks/week3_pipeline.ipynb)

## Step A1 — From Topic 2 Requirements to Data Needs

| Requirement ID | Needed information / feature | Candidate source | Why usable / constraint |
|---|---|---|---|
| FR1: tax relief categories, caps and conditions | Relief items, RM caps and conditions by year of assessment | S01–S04 (LHDN) | Issued by the tax authority itself, so it is authoritative. Text-based PDFs, so no OCR needed. |
| FR4 / RAI2: verifiable source references | Agency, document title, link and page for every chunk | Source register + page data from S01–S04 | Each chunk carries this metadata, and a SHA-256 ties it to one exact file. |
| FR5 / RAI5: state the year, flag outdated rules | Which year each document applies to | Text inside each source | The year must be read from the document, because a URL can mislead (see S01). S03 replaces S01 for YA 2025. |
| NFR3: exact numbers | RM amounts preserved through preparation | S01 98, S02 223, S03 108, S04 225 RM amounts | Amounts are checked after chunking. S04 extraction splits 4 amounts (see Observed Issues). |
| RAI4: English / Bahasa Melayu parity | The same rules in both languages | S02 (English) and S04 (Bahasa Malaysia original) | Parallel versions of the same ruling, so answers can be compared across languages. |
| FR2: EPF rules | EPF accounts, withdrawals, eligibility | S05 (KWSP), **not yet ingested** | KWSP's site shows a bot check, so automated download is not possible; manual retrieval is required. |
| FR3: budgeting and debt | AKPK education content | S06 (AKPK), **not yet ingested** | Web pages rather than PDFs, and the site also blocks automated access. |

## Step A4 — Source Inventory

| Source ID | Filename / URL | Type and purpose | Version / date / owner | Access / rights | Inspection evidence |
|---|---|---|---|---|---|
| **S01** | `Nota_BE_e_YA2024.pdf` — https://ef.hasil.gov.my/eBE2025/Pdf/Nota_BE_e.pdf | PDF, English. Form BE relief notes (G1–G22) for FR1. | **YA 2024** (the document says "Be 2024"); superseded by S03 for YA 2025. PDF created 2025-02-27. Owner: LHDN. SHA-256 `e4870911…22aa6`. | Public download. LHDN website notice: All Rights Reserved. PDF not committed. | 33 pages, 0 empty, 82,201 characters, 98 RM amounts. Sample: G2 Expenses for parents, up to RM8,000. |
| **S02** | `pr-7-2025.pdf` — https://www.hasil.gov.my/wp-content/uploads/pr-7-2025.pdf | PDF, English. Public Ruling 7/2025 on allowable deductions, for FR1. | **YA 2025.** Seventh edition, 5 Dec 2025; updated for Finance Act 2024; replaces PR 4/2024. Translation of S04. Owner: LHDN. SHA-256 `5e1ac8b6…02718`. | Public download. The document's own terms permit one personal copy and training use; prohibit systemic reproduction, distribution and modification. PDF not committed. | 68 pages, 0 empty, 119,367 characters, 223 RM amounts. Sample: 6.11.3 Lifestyle cap RM2,500. |
| **S03** | `Nota_BE_e_YA2025.pdf` — https://ef.hasil.gov.my/eBE2026/Pdf/Nota_BE_e.pdf | PDF, English. Form BE relief notes (G1–G23) for FR1. | **YA 2025** (the document says "Form BE for Year of Assessment 2025"). PDF created 2026-02-27. Owner: LHDN. SHA-256 `587421c8…47222`. | Public download. LHDN website notice: All Rights Reserved. PDF not committed. | 36 pages, 0 empty, 92,134 characters, 108 RM amounts. Sample: G2 Expenses for parents **or grandparents**, up to RM8,000. |
| **S04** | `ku-7-2025.pdf` — https://www.hasil.gov.my/wp-content/uploads/ku-7-2025.pdf | PDF, Bahasa Malaysia. Ketetapan Umum 7/2025, original of S02, for FR1 and RAI4. | **YA 2025.** Published 5 Dec 2025. Owner: LHDN. SHA-256 `ff9d0b53…020c0`. | Public download. Same terms as S02, stated in Bahasa Malaysia. PDF not committed. | 68 pages, 0 empty, 120,189 characters, 225 RM amounts. Sample: 6.11 Pelepasan gaya hidup, cap RM2,500. |
| S05 (planned) | `account-restructuring-faq-en` — https://www.kwsp.gov.my/documents/d/guest/account-restructuring-faq-en | PDF for FR2 | Not inspected. Owner: KWSP. | Blocked to automated download by a bot check. Not ingested. | None yet. |
| S06 (planned) | https://www.akpk.org.my/financial-education | Web pages for FR3 | Not inspected. Owner: AKPK. | Blocks automated access. Not ingested. | None yet. |

## Observed Issues (Step A3)

- **Misleading URL (S01):** the file sits under `eBE2025/` but covers YA 2024; the YA 2025 notes are under `eBE2026/` (S03). Both are published as `Nota_BE_e.pdf`, so they are stored with year-specific names.
- **Repeated page headers (S02, S04):** six header lines appear on nearly every page and land in the middle of sentences. They are removed before chunking.
- **Bahasa Malaysia page numbers (S04):** "Muka surat N daripada 65" lines were not matched by the English-only page-number rule and remained in 73 of 114 chunks. The rule now matches both languages, and 0 remain.
- **Split amounts (S04):** pypdf inserts a space inside 4 amounts ("RM1 2,000", "RM1,0 00", "RM8,0 00", "RM1,4 50") and one year ("TT 202 1"). An independent extractor (macOS PDFKit) reads them correctly. All 429 amounts in S01–S03 agree between the two extractors.
- **Extraction artefacts:** stray spaces inside words in both languages (for example "p ublications", "r awatan"). These were left as extracted.
- **Table layout (S01, S03):** reliefs are laid out as a table, so a cap can appear away from its item (for example "restricted to RM2,500" after G9(i)).
- **Page numbers stored:** page numbers are PDF page positions, not printed page numbers. S02's printed "Page 61 of 65" is PDF page 64.

## Raw vs Prepared Storage

| Artefact | Location | In public repo? |
|---|---|---|
| Raw PDFs | `data/raw/` in the Colab workspace; re-downloadable from the URLs above | No |
| Full prepared text | `data/processed/prepared_text.jsonl`, `data/pipeline_v1/documents/prepared_text.jsonl` | No: contains full document text under LHDN's usage terms. Held in private storage outside the public repository (the student's local storage), with SHA-256 and record counts documented in [`data/processed/README.md`](../data/processed/README.md) and [`data/pipeline_v1/documents/README.md`](../data/pipeline_v1/documents/README.md). |
| Preview (3 records per source) | `data/processed/prepared_text_sample.jsonl` | Yes: metadata for all sources; 300-character text only for S01 and S03 |
| Lineage manifests | `data/week3_manifest.json`, `data/pipeline_v1/documents/pipeline_manifest.json` | Yes |
