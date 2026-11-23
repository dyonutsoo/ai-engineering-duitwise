# Week 4 Data Quality & Bias Report — DuitWise MY

Audit date: 23 November 2026 · Labels: **Observed** (checked in this audit) · **Inferred risk** (plausible, not demonstrated) · **N.V.** (Not Verified)

## 1. Project and Data Overview

| Field | Response / evidence |
|---|---|
| **Project** | DuitWise MY: document-grounded Q&A on Malaysian tax reliefs, EPF and budgeting for young working adults, with citations and no investment advice |
| **Requirements audited** | **FR1:** tax relief categories, RM caps and conditions per year of assessment (needs relief text and caps per year). **FR4 / RAI2:** a source reference for every answer (needs complete agency, document, year, link and page metadata). |
| **Pathway and output** | Pathway A (PDF). Topic 3 **Part B** output `data/processed/prepared_text.jsonl`, SHA-256 `19ae9f19…c31fc` (restricted: private storage outside the public repo; see [`data/processed/README.md`](../data/processed/README.md)). Manifest: [`data/week3_manifest.json`](../data/week3_manifest.json). |
| **Sources and access** | S01 `Nota_BE_e.pdf` (LHDN, YA 2024) and S02 `pr-7-2025.pdf` (LHDN Public Ruling 7/2025, YA 2025). Public downloads; reuse terms **N.V.** |
| **Population and sample** | **198 chunks** (S01 90, S02 108) and **321 RM-amount occurrences**. V1 and V2 were run on the full population. Quality inspection used a **purposive sample of 15 chunks** covering the reliefs FR1 needs and known problem cases (Appendix A). |
| **Limitations** | The sample is not random, so it does not estimate an error rate. Accuracy is checked against the PDF text layer, not a human reading of the printed rules. FR2 (EPF) and FR3 (budgeting) have **no data**. |

**Checkpoint A1:** without a KWSP source, task T2 and **FR2** fail: the assistant could only answer "not found" or fall back on model memory.

## 2. Five-Dimension Quality Scorecard

| Dimension | Finding | Evidence | Impact | Decision |
|---|---|---|---|---|
| **Completeness** | **Observed:** all 22 S01 relief items (G1–G22) and all detected S02 section 6 headings survive preparation. Every record has every required field, and the shortest chunk has 871 characters. No EPF or budgeting data exists. | Appendix B | FR1 is supported for YA 2024–2025; FR2/FR3 are not | **Pass** (FR1); **Warning** (project) |
| **Consistency** | **Observed:** rules and names differ between years. Parents' relief covers "parents" in YA 2024 but "parents **and grandparents**, incl. vaccination" in YA 2025 (same RM8,000 cap). The same scheme is "SSPN" in S01 and "NESS" in S02. | S01-0042 vs S02-0018; S01-0064 vs S02-0049 | Without year filtering, answers could mix years; a search for "SSPN" misses the YA 2025 rule | **Review** |
| **Accuracy** | **Observed:** in 15/15 sampled chunks, every RM amount and every 6+ letter word also appears on the cited pages when read by a second, independent extractor (PDFKit). 4 words are split by extraction (e.g. "p ublications"). | Appendix A | Amounts are faithful (NFR3); split words may slightly weaken keyword search | **Pass** (minor warning) |
| **Timeliness** | **Observed:** S01 is YA 2024 although its URL says `eBE2025`; S02 is YA 2025; nothing covers YA 2026. Both files are unchanged since Topic 3 (same SHA-256 on 23 Nov 2026). **Inferred risk:** users filing YA 2025 in 2026 could receive YA 2024 notes. | Manifest `source_version`; S01 text "Be 2024" | FR5 / RAI5 year flagging becomes essential | **Warning** |
| **Uniqueness** | **Observed:** 0 duplicate IDs and 0 duplicate chunks; 196/196 neighbouring pairs share exactly the planned 100-character overlap. Contents chunk S01-0001 repeats headings without content. | Appendix B | The overlap is intended; S01-0001 could be retrieved without an answer | **Pass**; S01-0001 **Review** |

