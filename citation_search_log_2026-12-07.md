# Citation Search Log — 7 December 2026

SLR: **Private and Sovereign Large Language Model Infrastructure: Organisational
Adoption, Deployment, and Strategic Autonomy** (protocol v1.3, Appendix C).
Backward and forward citation searching was designated a primary compensating
route but had never been executed. This run executed it on the 939-study
included set. Searcher/screener: Muse pre-screening with reasons
(title/abstract, then full text) under the workflow accepted 2026-12-06;
TNA/NU adjudication still open. Zero-cost sources only; lawful open access
only for full-text retrieval. Mailto used for API calls:
`talhanaveed13@gmail.com`.

## 1. Seeds — 25 included studies

Chosen as the top 15 by Crossref `is-referenced-by-count` among the 392
DOI-holding includes, plus 10 priority seeds on sovereignty, governance,
total cost of ownership, confidential computing, and systematic-review
coverage.

Crossref cited counts (top 6): R1436 73, R1345 72, R1037 53, R3422 50,
R1246 37, R3760 34. Full top 15: R1436, R1345, R1037, R3422, R1246, R3760,
R1218 (26), R3717 (22), R3864 (22), R1029 (16), R1612 (16), R1032 (15),
R1298 (15), R1602 (15), R2094 (14). OpenAlex single-work lookups resolved
all 25 seeds (highest cited_by_count: R1436 135, R3422 111, R1037 110,
R1345 99, R1029 76).

## 2. Sources tried, yields, blocks

| Source / route | Identified | Status |
|---|---:|---|
| Backward: reference-list DOIs extracted from `fulltext_texts/` of all 939 included studies | 4,195 distinct DOIs (429 seeds had ≥1 reference DOI; 4,065 not in the 3,914-record pool) | Executed; only the 449 DOIs cited by ≥2 seeds were metadata-resolved via Crossref (348 resolved; 101 errors, mostly 404s and truncated DOIs from PDF text extraction) |
| OpenAlex `referenced_works` for the 25 seeds (single-work GETs) | 1,355 distinct works | Executed; only the 109 shared by ≥2 seeds were metadata-resolved (109/109 OK) |
| Semantic Scholar forward citations | 80 citing papers (R1037 only) | Effectively blocked: HTTP 429 on 5 of 6 attempts; stopped after 2 consecutive 429s; the single success returned R1037's 80 citing papers |
| OpenAlex forward (`filter=cites:` and batch DOI filters) | 0 | **Blocked**: HTTP 429 "Insufficient budget… $0 remaining; resets at midnight UTC" on the shared-IP daily budget. Single-work GETs kept working throughout, but forward searching via OpenAlex was not executed |
| Crossref forward | 0 | **Impossible**: Crossref has no `cites` filter (HTTP 400 validation failure) |
| Google Scholar / Internet Archive Scholar / OECD / ENISA | 0 | Not attempted in this run |

**Total citation records identified: 5,630** (4,195 backward + 1,355 OpenAlex
referenced works + 80 Semantic Scholar forward).

## 3. Prioritisation limit (read before reusing these counts)

Only the prioritised subset was screened:

- 3,616 single-seed backward DOIs were extracted but **not**
  metadata-resolved or screened.
- 1,246 single-seed OpenAlex referenced works were **not** resolved or
  screened.
- 101 multi-seed backward DOIs could not be resolved by Crossref
  (404s/truncated DOIs).

**Citation records not title/abstract screened: 4,963**
(3,616 + 1,246 + 101). These are the main follow-up if citation searching
is extended. Forward searching via OpenAlex and (beyond one seed) Semantic
Scholar also remains blocked on the shared-IP daily budget (resets midnight
UTC); a retry needs a later window or an API key — no key was used or
requested.

## 4. Deduplication

Candidate sets (348 backward-Crossref, 109 OpenAlex-shared, 80 Semantic
Scholar forward) were deduplicated against the 3,914-record pool by DOI
first, then normalised title + first author + year, and within the batch.

