# DuitWise MY — AI Personal Finance Information Assistant

> Answers young Malaysians' questions about income tax reliefs, EPF (KWSP) accounts and debt management in plain language, grounded in official LHDN, KWSP and AKPK documents with source citations — information only, no investment advice.

## Problem Statement
Many young working Malaysians do not understand which tax reliefs they can claim, how their EPF accounts and withdrawals work, or how to budget and manage debt. The official rules are spread across separate agency websites, written in technical language and updated every year, so people miss reliefs, withdraw savings without understanding the cost, and keep little emergency money. A retrieval-augmented AI assistant can answer their questions in their own words from the official documents and cite the source and year, which keyword search and static FAQs cannot do.

## Evidence of the Problem
- 61% of Malaysians would have difficulty coming up with RM1,000 in an emergency (BNM Financial Capability and Inclusion Survey) — Malay Mail (2024, Nov 17), https://www.malaymail.com/news/money/2024/11/17/malaysians-financial-literacy-surpasses-global-average-but-61pc-still-lack-emergency-savings-says-bnm-deputy-governor/157181
- Only about 36% of active EPF members aged 18–55 had reached their Basic Savings level as at October 2024 — New Straits Times (2024, Dec), https://www.nst.com.my/business/corporate/2024/12/1147217/epf-only-36pct-members-meet-current-basic-savings-benchmark

## Initial Related Work / Existing Approaches
- **Official agency portals** (LHDN, KWSP, AKPK) — https://www.hasil.gov.my/en/individu/pelepasan-cukai/ — authoritative, but fragmented across agencies, technical, and organised by year; no single place to ask a plain-language question.
- **Comparison sites** (RinggitPlus, iMoney) — https://ringgitplus.com — useful articles and calculators, but product-focused with commercial incentives, and not tailored to the user's question.
- **FinanceBench** — Islam et al. (2023), arXiv:2311.11944, https://arxiv.org/abs/2311.11944 — GPT-4-Turbo with retrieval answered incorrectly or refused 81% of sampled financial questions, showing general LLMs are unreliable for finance; but it covers company filings, not Malaysian personal finance.

## Engineering Gap / Limitation
No existing tool lets Malaysians ask plain-language questions about their own tax reliefs, EPF accounts and debt management across official sources at once, and get a grounded answer that cites the current document and year. Portals are fragmented, comparison sites are product-focused, and general chatbots may state wrong amounts or outdated rules.

## Project Objectives
- O1: To design a document-grounded personal finance information assistant based on publicly available official documents from LHDN, KWSP and AKPK.
- O2: To develop the assistant using retrieval-augmented generation, with source and year citations, and with controls that refuse investment or product advice, protect personal data and flag possibly outdated rules.
- O3: To evaluate the assistant on answer correctness, numerical accuracy, citation support, advice refusal, latency and cost, using a defined test set of realistic user questions.

## Target Users
Young working adults in Malaysia (about 20–35), such as fresh graduates and first-time taxpayers; secondarily, university students preparing to enter the workforce.

## Data Sources
- LHDN individual tax reliefs by year of assessment — https://www.hasil.gov.my/en/individu/pelepasan-cukai/
- KWSP account restructuring guide and FAQ — https://www.kwsp.gov.my/en/member/account-centre/account-restructuring
- AKPK financial education (debt management and budgeting basics) — https://www.akpk.org.my/financial-education

> Source documents are used locally for coursework only and are not committed to this repository.

## Repository Structure
```
docs/         requirements, architecture, weekly reports
data/         data card and source list (no copyrighted documents)
src/          application source code
notebooks/    Colab notebooks (from Week 3)
evaluation/   test questions and evaluation results
prompts/      system prompts and prompt versions
```

## Week 1 Deliverables
- [Project scope](docs/week1_project_scope.md) — individual
- [Observation sheet — ChatGPT](docs/week1_observation_sheet.md) — Group 2 (Part A), with [evidence screenshots](docs/evidence/)
- [Conceptual AI system map — ChatGPT](docs/week1_system_map.png) — Group 2 (Part B)

## Week 2 Deliverables
- [Requirements specification](docs/week2_requirements.md) — project framing, scope, FR, NFR, RAI
- [Evaluation criteria](docs/week2_evaluation_criteria.md)
- [V1 architecture diagram](docs/week2_architecture_v1.png) ([editable .drawio](docs/week2_architecture_v1.drawio))
- [Architecture decisions & traceability](docs/week2_architecture_decisions.md)

