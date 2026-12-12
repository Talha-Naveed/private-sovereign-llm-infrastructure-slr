# PRISMA Flow and Reporting Record

## Private and Sovereign LLM Infrastructure SLR

- **Reporting standards:** PRISMA 2020 (27 items) and PRISMA-S (16 search items)
- **Status:** Identification, deduplication, title/abstract screening, and full-text screening of retrieved reports executed 5-6 December 2026, plus a rerun of blocked sources on 7 December 2026 (OpenAlex partial, CORE newly searched; Semantic Scholar, Internet Archive Scholar, OECD, ENISA still blocked), plus retrieval phase 2 completed 7 December 2026 (all 1,208 not-retrieved rerun reports attempted; 269 recovered and extracted, 258 assessed). Citation searching executed 7 December 2026 (see `citation_search_log_2026-12-07.md`): 5,630 citation records identified, 500 title/abstract screened, 55 new includes. Pre-submission rerun executed 8 December 2026 (see `02_Search_Strategy.md` section 12d): OpenAlex Q1 remainder pages 12-13 retrieved (400 records) before the shared daily budget was exhausted again; Semantic Scholar still blocked (HTTP 429 on the single retry probe); 286 new records screened, 32 assessed at full text, 22 new includes. Counts below trace to `02_Search_Strategy.md` sections 12, 12a, 12c and 12d, `prescreen_results.csv`, `prescreen_results_rerun.csv`, `prescreen_results_rerun2.csv`, `prescreen_results_citation.csv`, `fulltext_results.csv`, `fulltext_results_rerun.csv`, `fulltext_results_rerun2.csv`, `fulltext_results_phase2.csv`, `fulltext_results_citation.csv`, and `04_Screening_Log.xlsx`. Included count is final for the retrieved corpus (1,016); the search itself remains incomplete because blocked sources (OpenAlex remainder, Semantic Scholar) have not been fully rerun before submission and most single-seed citation candidates were not screened (prioritisation, see citation log), so the corpus cannot be claimed exhaustive.

## 1. Flow diagram (counts to be completed)

```mermaid
flowchart TD
    A["Records identified from databases/indexes<br/>DOAJ n=156, Crossref n=77, CORE n=539 partial,<br/>OpenAlex n=3200 partial, Semantic Scholar n=0 blocked,<br/>subscription databases n=0 not searched"] --> C["Records after deduplication<br/>n=3914 (duplicates removed n=1235)"]
    B["Records identified from other sources<br/>arXiv n=1438, Google Scholar n=72 partial,<br/>institutional n=65, candidate alerts n=2,<br/>IA Scholar/OECD/ENISA n=0 blocked"] --> C
    CS["Records identified from citation searching<br/>backward reference DOIs n=4195, OpenAlex<br/>referenced works n=1355, Semantic Scholar<br/>forward citations n=80 (one seed only)"] --> C
    R2["Records identified from pre-submission rerun<br/>OpenAlex Q1 remainder n=400 partial<br/>(pages 12-13; budget exhausted at page 14)"] --> C
    C["Records after deduplication<br/>n=9663 (duplicates removed n=1516)"]
    C --> NS["Citation records not title/abstract screened<br/>n=4963 (prioritisation: 3616 single-seed<br/>backward DOIs + 1246 single-seed OpenAlex<br/>referenced works + 101 unresolvable DOIs)"]
    C --> D["Records screened (title/abstract)<br/>n=4700"]
    D --> E["Records excluded at title/abstract<br/>n=2161"]
    D --> F["Reports sought for retrieval<br/>n=2539"]
    F --> G["Reports not retrieved<br/>n=1241 (1079 prior + 38 citation + 124 rerun2:<br/>10 download failures, 114 never recovered)"]
    F --> H["Reports assessed for eligibility (full text)<br/>n=1298 (1209 prior + 57 citation + 32 rerun2)"]
    H --> I["Reports excluded at full text, with reasons<br/>E1 n=9, E2 n=0, E3 n=18, E4 n=7,<br/>E5 n=7, E6 n=7, E7 n=20, E8 n=214"]
    H --> J["Studies included in review<br/>n=1016 (614 prior + 118 rerun + 207 phase 2 + 55 citation + 22 rerun2)"]
    J --> K["Studies in thematic synthesis<br/>n=1016"]
    J --> L["Studies informing OLIC framework<br/>n=1016"]
```