- Duplicates removed: **167** (130 backward DOIs already in the pool, 5 pool
  duplicates at merge, 32 within-batch duplicates).
- Genuinely new records: **500 (R3915–R4414)**: backward 348, OpenAlex-shared
  75, Semantic Scholar-forward 77.
- Existing records, IDs, and decisions were not touched.

## 5. Title/abstract screening (500 records)

Abstracts fetched via OpenAlex single GETs for 494 DOI-holding candidates
(493 resolved, 455 with a non-empty abstract); 6 records had no DOI and
were screened on title (+ Semantic Scholar abstract where present).
Rule-based triage first, then manual review of all 132 Include/Maybe
records against abstracts.

| Outcome | n |
|---|---:|
| Include | 81 |
| Maybe | 14 |
| Exclude | 405 (E8 304, E2 91, E3 9, E7 1) |

Screening strictness was consistent with the prior corpus: model-release
reports (Qwen3, Mistral 7B, DeepSeek-V3), training methods (DPO,
Chinchilla, ReAct), capability benchmarks (TeleQnA, Spider2-V, Med-PaLM)
and domain applications without a deployment angle were excluded (E3/E8);
serving, quantization, edge, confidential-computing, and
privacy/governance papers were included. Decisions and rationales are in
`prescreen_results_citation.csv` (also appended to `prescreen_results.csv`,
now 4,414 rows) and in `04_Screening_Log.xlsx` TitleAbstract_Screening.

## 6. Full-text retrieval and screening (95 records sought)

Routes (lawful OA only): OpenAlex `best_oa_location` PDF **41**, arXiv title
search **13**, arXiv DOI **4**; Unpaywall and Europe PMC delivered **0**.
PDFs in `fulltexts/R39xx.pdf`, texts in `fulltext_texts/R39xx.txt`.

| Outcome | n |
|---|---:|
| Retrieved and extracted (>800 chars via pdftotext) | 57 |
| pdf_no_text (R4063) | 1 |
| Never recovered | 37 |
| **Not retrieved (total)** | **38** |

Full-text screening of the 57 assessed: **Include 55, Exclude 2**
(R4275 and R4312, both E3 — DP-SGD optimisation for pre-LLM-era
RoBERTa/GPT-2 models; no RoBERTa/GPT-2-era DP-training work exists in the
prior 939 rationales, checked by grep, supporting the exclusion).
Results are in `fulltext_results_citation.csv` (95 rows: 57 assessed + 38
not-retrieved coded E7 — counted as not retrieved, not as assessed
exclusions) and appended to `fulltext_results.csv` (now 1,450 rows).
Extraction (deployment_type, organisational_context, key_finding) and
appraisal/coding for the 55 new includes use the same approach and
vocabulary as `quality_appraisal_results.csv` / `thematic_coding.csv`.

**New includes (55):** R3926, R3936, R3946, R3950, R3954, R3964, R4002,
R4006, R4016, R4020, R4039, R4054, R4055, R4064, R4065, R4082, R4084, R4097,
R4108, R4151, R4181, R4183, R4185, R4243, R4247, R4265, R4268, R4271, R4277,
R4281, R4284, R4322, R4323, R4327, R4339, R4340, R4342, R4343, R4344, R4346,
R4352, R4363, R4371, R4373, R4374, R4380, R4382, R4387, R4393, R4398, R4401,
R4402, R4408, R4412, R4414.

New study types: technical_system 21, systematic_review 12,
empirical_quantitative 11, conceptual 5, technical_benchmark 4, case_study 2.
New quality ratings: high 6, moderate 45, low 4.

## 7. Updated totals

