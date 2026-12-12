# Systematic Literature Review Research Protocol

## Private and Sovereign Large Language Model Infrastructure: Organisational Adoption, Deployment, and Strategic Autonomy

- **Protocol version:** 1.0 (26 November 2026), as supplied by Talha Naveed Akhter
- **Verification pass:** 26 November 2026 (see Appendix A)
- **Status:** Setup complete. Formal searching has not started. Appendix B amendments approved by the author on 26 November 2026 (v1.1). Appendix C records the zero-cost source substitution (v1.2), directed by the author on 26 November 2026. Appendix D records v1.3 (5 December 2026): external protocol registration removed by author decision, and the search update window extended to 5 December 2026 before formal searching so current candidate developments can be screened under the same criteria.

## 1. Research overview

| Attribute | Decision |
|---|---|
| Research design | Systematic Literature Review (SLR) |
| Primary audience | Cross-industry academic audience |
| Disciplines | AI, computer science, cybersecurity, information systems, management, economics, public policy |
| Evidence | Peer-reviewed research plus evaluated industry and government reports |
| Review period | January 2022 to 26 November 2026, plus relevant foundational work |
| Reporting standard | PRISMA 2020, with PRISMA-S search reporting |
| Primary contribution | Organisational LLM Infrastructure Choice (OLIC) conceptual framework |
| Secondary contribution | Deployment architecture taxonomy and comparative synthesis |

**Research purpose.** To systematically examine why and how organisations adopt privately controlled and sovereign LLM infrastructure, evaluate the technical, economic, security, regulatory, and strategic implications of different deployment architectures, and develop an evidence-grounded framework explaining organisational infrastructure choices.

**Scope boundary.** Commercial enterprises, financial institutions, private equity firms, government agencies, military and defence organisations, healthcare providers, technology companies, and critical infrastructure operators. Included: proprietary models in controlled environments, open-weight models, private cloud, on-premises, hybrid, and air-gapped environments. Private deployment is not assumed to mean open-weight models, and infrastructure ownership is not assumed to guarantee security or sovereignty.

## 2. Research questions

- **RQ1 (Organisational adoption).** What organisational, technological, economic, regulatory, and geopolitical factors influence the adoption of private and sovereign LLM infrastructure?
- **RQ2 (Deployment architectures).** What infrastructure and deployment architectures are used by organisations, and how do they differ in security, performance, cost, scalability, governance, and operational control?
- **RQ3 (Trade-offs and outcomes).** What benefits, limitations, risks, and trade-offs are associated with privately controlled LLM infrastructure compared with externally hosted commercial LLM services?
- **RQ4 (Strategic autonomy and organisational outcomes).** How does organisational control over LLM infrastructure influence data governance, vendor dependence, operational resilience, strategic autonomy, and competitive advantage?

Supporting analytical questions: strongest-requirement industries; data sensitivity vs architecture; open-weight vs proprietary in private deployment; total cost of ownership; capabilities required for secure operation; conditions favouring hybrid over full self-hosting.

## 3. Research objectives

1. Identify principal drivers of organisational private LLM adoption.
2. Establish a consistent taxonomy of LLM deployment architectures.
3. Analyse security, performance, economic, regulatory, and operational trade-offs.
4. Compare adoption patterns across industries.
5. Examine the relationship between infrastructure control and strategic autonomy.
6. Identify unresolved questions and limitations in existing research.
7. Develop the OLIC conceptual framework and propose future empirical research directions.

## 4. Methodological approach

Systematic, transparent, reproducible identification and synthesis. PRISMA 2020 guides reporting; PRISMA-S guides search reporting; neither substitutes for a complete review methodology. Process: database searching, supplementary searching, deduplication, title/abstract screening, full-text screening, quality appraisal, data extraction, thematic synthesis. The protocol is not externally registered. Protocol versions, search dates, strings, and amendments are preserved in the dated version log in this file and the project working files.

## 5. Literature sources and search strategy