## Week 3 Deliverables
- [Pipeline notebook](notebooks/week3_pipeline.ipynb) — Pathway A (PDF/TXT): ingest, inspect, prepare, validate, record lineage for ten sources: four LHDN PDFs (YA 2024–2025, English and Bahasa Malaysia), the KWSP EPF account restructuring FAQ and five AKPK pages
- [Data inventory](docs/week3_data_inventory.md)
- [Pipeline diagram](docs/week3_pipeline_diagram.png) ([editable .drawio](docs/week3_pipeline_diagram.drawio))
- [Pipeline decisions](docs/week3_pipeline_decisions.md) — chunking comparison, stage contracts, traceability
- Lineage: [Part B manifest](data/week3_manifest.json), [Part C run manifest](data/pipeline_v1/documents/pipeline_manifest.json), [prepared data preview](data/processed/prepared_text_sample.jsonl)
- Data cards: [Part B prepared data](data/processed/README.md), [Part C executed pipeline output](data/pipeline_v1/documents/README.md)

> Full prepared text and source files are not committed: LHDN's Public Rulings permit one personal copy and prohibit reproduction and distribution, KWSP's terms require EPF's written consent for any use of its content, and LHDN and AKPK reserve all rights. The notebook downloads the public LHDN PDFs, reads the KWSP and AKPK text captures and regenerates the prepared data; the checksums in the manifests identify the exact versions.

## Week 4 — Data Quality & Bias Report
- [Data Quality & Bias Report](docs/week4_data_quality_report.md)
- **Quality-gate decision: GO WITH CONDITIONS** for LHDN tax-relief data (FR1), KWSP data on EPF accounts and Akaun Fleksibel (FR2) and AKPK debt-management data (FR3), all supporting FR4 citations
- Evidence: V1 source references 448/448 pass; V2 RM amounts 666/666 pass; V3 all 654 PDF amounts agree between two independent PDF readers; every text-capture line matches its live page
- Done after the first audit: YA 2025 BE notes, Bahasa Malaysia ruling, KWSP FAQ and five AKPK pages added; Bahasa Malaysia page-number noise removed (73 chunks → 0); 10 split amounts and years repaired with a second PDF reader (rule V3); usage terms confirmed from each publisher
- Scope settled on 29 December 2026 (P1): FR3 now covers debt management and budgeting basics, and FR2 covers EPF accounts and Akaun Fleksibel, to match the data. Other EPF withdrawals (housing, education, health, Hajj) and detailed budgeting are out of scope for V1
- Outstanding actions:
  - P2: add the Bahasa Malaysia KWSP and AKPK pages (RAI4)
  - Map SSPN ↔ NESS, and address users with business income (Form B)

## Week 5 — Model Selection Decision Record
- [Model Selection Decision Record](docs/week5_model_selection_decision_record.md)
- **Decision: PROVISIONAL — adopt IBM Granite 4.2 3B** (`ibm-granite/granite-4.2-3b`, Q4_K_M file), run locally with unchanged weights. Backup: Qwen3.5-4B. The hosted Gemini API was rejected because source passages must stay private.
- Evidence: 10 questions, same conditions for both models. Granite 10/10, Qwen 9/10; no execution errors; no usage fee
- **Not met yet:** p90 latency 8.42 s against the 5 s target (NFR1); the median was 4.58 s
- Files: [notebook](notebooks/week5_model_selection.ipynb), [test set](evaluation/week5_private_eval.json), [results](evaluation/week5_evaluation_results.csv), [scores with reasons](evaluation/week5_review_scores.json), [summary](evaluation/week5_summary.json), [run settings](evaluation/week5_run_config.json), [timings](evaluation/week5_latency_passes.csv)
- V1 is now **English only** (RAI4 deferred), so the Bahasa Malaysia action from Week 4 is on hold
- Outstanding actions:
  - Decide how phone users would reach a model that runs on one computer; V1 is a single-user prototype
  - Topic 6: shorten answers and passages to bring p90 under 5 s, build search, and retest with retrieved passages

## Weekly Progress
| Week | Focus | Deliverable | Status |
|------|-------|-------------|--------|
| W1 | System map + project scope | README + docs | ✅ |
| W2 | Requirements, evaluation criteria, V1 architecture | week2_* docs + architecture diagram | ✅ |
| W3 | V1 data pipeline for ten sources (LHDN, KWSP, AKPK) | Notebook + week3_* docs + manifests | ✅ |
| W4 | Data quality and bias audit — GO WITH CONDITIONS (LHDN, KWSP, AKPK) | week4_data_quality_report.md | ✅ |
| W5 | Model selection: Granite 4.2 3B, provisional (latency target not met) | week5_model_selection_decision_record.md + evaluation + notebook | ✅ |