- Records identified: 10,779 (5,149 database/index + 5,630 citation).
- Duplicates removed: 1,402 (1,235 + 167).
- Records after deduplication: 9,377.
- Citation records not screened (prioritisation): 4,963.
- Title/abstract screened: 4,414; excluded 2,031.
- Reports sought: 2,383; not retrieved 1,117 (1,079 prior + 38 citation);
  assessed at full text 1,266 (1,209 + 57).
- Excluded at full text: 272 (E1 9, E2 0, E3 17, E4 7, E5 7, E6 7, E7 18,
  E8 207).
- **Studies included: 994** (614 prior + 118 rerun + 207 phase 2 + 55
  citation). Quality: high 90, moderate 662, low 242. See
  `08_PRISMA_Flow.md` for the full flow and `synthesis_summary.md` for the
  recomputed synthesis (no OLIC verdict changes: P1 426, P2 hybrid 155 /
  routing 94, P3 autonomy 182 with 120 pairing (66%), P4 129 vs 96,
  P5 120 API+cost records, P6 unchanged at 18).

## 8. Files updated in this run

- `02_Search_Strategy.md` — new section 12c.
- `04_Screening_Log.xlsx` — TitleAbstract_Screening +500 rows (R3915–R4414),
  FullText_Screening +95 rows, Dedup_Log +134 rows (see §9).
- `08_PRISMA_Flow.md` — flow diagram, count table, update log.
- `synthesis_summary.md` — all counts recomputed from the 994-row
  `thematic_coding.csv` / `quality_appraisal_results.csv`.
- `03_Master_Literature.xlsx` — +55 rows (994 total).
- `05_Quality_Appraisal.xlsx` — Summary +55 rows (994 total); instrument
  sheets MMAT_Empirical 90, AMSTAR2_Reviews 47, Technical_Benchmark 657,
  Conceptual 111, Reports_CaseStudies 89.
- `06_Thematic_Synthesis.xlsx` — Coded_Evidence +545 rows (12,311 total);
  Theme_Summary rebuilt from the 994-row coding (56 codes);
  Architecture_Comparison evidence counts updated (security_privacy 605,
  privacy_benefit 553, performance_tradeoff 622, accuracy_limitation 424,
  cost_tradeoff 246, API+cost 120, data_governance 722, auditability 311,
  lockin_reduced 129, relocated 96); RQ_Evidence_Map code-assignment
  counts updated (RQ1 3,889, RQ2 3,507, RQ3 3,073, RQ4 1,842).
- `manuscript_submission_draft.md` — counts updated 939 → 994 throughout
  (abstract, methods, results flow, corpus profile, RQ1–RQ4, Table 1,
  P1–P6, limitations, references note). Figure PNGs were not regenerated;
  Figure 1's caption was updated to n = 992 with a recorded year, but
  `figures/fig1_year_trend.png` (and fig2) still show 939-era bars.
- `citation_candidates_metadata.json` — reconstructed bibliographic metadata
  for the 500 citation records (see §9).

Not updated: `07_OLIC_Framework.md` still reports 939-study counts; its
OLIC verdicts are unchanged, but its evidence counts were not refreshed in
this run.

## 9. Reconstruction note — intermediate files lost, metadata re-derived

The run's intermediate working files (seed lists, candidate metadata,
screening/retrieval JSONs in `/tmp`) were lost when `/tmp` was cleared
between sessions. All decision-level records survived in the project
directory (`prescreen_results_citation.csv`, `fulltext_results_citation.csv`,
`quality_appraisal_results.csv`, `thematic_coding.csv`,
`fulltext_results.csv`, the 57 retrieved PDFs/texts), so no screening,
retrieval, appraisal, coding, or count outcome was re-invented. Only the
bibliographic metadata (title/authors/year/DOI/venue/abstract) for the 500
citation records had to be re-derived, as follows (scripts in `/tmp`:
`cit_rec_step1.py`, `cit_rec_seeds.py`, `cit_rec_oa.py`,
`cit_rec_meta.py`, `cit_rec_match.py`, `cit_rec_match2.py`,
`cit_rec_match2b.py`, `cit_rec_nr.py`, `cit_rec_build.py`):

