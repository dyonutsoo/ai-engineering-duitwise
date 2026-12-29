# Week 3 Data Inventory — DuitWise MY

Version: 1.3 (S03–S04 added after the Topic 4 audit; S05 KWSP and S06–S10 AKPK added to close the FR2 and FR3 gaps; split amounts and years repaired with a second PDF reader)
Notebook: [`notebooks/week3_pipeline.ipynb`](../notebooks/week3_pipeline.ipynb)

## Step A1 — From Topic 2 Requirements to Data Needs

| Requirement ID | Needed information / feature | Candidate source | Why usable / constraint |
|---|---|---|---|
| FR1: tax relief categories, caps and conditions | Relief items, RM caps and conditions by year of assessment | S01–S04 (LHDN) | Issued by the tax authority itself, so it is authoritative. Text-based PDFs, so no OCR needed. |
| FR2: EPF rules | EPF account structure, contribution split, transfers, Akaun Fleksibel conditions and application channels | S05 (KWSP) | KWSP's own page with a 26-question FAQ. The site blocks automated download, so the page text was captured in a browser. |
| FR3: budgeting basics and debt management | Budgeting, cash flow, warning signs of debt problems, AKPK's free services | S06–S10 (AKPK) | AKPK's own pages; captured the same way as S05. The content is mostly debt management, with budgeting covered briefly. |
| FR4 / RAI2: verifiable source references | Agency, document title, link and page for every chunk | Source register + page data | Each chunk carries this metadata, and a SHA-256 ties it to one exact file. |
| FR5 / RAI5: state the year, flag outdated rules | Which year or version each source applies to | Text inside each source; retrieval date for web pages | The year must be read from the document, because a URL can mislead (see S01). Web pages have no version, so their retrieval date is recorded. |
| FR6: redirect to an appropriate service | AKPK's free advisory and Debt Management Programme | S09, S10 (AKPK) | Lets refusals point users to a real, free service. |
| NFR3: exact numbers | RM amounts preserved through preparation | All sources (666 RM amounts in total) | Amounts are checked after chunking, and every PDF amount is checked against a second reader (V3). |
| RAI4: English / Bahasa Melayu parity | The same rules in both languages | S02 (English) and S04 (Bahasa Malaysia original) | KWSP and AKPK are captured in English only. |

## Step A4 — Source Inventory

| Source ID | Filename / URL | Type and purpose | Version / date / owner | Access / rights | Inspection evidence |
|---|---|---|---|---|---|
| **S01** | `Nota_BE_e_YA2024.pdf` — https://ef.hasil.gov.my/eBE2025/Pdf/Nota_BE_e.pdf | PDF, English. Form BE relief notes (G1–G22), for FR1. | **YA 2024** (the document says "Be 2024"); superseded by S03 for YA 2025. Owner: LHDN. SHA-256 `e4870911…22aa6`. | Public download. LHDN website: All Rights Reserved. Not committed. | 33 pages, 82,201 characters, 98 RM amounts. |
| **S02** | `pr-7-2025.pdf` — https://www.hasil.gov.my/wp-content/uploads/pr-7-2025.pdf | PDF, English. Public Ruling 7/2025 on allowable deductions, for FR1. | **YA 2025**, 5 Dec 2025. Translation of S04. Owner: LHDN. SHA-256 `5e1ac8b6…02718`. | Document terms: one personal copy; reproduction, distribution and modification prohibited. Not committed. | 68 pages, 119,362 characters, 223 RM amounts. |
| **S03** | `Nota_BE_e_YA2025.pdf` — https://ef.hasil.gov.my/eBE2026/Pdf/Nota_BE_e.pdf | PDF, English. Form BE relief notes (G1–G23), for FR1. | **YA 2025**. Owner: LHDN. SHA-256 `587421c8…47222`. | LHDN website: All Rights Reserved. Not committed. | 36 pages, 92,134 characters, 108 RM amounts. |
| **S04** | `ku-7-2025.pdf` — https://www.hasil.gov.my/wp-content/uploads/ku-7-2025.pdf | PDF, Bahasa Malaysia. Ketetapan Umum 7/2025, original of S02, for FR1 and RAI4. | **YA 2025**, 5 Dec 2025. Owner: LHDN. SHA-256 `ff9d0b53…020c0`. | Same terms as S02. Not committed. | 68 pages, 120,184 characters, 225 RM amounts. |
| **S05** | `kwsp_account-restructuring-faq_en.txt` — https://www.kwsp.gov.my/en/member/account-centre/account-restructuring | Web page text capture, English. EPF account restructuring and 26-question FAQ, for FR2. | Rules effective 11 May 2024; retrieved 23 Nov 2026. Owner: KWSP. SHA-256 `ca015a03…a1901`. | KWSP T&C (updated 19 Nov 2026), s.6: no licence to use content without EPF's prior written consent. Not committed. | 13,701 characters, 8 RM amounts; all 134 text lines and 3 image descriptions matched the live page. |
| **S06** | `akpk_planning-your-financial-freedom.txt` — https://www.akpk.org.my/planning-your-financial-freedom | Web page text capture. Debt management benefits, cash flow, budgeting, for FR3. | Retrieved 23 Nov 2026. Owner: AKPK. SHA-256 `4c7d933c…ea8e097`. | AKPK website: All Rights Reserved. Not committed. | 3,836 characters; all lines matched the live page. |
| **S07** | `akpk_debt-management-beware-habits.txt` — https://www.akpk.org.my/debt-management-beware-habits | Web page text capture. Causes and warning signs of over-indebtedness, for FR3. | Retrieved 23 Nov 2026. Owner: AKPK. SHA-256 `00fba4a9…7a3856`. | As S06. Not committed. | All four tab panels captured; all lines matched the live page. |
| **S08** | `akpk_debt-management.txt` — https://www.akpk.org.my/debt-management | Web page text capture. The "3A" debt formula, including developing a budget, for FR3. | Retrieved 23 Nov 2026. Owner: AKPK. SHA-256 `7970f29c…e9592`. | As S06. Not committed. | Testimonials excluded; all kept lines matched the live page. |
| **S09** | `akpk_debt-management-seek-right-help.txt` — https://www.akpk.org.my/debt-management-seek-right-help | Web page text capture. AKPK's three services and an anonymous case study, for FR3 and FR6. | Retrieved 23 Nov 2026. Owner: AKPK. SHA-256 `63128f5e…faa39d`. | As S06. Not committed. | 4 RM amounts; all lines matched the live page. |
| **S10** | `akpk_debt-management-programme.txt` — https://www.akpk.org.my/debt-management-programme | Web page text capture. How the free Debt Management Programme works, for FR3 and FR6. | Retrieved 23 Nov 2026. Owner: AKPK. SHA-256 `cb374481…291918`. | As S06. Not committed. | All seven collapsed steps captured; all lines matched the live page. |

