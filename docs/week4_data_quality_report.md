# Week 4 Data Quality & Bias Report — DuitWise MY

Audit date: 23 November 2026 · Version 1.1 (four sources) · Labels: **Observed** (checked in this audit) · **Inferred risk** (plausible, not demonstrated) · **N.V.** (Not Verified)

## 1. Project and Data Overview

| Field | Response / evidence |
|---|---|
| **Project** | DuitWise MY: document-grounded Q&A on Malaysian tax reliefs, EPF and budgeting for young working adults, with citations and no investment advice |
| **Requirements audited** | **FR1:** tax relief categories, RM caps and conditions per year of assessment (needs relief text and caps per year). **FR4 / RAI2:** a source reference for every answer (needs complete agency, document, year, link and page metadata). |
| **Pathway and output** | Pathway A (PDF). Topic 3 **Part B** output `data/processed/prepared_text.jsonl`, SHA-256 `fefeb78d…eed4f` (restricted: private storage outside the public repo; see [`data/processed/README.md`](../data/processed/README.md)). Manifest: [`data/week3_manifest.json`](../data/week3_manifest.json). |
| **Sources and access** | LHDN: S01 BE notes YA 2024, S02 Public Ruling 7/2025 (English), S03 BE notes YA 2025, S04 Ketetapan Umum 7/2025 (Bahasa Malaysia original of S02). Public downloads with stated usage terms (Section 6). |
| **Population and sample** | **411 chunks** (S01 90, S02 108, S03 101, S04 112) and **654 RM-amount occurrences**. V1 and V2 were run on the full population, plus a full cross-extractor check of every RM amount. Quality inspection used a **purposive sample of 20 chunks** covering the reliefs FR1 needs, both languages and known problem cases (Appendix A). |
| **Limitations** | The sample is not random, so it does not estimate an error rate. Accuracy is checked against the PDF text layer (two extractors), not a human reading of the printed rules. FR2 (EPF) and FR3 (budgeting) have **no data**. |

**Checkpoint A1:** without a KWSP source, task T2 and **FR2** fail: the assistant could only answer "not found" or fall back on model memory.

**Changes after the first audit:** S03 (YA 2025 BE notes) and S04 (Bahasa Malaysia ruling) were added, and a page-number defect found in S04 was fixed in the pipeline (Section 4). This report audits the resulting output.

## 2. Five-Dimension Quality Scorecard

| Dimension | Finding | Evidence | Impact | Decision |
|---|---|---|---|---|
| **Completeness** | **Observed:** all relief items survive preparation (S01 G1–G22, S03 G1–G23) and all detected section 6 headings in S02 and S04. Every record has every required field, including `language`. No EPF or budgeting data exists. | Appendix B | FR1 is supported for YA 2024–2025 in both languages; FR2/FR3 are not | **Pass** (FR1); **Warning** (project) |
| **Consistency** | **Observed:** rules and names change between years. G2 covers "parents" in YA 2024 but "parents **or grandparents**" in YA 2025 (S03), with the same RM8,000 cap. The same scheme is "SSPN" in S01 and "NESS" in S02. | S01-0042 vs S03-0046; S01-0064 vs S02-0049 | Without year filtering, answers could mix years; a search for "SSPN" misses the YA 2025 rule | **Review** |
| **Accuracy** | **Observed defect:** pypdf splits **4 of 225 RM amounts** in S04 ("RM1 2,000", "RM1,0 00", "RM8,0 00", "RM1,4 50"); an independent extractor (PDFKit) reads them correctly. All **429** amounts in S01–S03 agree between the two extractors. 20/20 sampled chunks match PDFKit on words and amounts (whitespace-insensitive). | Appendix B; S04-0036, -0038, -0054, -0063 | A Bahasa Malaysia answer could quote a broken amount (NFR3, RAI4) | **Warning** (S04); **Pass** (S01–S03) |
| **Timeliness** | **Observed:** S03 now provides the YA 2025 BE notes; S01 is labelled "YA 2024 (superseded by S03)". S01 and S02 are unchanged since Topic 3 (same SHA-256 on 23 Nov 2026). Nothing covers YA 2026. | Manifest `source_version` | YA 2025 questions are covered; YA 2026 (Budget 2026) questions are not | **Pass** (YA 2025); **Warning** (YA 2026) |
| **Uniqueness** | **Observed:** 0 duplicate IDs and 0 duplicate chunks; 407/407 neighbouring pairs share exactly the planned 100-character overlap. S02 and S04 are the same ruling in two languages, by design. Contents chunks S01-0001 and S03-0001 repeat headings without content. | Appendix B | Retrieval may return the same rule twice (EN and BM); contents chunks could be retrieved without an answer | **Pass**; contents chunks **Review** |

