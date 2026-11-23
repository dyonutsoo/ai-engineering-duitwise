# Week 3 Data Inventory — DuitWise MY

Version: 1.0
Notebook: [`notebooks/week3_pipeline.ipynb`](../notebooks/week3_pipeline.ipynb)

## Step A1 — From Topic 2 Requirements to Data Needs

| Requirement ID | Needed information / feature | Candidate source | Why usable / constraint |
|---|---|---|---|
| FR1: tax relief categories, caps and conditions | Relief items, RM caps and conditions by year of assessment | S01 and S02 (LHDN) | Issued by the tax authority itself, so it is authoritative. Text-based PDFs, so no OCR needed. |
| FR4 / RAI2: verifiable source references | Agency, document title, link and page for every chunk | Source register + page data from S01 and S02 | Each chunk carries this metadata, and a SHA-256 ties it to one exact file. |
| FR5 / RAI5: state the year, flag outdated rules | Which year each document applies to | Text inside S01 and S02 | The year must be read from the document, because a URL can mislead (see S01). |
| NFR3: exact numbers | RM amounts preserved through preparation | S01 (98 RM amounts), S02 (223 RM amounts) | Amounts are checked after chunking. S01's tables lose some layout when extracted. |
| FR2: EPF rules | EPF accounts, withdrawals, eligibility | S03 (KWSP), **not yet ingested** | KWSP's site shows a bot check, so automated download is not possible; manual retrieval is required. |
| FR3: budgeting and debt | AKPK education content | S04 (AKPK), **not yet ingested** | Web pages rather than PDFs, so Pathway A would need a conversion step first. |

## Step A4 — Source Inventory

| Source ID | Filename / URL | Type and purpose | Version / date / owner | Access / rights | Inspection evidence |
|---|---|---|---|---|---|
| **S01** | `Nota_BE_e.pdf` — https://ef.hasil.gov.my/eBE2025/Pdf/Nota_BE_e.pdf | Unstructured text (PDF). Explains Form BE reliefs, items G1 onwards, for FR1. | **YA 2024** (the document says "Be 2024" and "Tax Schedule Year Of Assessment 2024"). PDF created 2025-02-27. Owner: LHDN. SHA-256 `e4870911…22aa6`. | Public download. Reuse terms not verified. PDF not committed. | 33 pages, 0 empty, 82,201 characters, 98 RM amounts. Sample: G2 Expenses for parents, deduction up to RM8,000. |
| **S02** | `pr-7-2025.pdf` — https://www.hasil.gov.my/wp-content/uploads/pr-7-2025.pdf | Unstructured text (PDF). Public Ruling 7/2025 on allowable deductions, for FR1. | **YA 2025.** Seventh edition, published 5 Dec 2025; updated for Finance Act 2024; replaces PR 4/2024. Owner: LHDN. SHA-256 `5e1ac8b6…02718`. | Public download. Reuse terms not verified. PDF not committed. | 68 pages, 0 empty, 119,367 characters, 223 RM amounts. Sample: 6.11 Lifestyle relief; 6.11.3 sets a maximum of RM2,500. |
| S03 (planned) | `account-restructuring-faq-en` — https://www.kwsp.gov.my/documents/d/guest/account-restructuring-faq-en | PDF for FR2 | Not inspected. Owner: KWSP. | Blocked to automated download by a bot check. Not ingested. | None yet. |
| S04 (planned) | https://www.akpk.org.my/financial-education | Web pages for FR3 | Not inspected. Owner: AKPK. | Not ingested. | None yet. |

## Observed Issues (Step A3)

- **Misleading URL (S01):** the file sits under `eBE2025/` but covers YA 2024. "eBE2025" appears to be the 2025 filing season. A newer file appears to exist at `https://ef.hasil.gov.my/eBE2026/Pdf/Nota_BE_e.pdf`; it was not downloaded or inspected. Adding it would give S01-equivalent notes for YA 2025.
- **Repeated page header (S02):** six header lines appear on nearly every page and land in the middle of sentences. They are removed before chunking.
- **Extraction artefacts (S02):** stray spaces inside words, for example "p ublications" and "magaz ines". These were left as extracted.
- **Table layout (S01):** reliefs are laid out as a table, so a cap can appear away from its item. For example, "restricted to RM2,500" appears after G9(i).
- **Language:** S02 states that it is a translation from the original Bahasa Malaysia text. No Bahasa Melayu source has been ingested yet, so RAI4 (English/BM parity) cannot be tested on this data.
- **Page numbers:** stored page numbers are PDF page positions, not printed page numbers. S02's printed "Page 61 of 65" is PDF page 64.

## Raw vs Prepared Storage

| Artefact | Location | In public repo? |
|---|---|---|
| Raw PDFs | `data/raw/` in the Colab workspace; re-downloadable from the URLs above | No |
| Full prepared text | `data/processed/prepared_text.jsonl`, `data/pipeline_v1/documents/prepared_text.jsonl` | No: contains full document text, and reuse terms are not verified. Held in private storage outside the public repository (the student's local storage), with SHA-256 and record counts documented in [`data/processed/README.md`](../data/processed/README.md) and [`data/pipeline_v1/documents/README.md`](../data/pipeline_v1/documents/README.md). |
| Short preview (3 records per source, 300 characters each) | `data/processed/prepared_text_sample.jsonl` | Yes |
| Lineage manifests | `data/week3_manifest.json`, `data/pipeline_v1/documents/pipeline_manifest.json` | Yes |