## 2. Count table (single source of truth)

| Stage | Count | Source of count |
|---|---|---|
| Records identified, Scopus | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, Web of Science | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, IEEE Xplore | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, ACM Digital Library | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, ScienceDirect | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, SpringerLink | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, AIS eLibrary | 0 (not searched) | 02_Search_Strategy.md section 9 zero-cost substitution |
| Records identified, OpenAlex | 3200 (partial) | 02_Search_Strategy.md sections 12, 12a, 12d; HTTP 429 daily budget stopped Q1 pagination twice (7 Dec 2026 at page 12, 8 Dec 2026 at page 14); Q2-Q4 first 200 each |
| Records identified, Semantic Scholar | 0 (blocked) | 02_Search_Strategy.md sections 12, 12a, 12d; HTTP 429 on narrow rerun (7 Dec 2026) and on the single retry probe (8 Dec 2026) |
| Records identified, Crossref | 77 | 02_Search_Strategy.md section 12 |
| Records identified, DOAJ | 156 | 02_Search_Strategy.md section 12 |
| Records identified, CORE | 539 (partial) | 02_Search_Strategy.md section 12a; CORE v3 API works without a key; Q1 partial (429), Q2-Q3 complete, Q4 blocked (429) |
| Records identified, Internet Archive Scholar | 0 (blocked) | 02_Search_Strategy.md sections 12, 12a; Session Verification |
| Records identified, Google Scholar | 72 (partial) | 02_Search_Strategy.md section 12; first-200 depth incomplete |
| Records identified, arXiv | 1438 | 02_Search_Strategy.md section 12 |
| Records identified, institutional sources | 65 | 02_Search_Strategy.md section 12; exact records only |
| Records identified, candidate alerts | 2 | 02_Search_Strategy.md sections 11-12 |
| Records identified, citation searching | 5630 (backward reference DOIs 4195 + OpenAlex referenced works 1355 + Semantic Scholar forward citations 80, one seed only; only the prioritised 500 were screened) | 02_Search_Strategy.md section 12c; citation_search_log_2026-12-07.md |
| Records identified, pre-submission rerun (OpenAlex Q1 remainder) | 400 (partial; pages 12-13) | 02_Search_Strategy.md section 12d |
| Total records identified before deduplication | 11179 | 02_Search_Strategy.md sections 12, 12a, 12c, 12d; dedup_summary.json; dedup_new_batch.json; citation_search_log_2026-12-07.md |
| Duplicates removed | 1516 (1235 database + 114 pre-submission rerun + 167 citation: 130 backward DOIs already in pool, 5 pool duplicates at merge, 32 within-batch duplicates) | 04_Screening_Log.xlsx, Dedup_Log (sheet holds 1,483 itemised rows; the 33 citation-batch within-batch duplicates counted in the run total were not appended — pre-existing gap) |
| Records after deduplication | 9663 | 04_Screening_Log.xlsx, Dedup_Log |
| Records not title/abstract screened (citation prioritisation) | 4963 (3616 single-seed backward DOIs + 1246 single-seed OpenAlex referenced works not metadata-resolved + 101 multi-seed DOIs Crossref could not resolve) | citation_search_log_2026-12-07.md |
| Records in title/abstract screening log | 4700 | 04_Screening_Log.xlsx, TitleAbstract_Screening |
| Records screened (title/abstract) | 4700 | prescreen_results.csv; 04_Screening_Log.xlsx, TitleAbstract_Screening |
| Records excluded (title/abstract) | 2161 | prescreen_results.csv |
| Reports sought / not retrieved | 2539 / 1241 (1079 prior + 38 citation: 37 never recovered, 1 pdf_no_text + 124 pre-submission rerun: 10 download failures, 114 never recovered) | fulltext_manifest.csv; fulltext_manifest_rerun.csv; fulltext_manifest_rerun2.csv; retrieval_resolution.csv; retrieval_resolution_rerun.csv; retrieval_resolution_rerun2.csv; retrieval_phase2_rerun.json; fulltext_results_citation.csv; fulltext_results_rerun2.csv; 04_Screening_Log.xlsx, FullText_Screening |
| Reports assessed (full text) | 1298 (1209 prior + 57 citation + 32 pre-submission rerun) | fulltext_results.csv; fulltext_results_rerun.csv; fulltext_results_rerun2.csv; fulltext_results_phase2.csv; fulltext_results_citation.csv; retrieval_resolution.csv; retrieval_resolution_rerun.csv; retrieval_resolution_rerun2.csv |
| Reports excluded at full text (by E1 to E8) | 282 (E1 9, E3 18, E4 7, E5 7, E6 7, E7 20, E8 214) | fulltext_results.csv; fulltext_results_rerun.csv; fulltext_results_rerun2.csv; fulltext_results_phase2.csv; fulltext_results_citation.csv; retrieval_resolution.csv; retrieval_resolution_rerun.csv; retrieval_resolution_rerun2.csv |
| Studies included | 1016 (614 prior + 118 rerun + 207 phase 2 + 55 citation + 22 pre-submission rerun); final for the retrieved corpus; search incomplete (OpenAlex remainder, Semantic Scholar still blocked; single-seed citation candidates unscreened) | fulltext_results.csv; fulltext_results_rerun.csv; fulltext_results_rerun2.csv; fulltext_results_phase2.csv; fulltext_results_citation.csv; retrieval_resolution.csv; retrieval_resolution_rerun.csv; retrieval_resolution_rerun2.csv; quality_appraisal_results.csv; thematic_coding.csv |
| Studies in synthesis / OLIC | 1016 / 1016 | 06_Thematic_Synthesis.xlsx; 07_OLIC_Framework.md |