- Backward reference DOIs were re-extracted from the 939 seed texts
  (whole-text scan, arXiv DOIs excluded): 4,216 distinct DOIs, 457 cited by
  ≥2 seeds — close to, but not identical with, the run's recorded 4,195 /
  449 (no extraction variant tested reproduced all four recorded figures
  429 seeds / 4,195 distinct / 449 multi-seed / 130 pool duplicates
  exactly; variants tested: whole-text, reference-section with several
  heading rules, doi-prefixed, cleaned vs uncleaned).
- Crossref re-resolution of the 457 multi-seed DOIs gave 403 resolved (the
  run recorded 348 of 449).
- The 25 seeds were re-derived: the top 15 by Crossref cited count
  reproduced exactly (top 6 counts identical to the run record; 286 of 400
  DOI-holding includes resolved, matching the run's 286). The 10 priority
  seeds were re-chosen by theme (top-cited per theme); OpenAlex
  referenced_works for the re-derived 25 gave 1,500 distinct works with 115
  shared by ≥2 seeds, vs the run's 1,355 / 109 — the priority-seed set is
  approximately, not exactly, reproduced.
- Semantic Scholar forward citations for R1037 were re-fetched and
  reproduced exactly (80 records).
- Candidate metadata was then attached to record IDs by fingerprint
  matching (rationale/key-finding keyword overlap against candidate
  titles/abstracts, year mentions, and first-seen order), validated against
  the 57 retrieved full texts (paper titles extracted from the texts
  matched by substring) and the 38 not-retrieved records (top match
  verified individually; two weak cases, R4366 and R4388, resolved by
  title/abstract verification).
- **Coverage: 116 of 500 records have verified bibliographic metadata**
  (all 95 full-text records — 57 retrieved + 38 not-retrieved — plus 21
  further high-score fingerprint matches). The remaining **384 records have
  `title: "not recovered"`** in `citation_candidates_metadata.json` and in
  `04_Screening_Log.xlsx` TitleAbstract_Screening; their screening
  decisions, exclusion codes, and rationales are complete and untouched.
  The 55 included studies are all among the 116 verified, so
  `03_Master_Literature.xlsx` is complete.
- Dedup_Log rows added in this run are the **re-verified 134** (97 backward
  DOIs already in the pool by DOI, 1 Semantic Scholar pool duplicate, 36
  OpenAlex-shared duplicates of backward candidates), not the run-recorded
  167. The 33-row gap is the backward pool duplicates the original run
  recorded (130) that this re-derivation could verify by DOI only (97);
  the remainder were not re-derivable after the intermediate files were
  lost. PRISMA totals in `08_PRISMA_Flow.md` retain the run-recorded 167 /
  1,402 with this caveat noted in the update log.
- The per-record `method` field in `citation_candidates_metadata.json`
  records how each metadata row was obtained (`text_title_substring`,
  `manual_title_verified`, `fingerprint_top1_verified`,
  `fingerprint_dp`, `not_recovered`); `score` is the fingerprint score
  where applicable.

## 10. Open items

- 3,616 single-seed backward DOIs and 1,246 single-seed OpenAlex referenced
  works extracted but not screened — the main follow-up if citation
  searching is extended.
- OpenAlex forward searching and most Semantic Scholar forward searching
  remain blocked on the shared-IP daily budget.
- The 38 not-retrieved citation records (incl. R4063 pdf_no_text) remain
  unassessed; several are paywalled IEEE/Elsevier/JAMA items.
- 384 citation records lack verified bibliographic metadata (§9); a future
  pass with the original candidate files (if recovered) or a fresh
  citation-search run could fill them.
- `07_OLIC_Framework.md` evidence counts still report the 939 corpus.
- Manuscript figures (fig1, fig2) still show 939-era bars.
