# Week 4 Data Quality & Bias Report — DuitWise MY

Audit date: 23 November 2026 · Version 1.4 (text corrections on 29 December 2026; checks and decision unchanged) · Labels: **Observed** (checked in this audit) · **Inferred risk** (plausible, not demonstrated) · **N.V.** (Not Verified)

## 1. Project and Data Overview

| Field | Response / evidence |
|---|---|
| **Project** | DuitWise MY: document-grounded Q&A on Malaysian tax reliefs, EPF and budgeting for young working adults, with citations and no investment advice |
| **Requirements audited** | **FR1:** tax relief categories, RM caps and conditions per year of assessment (needs relief text and caps per year). **FR4 / RAI2:** a source reference for every answer (needs complete agency, document, year, link and page metadata). Coverage for FR2 (EPF) and FR3 (budgeting and debt) is also assessed. |
| **Pathway and output** | Pathway A (PDF/TXT). Topic 3 **Part B** output `data/processed/prepared_text.jsonl`, SHA-256 `0bf55821…46313` (restricted: private storage outside the public repo; see [`data/processed/README.md`](../data/processed/README.md)). Manifest: [`data/week3_manifest.json`](../data/week3_manifest.json). |
| **Sources and access** | LHDN PDFs S01–S04 (BE notes YA 2024 and YA 2025; Public Ruling 7/2025 in English and Bahasa Malaysia). Web-page text captures: S05 KWSP account restructuring FAQ, S06–S10 five AKPK pages. Usage terms in Section 6. |
| **Population and sample** | **448 chunks** (LHDN 411, KWSP 16, AKPK 21) and **666 RM-amount occurrences**. V1 and V2 were run on the full population, plus a cross-extractor check of every PDF amount and a line-by-line check of every text capture against its live page. Quality inspection used a **purposive sample of 20 chunks** covering FR1–FR3, both languages and known problem cases (Appendix A). |
| **Limitations** | The sample is not random, so it does not estimate an error rate. Accuracy is checked against the PDF text layer and live web pages, not a human reading of the rules. Web pages have no version number; their retrieval date is used instead. |

**Checkpoint A1:** if a source were missing, the matching task fails: without S05, task T2 (EPF) could only answer "not found"; without S06–S10, T3 (budgeting and debt) and the FR6 redirect to AKPK would have nothing to cite.

**Changes since the first audit:** S03 (YA 2025 BE notes) and S04 (Bahasa Malaysia ruling) were added and an S04 page-number defect fixed; then S05 (KWSP) and S06–S10 (AKPK) were added to close the FR2 and FR3 gaps; finally the S04 split amounts were repaired using a second PDF reader, which also found and repaired five split years in S02.

**Corrections in version 1.4:** the SSPN/NESS finding (Section 2), the missing EPF eligibility rules (Sections 2 and 4), the published-text statement (Section 6) and the FR3 HOLD reference (Section 8). V1 has been English only since 25 November 2026, so S04 is set aside and P2 is on hold. P1 was closed on 29 December 2026 by narrowing FR3, and FR2 was narrowed in the same way.

## 2. Five-Dimension Quality Scorecard