If automation tools assist selection, record how many records were excluded by a human and how many by automation, per PRISMA 2020 guidance for automation in selection.

## 3. PRISMA 2020 checklist mapping (manuscript reporting)

| Item | Requirement | Where it will be reported |
|---|---|---|
| 1 | Title identifies the report as a systematic review | Manuscript title |
| 2 | Structured abstract (PRISMA 2020 for Abstracts) | Manuscript abstract |
| 3 | Rationale in context of existing knowledge | Introduction; protocol section 1 |
| 4 | Explicit objectives/questions | RQ1 to RQ4 |
| 5 | Eligibility criteria and synthesis groupings | Protocol section 6 |
| 6 | All information sources and last-searched dates | 02_Search_Strategy.md execution log |
| 7 | Full search strategies for all sources, with filters/limits | 02_Search_Strategy.md |
| 8 | Selection process: reviewers, independence, automation | Protocol Appendix B (pending approval); 04_Screening_Log.xlsx |
| 9 | Data collection process: extractors, independence, missing data | 03_Master_Literature.xlsx codebook |
| 10 | Data items sought (outcomes and other variables) | 03_Master_Literature.xlsx columns |
| 11 | Risk-of-bias / quality assessment methods | 05_Quality_Appraisal.xlsx |
| 12 | Effect measures (where applicable; qualitative synthesis expected) | 06_Thematic_Synthesis.xlsx |
| 13 | Synthesis methods (grouping, tabulation, heterogeneity, sensitivity) | 06_Thematic_Synthesis.xlsx |
| 14 | Reporting-bias assessment | Protocol section 12; synthesis notes |
| 15 | Certainty-of-evidence assessment methods | Protocol Appendix B item 3 (pending approval) |
| 16 | Study selection results with flow diagram and exclusion reasons | This file; 04_Screening_Log.xlsx |
| 17 | Characteristics of included studies | 03_Master_Literature.xlsx |
| 18 | Risk-of-bias results per study | 05_Quality_Appraisal.xlsx |
| 19 | Results per study for relevant outcomes | 03_Master_Literature.xlsx; 06_Thematic_Synthesis.xlsx |
| 20 | Synthesis results | 06_Thematic_Synthesis.xlsx; manuscript |
| 21 | Reporting-bias results | Manuscript |
| 22 | Certainty of evidence per outcome/question | 06_Thematic_Synthesis.xlsx RQ_Evidence_Map |
| 23 | Discussion: interpretation, limitations, implications | Manuscript |
| 24 | Registration and protocol access, amendments | Protocol not registered; dated protocol version log in 01_Research_Protocol.md |
| 25 | Support/funding | Manuscript (state "none" if none) |
| 26 | Competing interests | Manuscript |
| 27 | Availability of data, code, materials | Manuscript supplement / project working files, subject to source licensing |