## 3. Validation Findings

| Rule | Risk / requirement | Condition | Tested | Result | Action |
|---|---|---|---|---|---|
| **V1** | Unverifiable answers (**FR4 / RAI2**) | Non-empty `source_id`, `source`, `agency`, `title`, `applies_to`, `language`, https `url`; `source_sha256` equals the register; `1 ≤ page_start ≤ page_end ≤ page count` | 411 records | **411 pass / 0 fail / 0 N.V.** | Keep as a hard-fail check before indexing |
| **V2** | Chunking cuts an RM amount (**NFR3**; Topic 3 transformation risk) | Every RM amount on a source page appears whole in a chunk whose page range includes that page | 654 amounts | **654 pass / 0 fail / 0 N.V.** | Keep as hard-fail; extend to percentages and ages |

**Limit of V2, observed:** V2 compares chunks with pypdf's own extraction, so it passed even though pypdf had already split 4 S04 amounts. Those were found only by the supplementary cross-extractor check (Section 2). No records were removed; the 4 affected S04 chunks are kept and flagged.

## 4. Duplicate, Anomaly and Coverage Findings

**Observed anomalies:**

- **Page-number noise (fixed):** "Muka surat N daripada 65" remained in **73 of 114** S04 chunks, because the page-number rule only matched English. After adding the Bahasa Malaysia pattern, 0 remain (S04 now has 112 chunks).
- **Split amounts (open):** 4 split amounts in S04 (Section 2).
- **Separated caps:** the Lifestyle cap (RM2,500) is stored apart from its heading in all four sources.
- **Example identifier:** the 12-digit number flagged by the privacy scan is LHDN's example Tax Identification Number (`IG 102345670800`) in 5 chunks, not a real person's.

| In-scope case | Expected evidence | Observed evidence / gap | Downstream effect |
|---|---|---|---|
| **Reliefs used by young workers** | Individual, lifestyle, self-education, medical, EPF + life insurance, SOCSO, PRS, sports, EV charging, first-home loan | **Observed:** all 10 present in both YA 2025 English sources (S02, S03). First-home loan relief is absent from S01, because it starts in YA 2025 (Appendix C). | Good YA 2025 coverage |
| **Years of assessment** | Current and previous year | **Observed:** YA 2024 = 90 chunks, YA 2025 = 321, **YA 2026 = 0** | YA 2026 questions have no source |

Coverage was counted by keyword mentions in the English sources, which shows a topic is present, not that all its conditions are complete.

## 5. Bias Assessment

**Pipeline-induced language bias (Observed).** The pipeline was built and tested on English documents, and it treats the Bahasa Malaysia source worse.

- **Source:** the page-number rule knew only "Page N of M", so 73 BM chunks kept page-number noise (now fixed). The extractor also splits 4 BM amounts that it reads correctly in English (open).
- **Potential effect:** Bahasa Malaysia users could get noisier retrieval and wrong amounts, so RAI4 (English/BM parity) would fail even though both languages are "covered".
- **Control:** language-aware cleaning rules (done), a cross-extractor check on every amount before indexing (proposed), and checking BM amounts against S02 until fixed.