Primary databases: Scopus, Web of Science Core Collection, IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, AIS eLibrary. Supplementary: Google Scholar (discovery and citation searching), arXiv (preprints, separately classified), OECD, NIST, Stanford HAI, ENISA, European Commission, national government agencies, and independently verifiable company technical reports/case studies.

Evidence hierarchy: (1) peer-reviewed empirical studies and systematic reviews; (2) peer-reviewed conceptual/technical studies; (3) government/intergovernmental reports; (4) institutional research and documented industry case studies; (5) preprints, separately labelled. Vendor marketing is not independent evidence.

Full database-specific strings, supplementary strings, and the execution log are in `02_Search_Strategy.md`. Do not limit all databases to the exact phrase "sovereign AI"; relevant work is indexed under privacy, enterprise computing, private cloud, and information security.

## 6. Inclusion and exclusion criteria

**Include:** I1 published 1 Jan 2022 to 26 Nov 2026, or relevant foundational work before 2022; I2 explicitly examines LLMs, foundation models, or generative AI; I3 addresses private, controlled, hybrid, sovereign, self-hosted, on-premises, or otherwise organisation-controlled deployment, or directly informs its evaluation; I4 relevant to adoption, deployment, security, governance, economics, or strategic autonomy; I5 covers a relevant organisational/infrastructure context; I6 sufficient methodological, technical, or analytical detail to assess contribution; I7 English or reliable English translation; I8 peer-reviewed publication, qualifying institutional report, documented case study, or relevant preprint.

**Exclude:** E1 purely consumer chatbot research without organisational relevance; E2 traditional NLP unrelated to foundation models/LLM infrastructure; E3 model-training research with no deployment/governance/infrastructure connection; E4 general AI opinion without traceable evidence; E5 promotional vendor content without independent verification; E6 duplicates/superseded records without additional findings; E7 insufficient accessible information to evaluate relevance; E8 outside the research questions.

Do not automatically exclude proprietary models in private environments, open-weight models on third-party clouds, private inference/confidential computing research, API-vs-local comparisons, defence/government infrastructure reports, or technical research informing deployment decisions. A study mentioning privacy or sovereignty without meaningful LLM-infrastructure relevance does not automatically qualify.

## 7. Study selection and quality appraisal

Selection: identification, deduplication (DOI/title/author/metadata, log retained), title/abstract screening, full-text screening with one primary exclusion reason per rejected full text, quality appraisal, final corpus and PRISMA flow. Tools: Zotero, Rayyan, Excel/Google Sheets, R or Python.

Quality appraisal by type: empirical qualitative/quantitative/mixed-methods studies use MMAT or an appropriate equivalent; systematic reviews use AMSTAR 2 where applicable; technical benchmarking papers are assessed on dataset quality, reproducibility, experimental design, and benchmark validity; conceptual papers on theoretical coherence, argument quality, and supporting evidence; government/industry reports on institutional credibility, transparency, methodology, and source traceability. Quality informs interpretation and weighting; it does not automatically remove every limited study. Appraisal instruments are operationalised in `05_Quality_Appraisal.xlsx`.

## 8. Data extraction

One record per included publication; multiple deployment configurations recorded separately where necessary. The full field list (bibliographic, research characteristics, LLM/infrastructure, security/governance, economic/operational, outcomes/contribution) is implemented as the column structure of `03_Master_Literature.xlsx`, with a codebook tab defining each field. Preserve original source wording for important findings in notes with page/section references so every claim stays traceable.

## 9. Evidence synthesis and framework development

Descriptive analysis (year, discipline, industry, geography, architectures, methodologies, security/governance issues; publication counts are not proof of industry adoption), thematic coding (deductive from the predefined theme set, inductive codes allowed), comparative architecture evaluation (commercial API, private cloud, on-premises, hybrid across control, governance, scalability, responsibility, vendor dependence, investment, complexity; qualitative starting assumptions only, replaced by extracted evidence), and OLIC development (extract factors, group into antecedents, decision factors, architecture choices, governance capabilities, outcomes; identify multi-study relationships; compare across industries; formulate propositions; distinguish observed relationships, theoretical propositions, and author interpretation). Working files: `06_Thematic_Synthesis.xlsx`, `07_OLIC_Framework.md`.