## 4. PRISMA-S checklist mapping (search reporting)

| Item | Requirement | Where recorded |
|---|---|---|
| 1 | Each database named with platform | 02_Search_Strategy.md section 2 |
| 2 | Multi-database searching on one platform stated | 02_Search_Strategy.md (databases searched individually; confirm at execution) |
| 3 | Study registries listed | None planned; state explicitly in manuscript |
| 4 | Online/print sources browsed, and how | 02_Search_Strategy.md section 4 |
| 5 | Citation searching methods | 02_Search_Strategy.md section 4 |
| 6 | Contacts with authors/experts | None planned; state explicitly |
| 7 | Other search methods | 02_Search_Strategy.md sections 3 to 4 |
| 8 | Full strategies exactly as run | 02_Search_Strategy.md execution log |
| 9 | Limits/restrictions with justification | 02_Search_Strategy.md section 6 |
| 10 | Published search filters cited | None unless recorded in section 6 |
| 11 | Prior strategies adapted/reused cited | None unless recorded in section 6 |
| 12 | Update methods | 02_Search_Strategy.md section 6 |
| 13 | Date of last search per strategy | Execution log |
| 14 | Search peer review | 02_Search_Strategy.md section 8 (none yet) |
| 15 | Total records per source | Execution log; this file section 2 |
| 16 | Deduplication process and software | 02_Search_Strategy.md section 8; 04_Screening_Log.xlsx Dedup_Log |

## 5. Update log