**Representation bias at source selection (Observed gap / Inferred risk).** All BE notes cover residents **without business income**, and no source covers Form B or non-residents. Many young Malaysians earn gig or platform income, which is filed on Form B under different rules, so they would receive Form BE answers with confident citations. **Control:** add Form B guidance, or have scope control (FR6) ask about business income and state the limit.

No claim about system fairness is made; there is no retrieval or model yet.

## 6. Privacy, Rights and Governance

| Question | Finding |
|---|---|
| **Provenance and version** | **Observed:** owner LHDN. SHA-256 for all four sources is in the source register and the manifest; S01 and S02 are unchanged since Topic 3. |
| **Rights and permissions** | **Observed:** S02 and S04 state that one print or electronic copy may be made for personal use, professional firms may use them for training only, and "systemic or multiple reproduction, distribution… or modification of the content" is prohibited. S01 and S03 carry no separate terms; the LHDN website states "All Rights Reserved". Use of full text beyond personal coursework is **not permitted without LHDN's permission**. |
| **Privacy** | **Observed:** 0 IC numbers, emails or phone numbers in 411 chunks; 5 example TINs. Worked examples use illustrative first names. PDF author metadata is not in the prepared data. No personal data is needed. |
| **Consent / basis** | Not applicable: public government publications. Consent applies later to user questions (RAI3). |
| **Maintenance** | The project owner reviews sources each tax season. Revalidation is triggered by a SHA-256 change, a new ruling or BE notes, or a budget changing reliefs. |

**Safeguards:** full text and PDFs are kept out of the public repository; the published preview withholds text from both Public Rulings and shows only metadata; every source is pinned by SHA-256. **Required action:** obtain LHDN's written permission before any deployment that serves ruling text to other users.

## 7. Mitigation and Impact on Requirements

| Priority | Improvement | Who / when | Requirements | Residual risk |
|---|---|---|---|---|
| **P1 — S04 accuracy** | Add a cross-extractor amount check as a hard-fail rule (V3), and repair or re-extract the 4 split S04 amounts | Project owner, before retrieval (Topic 5) | NFR3, RAI4, FR1 | Other extraction errors in non-amount text |
| **P2 — Coverage** | Ingest the KWSP account restructuring FAQ (manual download) and audit it with V1/V2 | Project owner, before the proposal | FR2, FR4 | AKPK (FR3) and Form B still missing |

**Completed since the first audit:** YA 2025 BE notes added (S03), Bahasa Malaysia source added (S04), page-number rule fixed, rights confirmed from the documents. **Still outstanding:** an SSPN ↔ NESS terminology map, YA 2026 sources when published, and handling of contents chunks.

## 8. Quality-Gate Decision

**GO WITH CONDITIONS** for the audited scope only: LHDN tax-relief data (S01–S04) supporting **FR1** and **FR4** for **YA 2024–2025**, in English and Bahasa Malaysia.

**Evidence:**

1. V1: 411/411 records have complete, register-matching source references.
2. V2: 654/654 RM amounts are whole in a chunk covering their page.
3. All 429 English amounts agree with an independent extractor; the 20-chunk sample matched it on words and amounts.

**Conditions:**

- S04 amounts are not used in answers without checking them against S02 until P1 is done.
- Retrieval filters by `applies_to`, so YA 2024 notes are labelled as history.
- Full text stays private under LHDN's usage terms.

**Not covered:** FR2 and FR3 are on **HOLD** with no data, and the Form B group is unrepresented.

**Re-review triggers:** a source SHA-256 change, new LHDN documents, KWSP or AKPK data being added, a change of PDF extractor, or retrieval errors traced back to the data.

---

## Appendix A — Inspection Sample (20 chunks, purposive)