## Observed Issues (Step A3)

- **Misleading URL (S01):** the file sits under `eBE2025/` but covers YA 2024; the YA 2025 notes are under `eBE2026/` (S03). Both are published as `Nota_BE_e.pdf`, so they are stored with year-specific names.
- **Repeated page headers (S02, S04):** six header lines appear on nearly every page and land in the middle of sentences. They are removed before chunking.
- **Bahasa Malaysia page numbers (S04):** "Muka surat N daripada 65" lines were not matched by the English-only page-number rule and remained in 73 of 114 chunks. The rule now matches both languages, and 0 remain.
- **Split amounts and years (S04, S02) — fixed:** pypdf inserts a space inside 4 amounts in S04 ("RM1 2,000", "RM1,0 00", "RM8,0 00", "RM1,4 50") and inside 6 years ("TT 202 1" in S04; five "YA 202 5"-style years in S02). A second reader (pdfminer.six) reads them whole, so each is joined only where pdfminer confirms the joined value; all 10 repairs are logged in the notebook.
- **Browser print-to-PDF is unreliable (S05):** six print-to-PDF saves of the KWSP page repeated bold text four times ("Akaun PersaraanAkaun PersaraanAkaun PersaraanAkaun Persaraan") and each contained only the FAQ answers that happened to be open. They were kept as a reference copy but not used; the page text was captured directly instead.
- **Answers in images (S05):** the answers to Q10 and Q11 continue in illustrations without alt text, so that part is missing. The 75:15:10 contribution split is still covered by Q1 and an image description.
- **Web-page clutter (S06–S10):** navigation, promotions, a hidden mobile copy of one list (S07) and customer testimonials (S08) were excluded during capture; each file's header records what was left out.
- **FR3 coverage:** across the five AKPK pages, "DMP" appears 58 times and "budget" only 3 times. The pages support debt management well and budgeting only briefly.
- **Extraction artefacts:** stray spaces inside words in the PDFs (for example "p ublications", "r awatan"), left as extracted.
- **Page numbers stored:** PDF page positions, not printed page numbers; text captures count as page 1.

## Raw vs Prepared Storage

| Artefact | Location | In public repo? |
|---|---|---|
| Raw PDFs (S01–S04) | `data/raw/` in the Colab workspace; re-downloadable from the URLs above | No |
| Text captures (S05–S10) | Private storage outside the repository (the student's local storage); uploaded to `data/raw/` for each run | No |
| KWSP print-to-PDF saves and T&C | Private storage outside the repository (reference only) | No |
| Full prepared text | `data/processed/prepared_text.jsonl`, `data/pipeline_v1/documents/prepared_text.jsonl` | No: contains full source text under the publishers' terms. SHA-256 and record counts are in [`data/processed/README.md`](../data/processed/README.md) and [`data/pipeline_v1/documents/README.md`](../data/pipeline_v1/documents/README.md). |
| Preview (3 records per source) | `data/processed/prepared_text_sample.jsonl` | Yes: metadata for all sources; 300-character text only for S01 and S03 |
| Lineage manifests | `data/week3_manifest.json`, `data/pipeline_v1/documents/pipeline_manifest.json` | Yes |