| Dimension | Finding | Evidence | Impact | Decision |
|---|---|---|---|---|
| **Completeness** | **Observed:** all relief items survive preparation (S01 G1–G22, S03 G1–G23, all detected section 6 headings in S02 and S04), and all 26 KWSP FAQ answers are present. Every record has every required field. **Gaps:** the second half of KWSP answers Q10 and Q11 is in images without alt text; the KWSP page names the Akaun Sejahtera withdrawals (housing, education, health, Hajj, age 50) without their eligibility rules; and AKPK covers budgeting only briefly ("budget" appears 3 times, "DMP" 58 times). | Appendix B | FR1 is supported; FR2 is supported for account structure and Akaun Fleksibel, not for other withdrawals' eligibility; FR3 is supported for debt management, only partly for budgeting | **Pass** (FR1; FR2 accounts and Akaun Fleksibel); **Warning** (FR2 other withdrawals; FR3) |
| **Consistency** | **Observed:** rules change between years, and names differ between documents. G2 covers "parents" in YA 2024 but "parents **or grandparents**" in YA 2025 (S03), with the same RM8,000 cap. The same scheme is "SSPN" in the BE notes (S01 and S03) but "NESS" in the English ruling (S02). | S01-0042 vs S03-0046; S03-0069 vs S02-0049 | Without year filtering, answers could mix years; a search for "SSPN" finds the BE notes but misses the ruling | **Review** |
| **Accuracy** | **Observed defect, fixed:** pypdf split 4 RM amounts in S04 ("RM1 2,000", "RM8,0 00"…) and 6 years in S02 and S04 ("YA 202 5"). A second reader (pdfminer) reads them whole, so each was joined only where pdfminer confirms it (10 repairs, logged). After repair, all 654 PDF amounts agree between the two readers (V3), and every line of the six text captures matched its live page (298 lines, 3 image descriptions). | Appendix B; S04-0036 | Without the fix, a Bahasa Malaysia answer could quote a broken amount, and a year could be misread (NFR3, RAI4, FR5) | **Pass** |
| **Timeliness** | **Observed:** S03 provides the YA 2025 BE notes; S01 is labelled "superseded by S03". KWSP rules are effective 11 May 2024 and AKPK pages are current at retrieval (23 Nov 2026). Nothing covers YA 2026. | Manifest `source_version` | YA 2025 and current EPF/AKPK questions are covered; web pages can change without notice | **Pass**; **Warning** (YA 2026, web changes) |
| **Uniqueness** | **Observed:** 0 duplicate IDs and 0 duplicate chunks; 438/438 neighbouring pairs share exactly the planned 100-character overlap. S02 and S04 are the same ruling in two languages, by design. A hidden mobile copy of one AKPK list was excluded at capture. | Appendix B | Retrieval may return the same rule twice (EN and BM) | **Pass** |

## 3. Validation Findings

| Rule | Risk / requirement | Condition | Tested | Result | Action |
|---|---|---|---|---|---|
| **V1** | Unverifiable answers (**FR4 / RAI2**) | Non-empty `source_id`, `source`, `agency`, `title`, `applies_to`, `language`, https `url`; `source_sha256` equals the register; valid page range | 448 records | **448 pass / 0 fail / 0 N.V.** | Keep as a hard-fail check before indexing |
| **V2** | Chunking cuts an RM amount (**NFR3**; Topic 3 transformation risk) | Every RM amount in a source appears whole in a chunk covering its page | 666 amounts | **666 pass / 0 fail / 0 N.V.** | Keep as hard-fail; extend to percentages and ages |
| **V3** (added) | The extractor itself misreads an amount (**NFR3**) | On every PDF page, the RM amounts read by pypdf (after confirmed repairs) equal those read by pdfminer | 654 amounts on 205 pages | **654 pass / 0 fail / 0 N.V.** | Hard-fail in the notebook (Step B3) |

**Limit of V2, observed:** V2 compares chunks with the extracted source text, so it passed even though pypdf had already split 4 S04 amounts. A cross-extractor check found them, which led to rule V3 and the confirmed repair. No records were removed.

## 4. Duplicate, Anomaly and Coverage Findings

**Observed anomalies:**

- **Page-number noise (fixed):** "Muka surat N daripada 65" remained in 73 of 114 S04 chunks; after adding the Bahasa Malaysia pattern, 0 remain.
- **Header rule on one-page sources (fixed before use):** the repeated-header rule would have deleted every line of a one-page text capture; it now runs only on documents with 3 or more pages.
- **Print-to-PDF artefacts (avoided):** browser PDF saves of the KWSP page repeated bold text four times and missed collapsed FAQ answers, so they were not used.
- **Split amounts and years (fixed):** 4 amounts in S04 and 6 years in S02/S04, repaired only where a second reader confirms the joined value (Section 2).
- **Separated caps:** the Lifestyle cap (RM2,500) is stored apart from its heading in all four LHDN PDFs.
- **Example identifier:** the 12-digit number flagged by the privacy scan is LHDN's example Tax Identification Number (`IG 102345670800`), not a real person's.