| Date | Change |
|---|---|
| 2026-11-26 | Template created; all counts TBD pending execution |
| 2026-12-05 | External registration removed from reporting plan; protocol will be reported as not registered with dated version log. Amazon Ergo and MiniMax M4 remain candidate alerts only and do not change PRISMA counts until formal screening |
| 2026-12-05 | Partial search execution: arXiv and DOAJ complete; OpenAlex blocked by API daily budget (rerun scheduled); Semantic Scholar capped/rate-limited (narrow-query rerun required). All PRISMA counts remain TBD until identification completes and deduplication runs |
| 2026-12-06 | Completion pass: Crossref supplementary retrieval added 77 records; Google Scholar partial exports added 72 records; institutional exact records added 65; candidate alerts NEWS-01/NEWS-02 added. OpenAlex and Semantic Scholar remained blocked by HTTP 429; IA Scholar, OECD, and ENISA blocked; CORE not searched. Deduplication removed 75 duplicates from 1,810 raw records, leaving 1,735 records in the title/abstract screening log with decisions blank for TNA/NU and 50 records marked for calibration pilot |
| 2026-12-07 | Rerun of blocked sources: OpenAlex partially retrieved (2,800 records; Q1 2,200/4,126 before HTTP 429 daily budget, Q2-Q4 first 200 each; cursor paging past page 1 now needs a free API key, page-based paging used instead); CORE newly searched without a key via v3 API (539 records; Q1 partial, Q2-Q3 complete, Q4 blocked by 429). Semantic Scholar, IA Scholar, OECD, and ENISA still blocked. Deduplication against the existing pool removed 1,160 records, adding 2,179 new records (R1736-R3914); pool now 3,914. Title/abstract pre-screening of the new batch: Include 775, Maybe 598, Exclude 806. Full-text screening: 165 assessed (Include 118, Exclude 47); 1,208 not retrieved (259 download/extract failures + 949 pending, of which 710 unattempted after the phase-1 run was terminated). Included total now 732 (provisional). 03_Master_Literature.xlsx, 05_Quality_Appraisal.xlsx, 06_Thematic_Synthesis.xlsx, 07_OLIC_Framework.md, and manuscript_draft.md were NOT updated with the 118 new includes in this run; that follow-up is pending. |
| 2026-12-07 | Rerun follow-up (same day): 118 rerun includes appraised and coded and merged into quality_appraisal_results.csv / thematic_coding.csv (732 rows each, validated); 03_Master_Literature.xlsx, 05_Quality_Appraisal.xlsx and 06_Thematic_Synthesis.xlsx repopulated for the 732-study corpus; synthesis_summary.md, 07_OLIC_Framework.md and manuscript_draft.md refreshed to 732 counts with no OLIC verdict changes. Retrieval phase 2 launched for the 1,208 not-retrieved rerun reports (routes: Unpaywall, OpenAlex, Crossref, Europe PMC, DOAJ, arXiv, Semantic Scholar, CORE; script resolve_retrieval_phase2.py, checkpoint retrieval_phase2_rerun.json); at this refresh 410 of 1,208 attempted and 100 recovered. First screened batch of 56 recovered reports: 51 assessed (43 include, 8 exclude) recorded in fulltext_results_phase2.csv and 04_Screening_Log.xlsx, with QA/TC in qa_phase2.csv / tc_phase2.csv pending merge; 5 wrong-document retrievals (retrieved PDFs are unrelated 2020 papers from arXiv:2012.11xxx links) recorded as still not retrieved in retrieval_resolution_rerun.csv. |
| 2026-12-07 | Citation searching executed (protocol v1.3 Appendix C compensating route; see `citation_search_log_2026-12-07.md` and 02_Search_Strategy.md section 12c): 25 seeds (top 15 Crossref-cited includes + 10 priority sovereignty/governance/TCO/confidential/systematic-review seeds). Backward: 4,195 distinct reference DOIs extracted from all 939 included texts; only the 449 cited by ≥2 seeds were metadata-resolved (348 via Crossref). OpenAlex referenced_works for the 25 seeds: 1,355 works, only the 109 shared by ≥2 seeds resolved. Forward: OpenAlex `cites:` filter blocked (HTTP 429 shared-IP daily budget); Semantic Scholar forward blocked (429 on 5 of 6 attempts) except R1037 (80 citing papers); Crossref has no `cites` filter. Dedup against the 3,914-record pool (DOI, then normalised title + first author + year) left 500 genuinely new records (R3915-R4414). Title/abstract screening: Include 81, Maybe 14, Exclude 405 (E8 304, E2 91, E3 9, E7 1). Retrieval (lawful OA only): 57 retrieved and extracted (OpenAlex OA PDF 41, arXiv title search 13, arXiv DOI 4; Unpaywall and Europe PMC 0), 38 not retrieved (37 never recovered, 1 pdf_no_text R4063). Full-text screening: 55 include, 2 exclude (both E3). Quality/coding merged: quality_appraisal_results.csv / thematic_coding.csv now 994 rows each; fulltext_results.csv now 1,450 rows; prescreen_results.csv now 4,414 rows. Updated totals: identified 10,779; duplicates removed 1,402; after dedup 9,377; citation records not screened (prioritisation) 4,963; screened 4,414; TA excluded 2,031; sought 2,383; not retrieved 1,117; assessed 1,266; FT excluded 272 (E3 now 17); included 994 (614 + 118 + 207 + 55). Workbooks 03/05/06 updated for the 994-study corpus; synthesis_summary.md and manuscript_submission_draft.md refreshed to 994 with no OLIC verdict changes. Duplicates-removed figure (167 citation) is the sum recorded during the run (130 backward pool duplicates + 5 pool duplicates at merge + 32 within-batch); overlap between the backward-pool group and the merge-stage pool group was not separately verified. |
| 2026-12-07 | Retrieval phase 2 complete and merged: all 1,208 not-retrieved rerun reports attempted; 269 recovered and extracted (A 138, B 94, C 37), 13 pdf_no_text, 926 never recovered. Second screened batch of 213 recovered reports: 207 assessed (164 include, 43 exclude), 6 wrong-document retrievals (arXiv:2012.11xxx traffic-flow/hexaquark papers, plus arXiv:2609.06674v1 Detokenization Leaks for R3593) recorded as still not retrieved. Phase-2 totals: 258 assessed (207 include, 51 exclude), 11 wrong-document retrievals, 13 pdf_no_text. Final counts: sought 2,288; assessed 1,209; excluded 270 (E1 9, E2 0, E3 15, E4 7, E5 7, E6 7, E7 18, E8 207); not retrieved 1,079; included 939 (614 + 118 + 207). quality_appraisal_results.csv / thematic_coding.csv merged to 939 rows each and validated against the included set; fulltext_results.csv updated (94 group-B stale E7 rows corrected in place, 164 phase-2 rows appended; fulltext_results_rerun.csv left untouched as the rerun-phase snapshot). Workbooks 03/05/06 repopulated for 939; synthesis_summary.md, 07_OLIC_Framework.md, manuscript_draft.md refreshed to 939 with no OLIC verdict changes. Included total is final for the retrieved corpus; Semantic Scholar remains blocked, so the search is incomplete. |
| 2026-12-08 | Pre-submission rerun of the still-blocked sources (see `02_Search_Strategy.md` section 12d): OpenAlex probe HTTP 200 (Q1 count 4,136); Q1 remainder pages 12-13 retrieved (400 records), then HTTP 429 daily budget at page 14; Q2-Q4 remainder not attempted. Semantic Scholar still blocked (HTTP 429 on the single retry probe). Deduplication against the 4,414-record pool removed 114 duplicates, adding 286 new records (R4415-R4700); pool now 4,700. Title/abstract pre-screening: Include 123, Maybe 33, Exclude 130. Full-text screening: 156 sought; 32 assessed (Include 22, Exclude 10: E8 7, E7 2, E3 1); 124 not retrieved (10 download failures + 114 never recovered; secondary resolution recovered 2 of 126 attempted). The 22 new includes appraised and coded and merged into quality_appraisal_results.csv / thematic_coding.csv (now 1,016 rows each); 03_Master_Literature.xlsx, 05_Quality_Appraisal.xlsx and 06_Thematic_Synthesis.xlsx repopulated for the 1,016-study corpus; synthesis_summary.md, 07_OLIC_Framework.md (which had not been refreshed for the 994 corpus — this revision moves it from 939 to 1,016), manuscript_submission_draft.md and figures regenerated for 1,016 with no OLIC verdict changes. Metadata correction: R4340's title/year corrected to the real paper ("Ask in the Crowd: Differentially Private LLM Inference via Dummy-Augmented Shuffling", 2026, arXiv:2611.25669v1); no counts change. Updated totals: identified 11,179; duplicates removed 1,516 (sheet holds 1,483 itemised rows — 33 citation-batch within-batch duplicates counted in the run total were not appended, pre-existing gap); after dedup 9,663; screened 4,700; TA excluded 2,161; sought 2,539; not retrieved 1,241; assessed 1,298; FT excluded 282 (E1 9, E3 18, E4 7, E5 7, E6 7, E7 20, E8 214); included 1,016 (614 + 118 + 207 + 55 + 22). The included total remains [PROVISIONAL]: OpenAlex remainder (Q1 pages 14 onward, about 1,536 records; Q2 257, Q3 131, Q4 29 beyond the first 200 each) and Semantic Scholar are still blocked, so a further rerun may add studies. |