| Record | Pages | Why selected | Result vs independent extractor |
|---|---|---|---|
| S01-0001 | 1–2 | Contents page (known duplicate headings) | Match |
| S01-0005 | 2–3 | Form particulars, example TIN | Match |
| S01-0022 | 8–9 | Page-straddling chunk | Match |
| S01-0042 | 15 | G1 individual + G2 parents relief (FR1) | Match, 3 RM amounts |
| S01-0053 | 19 | G9 lifestyle relief (FR1) | Match, 2 RM amounts |
| S01-0064 | 22 | SSPN relief (YA 2023–2024 only) | Match, 8 RM amounts |
| S01-0090 | 32 | Last chunk of S01 | Match |
| S02-0001 | 1–2 | Cover / publication data | Match |
| S02-0018 | 12 | 6.2 parents and grandparents (FR1) | Match, 2 RM amounts |
| S02-0048 | 30–31 | Worked-example table | Match, 4 RM amounts |
| S02-0049 | 30–31 | NESS (SSPN under another name) | Match, 1 RM amount |
| S02-0054 | 34 | 6.11 lifestyle relief (FR1) | Match, 1 RM amount |
| S02-0073 | 45 | First-home loan interest, new in YA 2025 | Match, 3 RM amounts |
| S02-0102 | 63–64 | Page-straddling chunk | Match, 2 RM amounts |
| S02-0108 | 68 | Last chunk / appendix | Match |
| S03-0046 | 16–17 | YA 2025 G2 parents or grandparents (FR1) | Match, 3 RM amounts |
| S03-0089 | 31 | YA 2025 G22 first residential property | Match, 1 RM amount |
| S04-0018 | 12 | BM 6.2 parents and grandparents (RAI4) | Match, 1 RM amount |
| S04-0036 | 20–21 | BM worked example with a split amount | Match when spaces are ignored, 4 RM amounts; contains "RM1 2,000" (defect) |
| S04-0057 | 34 | BM 6.11 lifestyle relief (RAI4) | Match, 1 RM amount |

**Result:** 20/20 match; 36 RM amounts checked. The comparison ignores whitespace, so it does not detect split amounts. Those were found by the population token check in Appendix B.

## Appendix B — Population Checks (all 411 records)

| Check | Result |
|---|---|
| Prepared file SHA-256 vs manifest | Match (`fefeb78d…eed4f`); Google Colab run and two local runs identical |
| Source PDFs vs register SHA-256 | All four match |
| V1 source reference completeness | 411 / 411 pass |
| V2 RM amounts whole in a covering chunk | 654 / 654 pass (S01 98, S02 223, S03 108, S04 225) |
| RM amounts, pypdf vs PDFKit, page by page | S01–S03: 429 / 429 agree. S04: 4 amounts split by pypdf on pages 21, 22, 32, 38 |
| Chunk edges found on cited pages | 407 automatic + 4 confirmed manually (page-break straddles) = 411 / 411 |
| Duplicate `record_id` / exact duplicate text | 0 / 0 |
| Planned 100-character overlap between neighbours | 407 / 407 pairs |
| Text length (characters) | min 505, median 1,000, max 1,000 |
| Relief items present after preparation | S01 G1–G22, S03 G1–G23: all present; S02 and S04 detected section 6 headings: all present |
| Language | 299 English, 112 Bahasa Malaysia records |
| "Muka surat N daripada M" lines in chunks | 73 before the fix, 0 after |
| Privacy scan: IC / email / phone / account-like numbers | 0 / 0 / 0 / 5 (LHDN example TIN) |

**Method:** Python checks over the private prepared file and the source PDFs (pypdf 6.21.4, as in Topic 3), plus an independent page-text extraction with macOS PDFKit. No new pipeline was created; the only pipeline change was the Bahasa Malaysia page-number pattern, after which the Week 3 notebook was re-run.

## Appendix C — Coverage Counts (keyword mentions, English sources)

| Relief category | S01 (YA 2024) | S02 (YA 2025) | S03 (YA 2025) |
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

S04 uses Bahasa Malaysia terms, so it is covered by the section-heading check in Appendix B instead. These counts show that a topic is mentioned, not that its rules are complete.