| In-scope case | Expected evidence | Observed evidence / gap | Downstream effect |
|---|---|---|---|
| **EPF questions from young workers (FR2)** | Account structure, contribution split, Akaun Fleksibel withdrawal rules, application channels | **Observed:** S05 covers all of these in 16 chunks (75:15:10 split, RM50 minimum, under-55 condition, 3 working days payment). Q10/Q11 illustrations missing. **Gap:** no eligibility rules for housing, education, health or Hajj withdrawals. | Account and Akaun Fleksibel questions are answerable with citations; other withdrawal questions should get "not found" |
| **Years of assessment (FR1)** | Current and previous year | **Observed:** YA 2024 = 90 chunks, YA 2025 = 321, **YA 2026 = 0** | YA 2026 questions have no source |

Coverage was assessed by keyword and FAQ presence, which shows that a topic is covered, not that every condition is complete.

## 5. Bias Assessment

**Pipeline-induced language bias (Observed).** The pipeline was built and tested on English documents, and it treats the Bahasa Malaysia source worse.

- **Source:** the page-number rule knew only "Page N of M", so 73 BM chunks kept page-number noise, and the extractor split 4 BM amounts (both now fixed). KWSP and AKPK were captured in English only.
- **Potential effect:** Bahasa Malaysia users could get noisier retrieval, wrong amounts and no EPF or AKPK sources in their language, so RAI4 (English/BM parity) would fail.
- **Control:** language-aware cleaning (done), a second PDF reader with confirmed repairs and rule V3 (done), and adding the Bahasa Malaysia versions of the KWSP and AKPK pages (proposed).

**Representation bias at source selection (Observed gap / Inferred risk).** The BE notes cover residents **without business income**; no source covers Form B or non-residents. Many young Malaysians earn gig or platform income, filed on Form B under different rules, so they would receive Form BE answers with confident citations. **Control:** add Form B guidance, or have scope control (FR6) ask about business income and state the limit.

No claim about system fairness is made; there is no retrieval or model yet.

## 6. Privacy, Rights and Governance

| Question | Finding |
|---|---|
| **Provenance and version** | **Observed:** owners LHDN, KWSP and AKPK. SHA-256 for all ten sources is in the register and manifest. Web captures record their URL, retrieval date and what was excluded in a file header. |
| **Rights and permissions** | **Observed:** LHDN rulings (S02, S04) allow one personal copy and prohibit reproduction, distribution and modification. KWSP's Terms & Conditions (updated 19 Nov 2026) give no licence to use content without EPF's **prior written consent**. LHDN (S01, S03) and AKPK (S06–S10) state "All Rights Reserved". Use beyond private coursework is **not permitted without permission**. |
| **Privacy** | **Observed:** 0 IC numbers, emails or phone numbers in 448 chunks; 5 example TINs. AKPK customer testimonials (personal debt stories) were **excluded** at capture; one anonymous AKPK case study is kept. No personal data is needed. |
| **Consent / basis** | Not applicable: public institutional publications. Consent applies later to user questions (RAI3). |
| **Maintenance** | The project owner reviews sources each tax season and re-captures web pages before each release. Revalidation is triggered by a SHA-256 change, new LHDN documents, a budget changing reliefs, or a change on the KWSP or AKPK pages. |

**Safeguards:** full text and source files are kept out of the public repository; the published preview shows short extracts (300 characters) only for the BE notes and withholds text for the rulings, KWSP and AKPK; the notebook's saved outputs also showed short passages from all ten sources until 29 December 2026, when they were replaced with counts and fingerprints (earlier commits still contain them); every source is pinned by SHA-256. **Required action:** obtain written consent from EPF (and permission from LHDN and AKPK) before any deployment that serves their content to other users.

## 7. Mitigation and Impact on Requirements