## 3. Validation Findings

| Rule | Risk / requirement | Condition | Tested | Result | Action |
|---|---|---|---|---|---|
| **V1** | Unverifiable answers (**FR4 / RAI2**) | Non-empty `source_id`, `source`, `agency`, `title`, `applies_to`, https `url`; `source_sha256` equals the register; `1 ≤ page_start ≤ page_end ≤ page count` | 198 records | **198 pass / 0 fail / 0 N.V.** | Keep as a hard-fail check before indexing |
| **V2** | Chunking cuts an RM amount (**NFR3**; Topic 3 transformation risk) | Every RM amount on a source page appears whole in a chunk whose page range includes that page | 321 amounts | **321 pass / 0 fail / 0 N.V.** | Keep as hard-fail; extend to percentages and ages |

No failures, so no records were removed or quarantined.

## 4. Duplicate, Anomaly and Coverage Findings

**Observed:** no duplicates beyond the planned overlap. Anomalies: the contents chunk S01-0001; the Lifestyle cap (RM2,500) stored apart from its heading in both sources (S01-0053, S02-0054); and a 12-digit number flagged by the privacy scan, which is LHDN's example Tax Identification Number (`IG 102345670800`), not a real person's.

| In-scope case | Expected evidence | Observed evidence / gap | Downstream effect |
|---|---|---|---|
| **Reliefs used by young workers** | Individual, lifestyle, self-education, medical, EPF + life insurance, SOCSO, PRS, sports, EV charging, first-home loan | **Observed:** all 10 present in S02 (YA 2025). First-home loan relief is absent from S01, because it starts in YA 2025 (Appendix C). | Good YA 2025 coverage |
| **Years of assessment** | Current and previous year | **Observed:** YA 2024 = 90 chunks, YA 2025 = 108, **YA 2026 = 0** | YA 2026 (Budget 2026) questions have no source |

Coverage was counted by keyword mentions, which shows a topic is present, not that all its conditions are complete.

## 5. Bias Assessment

**Representation bias at source selection.** S01 is the Form **BE** guide for a "resident individual who **does not carry on business**", and both sources cover residents only.

- **Gap (Observed):** no source covers business income (Form B) or non-residents.
- **Inferred risk:** many young Malaysians earn gig or platform income (e-hailing, delivery, online selling), which is business income filed on Form B under different rules. These users would receive Form BE answers with confident citations, making a wrong fit harder to notice.
- **Control:** add Form B guidance, or have scope control (FR6) ask about business income and state that answers apply to residents without it.

A second gap is language. S02 is a "translation from the original Bahasa Malaysia text", and no Bahasa Melayu source exists, so RAI4 (English/BM parity) cannot be tested. No claim about system fairness is made; there is no retrieval or model yet.

## 6. Privacy, Rights and Governance

| Question | Finding |
|---|---|
| **Provenance and version** | **Observed:** owner LHDN. SHA-256 is recorded in the source register and the manifest, and both PDFs matched it on re-download (23 Nov 2026). |
| **Rights and permissions** | **N.V.** Reuse and redistribution terms were not found; public availability does not confirm permission to republish. |
| **Privacy** | **Observed:** 0 IC numbers, emails or phone numbers in 198 chunks; 1 example TIN. Worked examples use illustrative first names. The PDF author's name in S01 metadata is not in the prepared data. No personal data is needed. |
| **Consent / basis** | Not applicable: public government publications. Consent applies later to user questions (RAI3). |
| **Maintenance** | The project owner reviews sources each tax season. Revalidation is triggered by a SHA-256 change, a new ruling or BE notes, or a budget changing reliefs. |

**Safeguards:** full text and PDFs are kept out of the public repository (only manifests, checksums and 300-character previews are published), and every source is pinned by SHA-256. **Required action:** confirm LHDN's reuse terms before publishing full prepared text.