## 10. Reproducibility and transparency

Accompanying materials (project working files and manuscript supplement): versioned protocol, database strings, execution dates and counts, exported records subject to licensing, deduplication log, screening decisions and exclusion reasons, PRISMA flow, extraction template, quality records, coding framework, final framework, amendments. Every amendment dated and justified. Rerun the search shortly before manuscript submission.

## 11. Expected contributions

Theoretical: integrated framework linking data sensitivity, regulatory exposure, technical capabilities, economic constraints, and strategic objectives to infrastructure selection. Methodological: reproducible classification and synthesis across AI engineering, cybersecurity, enterprise IS, economics, and public-sector governance. Practical: evidence-based decision framework for commercial, private-cloud, on-premises, or hybrid deployment. The framework must not recommend self-hosting by default; its value is explaining when each architecture is appropriate.

## 12. Limitations and safeguards

Emerging literature may date quickly; terminological fragmentation across disciplines; publication bias (undisclosed defence/finance deployments); vendor evidence may exaggerate benefits and understate costs; strategic-autonomy claims may be conceptual rather than empirical; English-language bias may underrepresent China and other non-English markets; an SLR cannot establish that private deployment causes competitive advantage without appropriate empirical evidence.

---

## Appendix A: Pre-execution verification (26 November 2026)

| # | Checklist item | Verdict | Evidence / action |
|---|---|---|---|
| 1 | Research questions and scope finalised | Pass | RQ1 to RQ4, supporting questions, and scope boundary are explicit in v1.0 |
| 2 | Database selection and supplementary sources documented | Pass, with fix | Seven primary databases plus supplementary sources named. Fix applied in `02_Search_Strategy.md`: platform recorded per database (PRISMA-S item 1) |
| 3 | Search strings pilot-tested | Partial | Web pilot run 26 Nov 2026 against three seed studies (see `02_Search_Strategy.md`). Formal per-database pilot still required once database access is confirmed |
| 4 | Search dates and result counts will be recorded | Pass | Execution-log table created in `02_Search_Strategy.md` (PRISMA-S items 13 and 15) |
| 5 | Inclusion and exclusion criteria fixed | Pass | I1 to I8 and E1 to E8 fixed in v1.0, with eligibility distinctions. One operational gap: "foundational pre-2022" needs a working rule (Appendix B) |
| 6 | Screening and reviewer procedures established | Gap | Stages and tools defined, but reviewer count, independence, calibration, and automation disclosure are not specified (PRISMA 2020 items 8 and 9). Proposed procedure in Appendix B |
| 7 | Quality appraisal methods assigned by publication type | Pass, with fix | MMAT, AMSTAR 2, technical, conceptual, and report appraisal assigned. Fix: add certainty-of-evidence synthesis method (PRISMA 2020 items 15 and 22) |
| 8 | Data extraction template prepared | Pass | Implemented in `03_Master_Literature.xlsx` with codebook |
| 9 | OLIC framework explicitly provisional | Pass | Stated in `07_OLIC_Framework.md`; no proposition is treated as established before synthesis |
| 10 | Protocol versioning planned | Pass | Dated version log maintained in this file. External registration removed by author decision on 5 December 2026 (Appendix D); manuscript will state the protocol was not registered |

PRISMA 2020 requires full search strategies for every source, not one representative example, and the selection and data-collection processes to state reviewer numbers and independence. PRISMA-S adds 16 search-reporting items covering database platforms, exact strategies as run, limits, dates, total records, and deduplication. The working files are structured to capture all of these.

## Appendix B: Amendments v1.1 (approved by the author, 26 November 2026)