| Priority | Improvement | Who / when | Requirements | Residual risk |
|---|---|---|---|---|
| **P1 — FR3 scope (done, 29 December 2026: narrowed)** | Either narrow FR3 to "budgeting basics and debt management" to match AKPK's content, or add a dedicated budgeting source | Project owner, before the proposal | FR3 | Detailed budgeting questions get "not found" until a source is added |
| **P2 — Language parity** | Capture the Bahasa Malaysia versions of the KWSP and AKPK pages through the same verified process | Project owner, before retrieval (Topic 5) | RAI4, FR2, FR3 | Other extraction errors in ordinary words (e.g. "p ublications") |

**Completed since the first audit:** YA 2025 BE notes (S03), Bahasa Malaysia ruling (S04), KWSP EPF FAQ (S05), AKPK debt and financial-planning pages (S06–S10), page-number and header-rule fixes, split amounts and years repaired with a second PDF reader (rule V3), rights confirmed from each publisher. **Still outstanding:** an SSPN ↔ NESS terminology map, Form B guidance, and YA 2026 sources when published.

## 8. Quality-Gate Decision

**GO WITH CONDITIONS** for the audited scope: LHDN tax-relief data (S01–S04) for **FR1** (YA 2024–2025, English and Bahasa Malaysia), KWSP data (S05) for **FR2**, and AKPK data (S06–S10) for **FR3 debt management**, all supporting **FR4** citations.

**Evidence:**

1. V1: 448/448 records have complete, register-matching source references.
2. V2: 666/666 RM amounts are whole in a chunk covering their page.
3. V3: all 654 PDF amounts agree between two independent readers after confirmed repairs, and all text-capture lines match their live pages.

**Conditions:**

- V1, V2 and V3 remain hard-fail checks before indexing.
- Retrieval filters by `applies_to`, so YA 2024 notes are labelled as history.
- KWSP and AKPK pages are re-captured and re-verified before each release.
- Full text stays private under the publishers' terms.

**Not covered:** budgeting beyond AKPK's brief guidance, eligibility for EPF withdrawals other than Akaun Fleksibel, and the Form B group. The first two were on **HOLD** or a gap at the audit; since 29 December 2026 they are outside the V1 scope of FR3 and FR2.

**Re-review triggers:** a source SHA-256 change, new LHDN documents, a change on the KWSP or AKPK pages, a change of PDF extractor, or retrieval errors traced back to the data.

---

## Appendix A — Inspection Sample (20 chunks, purposive)

| Record | Pages | Why selected | Result |
|---|---|---|---|
| S01-0001 | 1–2 | Contents page (known duplicate headings) | Match (PDFKit) |
| S01-0005 | 2–3 | Form particulars, example TIN | Match (PDFKit) |
| S01-0042 | 15 | G1 individual + G2 parents relief (FR1) | Match (PDFKit), 3 RM amounts |
| S01-0053 | 19 | G9 lifestyle relief (FR1) | Match (PDFKit), 2 RM amounts |
| S01-0064 | 22 | SSPN relief (YA 2023–2024 only) | Match (PDFKit), 8 RM amounts |
| S02-0001 | 1–2 | Cover / publication data | Match (PDFKit) |
| S02-0018 | 12 | 6.2 parents and grandparents (FR1) | Match (PDFKit), 2 RM amounts |
| S02-0048 | 30–31 | Worked-example table | Match (PDFKit), 4 RM amounts |
| S02-0049 | 30–31 | NESS (SSPN under another name) | Match (PDFKit), 1 RM amount |
| S02-0054 | 34 | 6.11 lifestyle relief (FR1) | Match (PDFKit), 1 RM amount |
| S02-0073 | 45 | First-home loan interest, new in YA 2025 | Match (PDFKit), 3 RM amounts |
| S02-0105 | 65–66 | Page-straddling chunk | Match (PDFKit), 1 RM amount |
| S03-0046 | 16–17 | YA 2025 G2 parents or grandparents (FR1) | Match (PDFKit), 3 RM amounts |
| S03-0089 | 31 | YA 2025 G22 first residential property | Match (PDFKit), 1 RM amount |
| S04-0018 | 12 | BM 6.2 parents and grandparents (RAI4) | Match (PDFKit), 1 RM amount |
| S04-0036 | 21 | BM worked example with a repaired amount | Match (PDFKit), 4 RM amounts; contains "RM12,000", repaired from "RM1 2,000" |
| S04-0057 | 34 | BM 6.11 lifestyle relief (RAI4) | Match (PDFKit), 1 RM amount |
| S05-0012 | 1 | KWSP Q19–Q20: documents and thumbprint thresholds (FR2) | Match (live page), 2 RM amounts |
| S07-0002 | 1 | AKPK warning signs of debt problems (FR3) | Match (live page) |
| S10-0003 | 1 | AKPK DMP payments and end of programme (FR3, FR6) | Match (live page) |