## 7. Mitigation and Impact on Requirements

| Priority | Improvement | Who / when | Requirements | Residual risk |
|---|---|---|---|---|
| **P1 — Currency** | Add the YA 2025 Form BE notes (`eBE2026`), label S01 as YA 2024 history, map SSPN ↔ NESS | Project owner, before retrieval (Topic 5) | FR1, FR5, RAI5, NFR2 | YA 2026 missing until LHDN publishes it |
| **P2 — Coverage** | Ingest the KWSP account restructuring FAQ (manual download) and audit it with V1/V2 | Project owner, before the proposal | FR2, FR4 | AKPK (FR3) and Form B still missing |

Also outstanding: the rights check, extending V2 beyond RM amounts, and handling contents chunk S01-0001.

## 8. Quality-Gate Decision

**GO WITH CONDITIONS** for the audited scope only: LHDN tax-relief data (S01, S02) supporting **FR1** and **FR4** for **YA 2024–2025**.

**Evidence:**

1. V1: 198/198 records have complete, register-matching source references.
2. V2: 321/321 RM amounts are whole in a chunk covering their page.
3. The 15-chunk sample matched an independent extractor for every amount checked.

**Conditions:** complete P1 (or restrict answers to YA 2025 with YA 2024 clearly labelled) before retrieval; filter by `applies_to`; keep full text private until rights are verified.

**Not covered:** FR2 and FR3 are on **HOLD** with no data, and the Form B group is unrepresented.

**Re-review triggers:** a source SHA-256 change, new LHDN documents, KWSP or AKPK data being added, or retrieval errors traced back to the data.

---

## Appendix A — Inspection Sample (15 chunks, purposive)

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

**Result:** 15/15 match. 26 RM amounts were checked; all appear on the cited pages in the independent PDFKit extraction.

## Appendix B — Population Checks (all 198 records)

| Check | Result |
|---|---|
| Prepared file SHA-256 vs manifest | Match (`19ae9f19…c31fc`) |
| Source PDFs re-downloaded vs register SHA-256 | Both match |
| V1 source reference completeness | 198 / 198 pass |
| V2 RM amounts whole in a covering chunk | 321 / 321 pass |
| Chunk edges found on cited pages | 193 automatic + 5 confirmed manually (page-break straddles) = 198 / 198 |
| Duplicate `record_id` / exact duplicate text | 0 / 0 |
| Planned 100-character overlap between neighbours | 196 / 196 pairs |
| Text length (characters) | min 871, median 1,000, max 1,000 |
| S01 relief items G1–G22 present after preparation | 22 / 22 |
| S02 section 6 headings present after preparation | All detected headings present (6.9 NESS confirmed manually in S02-0049) |
| Privacy scan: IC / email / phone / account-like numbers | 0 / 0 / 0 / 1 (LHDN example TIN) |
| Split-word extraction artefacts | 4 ("p ublications", "magaz ines", "guid e", "expense s") |

**Method:** Python checks over the private prepared file and the re-downloaded PDFs (pypdf 6.21.4, the same version as Topic 3), plus an independent page-text extraction with macOS PDFKit for the sample. No new pipeline or notebook was created; the prepared data was not modified.

## Appendix C — Coverage Counts (keyword mentions in prepared chunks)

| Relief category | S01 (YA 2024) | S02 (YA 2025) |
|---|---:|---:|
| Individual relief (RM9,000) | 1 | 1 |
| Lifestyle | 4 | 11 |
| Self-education fees | 1 | 1 |
| Medical expenses (serious diseases) | 2 | 2 |
| EPF + life insurance | 15 | 13 |
| SOCSO | 6 | 3 |
| PRS / deferred annuity | 7 | 5 |
| Sports | 7 | 10 |
| EV charging | 3 | 10 |
| First-home loan interest | 0 | 8 |

These counts show that a topic is mentioned, not that its rules are complete.