1. **Reviewer procedure.** Two reviewers screen independently: Reviewer 1, Talha Naveed Akhter (TNA); Reviewer 2 / second author, Noor Ulain (NU), named by the author on 5 December 2026. Disagreements are resolved by discussion and logged. Pilot calibration on 50 title/abstract records before full screening. Any automation tool used (including AI assistance) is disclosed with its role, per PRISMA 2020 items 8 and 9.
2. **Foundational-work rule.** Pre-2022 items qualify only if they define a concept, architecture, or governance mechanism the post-2022 corpus relies on, and are flagged `foundational = yes` in the master literature file.
3. **Certainty of evidence.** Each thematic finding receives a certainty rating (strong, moderate, limited, unclear) based on number and quality of supporting studies, consistency, and directness to organisational settings, reported per research question.
4. **Search additions from the pilot.** Add supplementary strings for sovereignty-governance work that lacks deployment terminology, confidential computing/private inference, and vendor lock-in/TCO economics; add synonyms "private LLM", "local LLM", "enterprise LLM", "LLM deployment", "data residency" (see `02_Search_Strategy.md`).
5. **Funding and competing interests.** Manuscript will state funding source and competing interests (PRISMA 2020 items 24 to 27 reporting block), even if "none".

## Appendix C: Zero-cost source substitution (v1.2, author direction, 26 November 2026)

The author has no institutional subscriptions and directed that the review cost nothing. Sign-in with a personal Google account does not confer subscription access to Scopus, Web of Science, IEEE Xplore, ACM Digital Library, ScienceDirect, or SpringerLink, so those databases will not be searched. This is a documented deviation from protocol v1.0 section 5, recorded here before any searching, and will be reported in the manuscript as a limitation.

Substituted zero-cost sources (full strategies in `02_Search_Strategy.md` section 9): OpenAlex and Semantic Scholar as the primary multidisciplinary indexes (both free, API-accessible, and reproducible); Crossref for DOI verification and supplementary retrieval; CORE and DOAJ for open-access full texts; arXiv for preprints (separately classified, as in v1.0); Internet Archive Scholar for additional coverage; Google Scholar for supplementary discovery and citation searching (no account required); and the institutional sources already named in v1.0 (OECD, NIST, Stanford HAI, ENISA, European Commission, national agencies). Citation searching (backward and forward) from included studies and the pilot seed set becomes a primary retrieval route to compensate for narrower index coverage.

Consequences to report: subscription-index coverage (especially IEEE/ACM proceedings depth and Scopus citation data) is partially substituted, not replicated. Mitigations: multiple overlapping free indexes, citation chasing, and explicit reporting of every source actually searched with dates and counts, per PRISMA-S. No paywalled full text will be obtained through unauthorised routes; studies whose full text is not legally accessible are recorded as not retrieved with reason E7 applied only where eligibility genuinely cannot be assessed.

## Appendix D: Registration removal and search-window update (v1.3, 5 December 2026)

1. **External registration removed.** By author decision on 5 December 2026, external protocol registration is removed from this review. The manuscript will report that the protocol was not registered and will rely on the dated version log, search execution log, screening log, and supplementary working files for transparency. The earlier registration draft has been withdrawn from the project files.
2. **Search update window extended before formal searching.** Because formal searching and screening have not yet started, the review period end date is extended from 26 November 2026 to 5 December 2026. This keeps the eligibility window current at execution and follows the protocol commitment to rerun/update searching before submission. The start date and all other eligibility criteria are unchanged.
3. **Candidate developments logged, not pre-included.** Two December 2026 model releases were logged as candidate alerts in `02_Search_Strategy.md` section 11 and `03_Master_Literature.xlsx` (Seed_Pilot): Amazon Ergo (1 December 2026) and MiniMax M4 (3 December 2026). Neither is an included study. Each must pass the same deduplication, title/abstract, full-text, and quality-appraisal steps as every other record, with vendor-reported performance claims treated as non-independent evidence.

## Version log

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-11-26 | Protocol as supplied by the author |
| 1.1 | 2026-11-26 | Verification pass; Appendix B amendments approved by the author the same day; second reviewer confirmed available |
| 1.2 | 2026-11-26 | Zero-cost source substitution (Appendix C): subscription databases replaced with free indexes; deviation logged before searching |
| 1.3 | 2026-12-05 | External registration removed by author decision; search update window extended to 5 December 2026 before formal searching; Amazon Ergo and MiniMax M4 logged as candidate alerts only |