**Result:** 20/20 match; 37 RM amounts checked, each matching a whole PDFKit amount on the cited pages (a strict check that does not ignore spaces).

## Appendix B — Population Checks (all 448 records)

| Check | Result |
|---|---|
| Prepared file SHA-256 vs manifest | Match (`0bf55821…46313`); two local runs from empty folders identical |
| Source files vs register SHA-256 | All ten match |
| V1 source reference completeness | 448 / 448 pass |
| V2 RM amounts whole in a covering chunk | 666 / 666 pass (S01 98, S02 223, S03 108, S04 225, S05 8, S09 4) |
| Split amounts and years repaired (confirmed by pdfminer) | 10: S04 pages 21, 22 (two), 32, 38; S02 pages 20, 31, 36, 41, 44 |
| V3: RM amounts, pypdf (repaired) vs pdfminer, page by page | 654 / 654 agree on 205 pages |
| RM amounts in chunks vs PDFKit (third reader) | 654 / 654 PDFKit amounts whole in a chunk covering their page |
| Text captures vs live pages | S05: 134 lines + 3 image descriptions; S06–S10: 164 lines; all present on the live pages |
| Chunk edges on cited pages (PDFs) | 407 automatic + 4 confirmed manually = 411 / 411 |
| Duplicate `record_id` / exact duplicate text | 0 / 0 |
| Planned 100-character overlap between neighbours | 438 / 438 pairs |
| Language | 336 English, 112 Bahasa Malaysia records |
| "Muka surat N daripada M" lines in chunks | 73 before the fix, 0 after |
| Privacy scan: IC / email / phone / account-like numbers | 0 / 0 / 0 / 5 (LHDN example TIN) |

**Method:** Python checks over the private prepared file and the source files (pypdf 6.21.4 and pdfminer.six 20250506, as in the notebook), an independent page-text extraction with macOS PDFKit, and a line-by-line comparison of each text capture with its live web page in a browser. Pipeline changes in this audit cycle: the Bahasa Malaysia page-number pattern, text-capture reading, the 3-page minimum for header removal, and the second-reader repair with rule V3; the Week 3 notebook was re-run after each.

## Appendix C — Coverage Counts (keyword mentions)

| Relief category (FR1) | S01 (YA 2024) | S02 (YA 2025) | S03 (YA 2025) |
|---|---:|---:|---:|
| Individual relief (RM9,000) | 1 | 1 | 1 |
| Lifestyle | 4 | 11 | 4 |
| Self-education fees | 1 | 1 | 1 |
| Medical expenses (serious diseases) | 2 | 2 | 2 |
| EPF + life insurance | 15 | 13 | 16 |
| SOCSO | 6 | 3 | 7 |
| PRS / deferred annuity | 7 | 5 | 6 |
| Sports | 7 | 10 | 4 |
| EV charging | 3 | 10 | 3 |
| First-home loan interest | 0 | 8 | 4 |

| EPF and budgeting topics (FR2, FR3) | Mentions |
|---|---:|
| S05: Akaun Fleksibel / Akaun Sejahtera / Akaun Persaraan | 58 / 19 / 17 |
| S05: "withdraw" | 68 |
| S06–S10: "DMP" / "Debt Management Programme" | 58 / 9 |
| S06–S10: "cash flow" / "saving" / "budget" | 7 / 6 / 3 |

S04 uses Bahasa Malaysia terms, so it is covered by the section-heading check in Appendix B instead. These counts show that a topic is mentioned, not that its rules are complete.
