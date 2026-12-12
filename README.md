# Private and Sovereign Large Language Model Infrastructure: Organisational Adoption, Deployment, and Strategic Autonomy

Reproducibility data package for the systematic literature review by **Talha** and **Noor Ulain** (both Independent Researcher). Corresponding author: Talha, talhanaveed13@gmail.com.

## About the review

This systematic literature review examines why organisations adopt private and sovereign large language model (LLM) infrastructure, which deployment architectures they use, the benefits, limitations, and risks relative to externally hosted commercial LLM services, and how infrastructure control affects data governance, vendor dependence, resilience, and strategic autonomy. It develops the provisional Organisational LLM Infrastructure Choice (OLIC) framework.

The review followed a dated protocol (v1.3, 5 December 2026) reported with PRISMA 2020 and PRISMA-S; the protocol was not registered. Searches covered January 2022 to 5 December 2026 across zero-cost sources (OpenAlex, Semantic Scholar, Crossref, CORE, DOAJ, arXiv, Internet Archive Scholar, Google Scholar, and institutional sites), substituted before searching because no institutional subscription access was available. Searches identified 11,179 records; 4,700 were screened, 2,539 reports sought, 1,298 assessed at full text, and **1,016 studies included**.

> **Provisional corpus:** the included total of 1,016 studies remains provisional pending a further rerun of the still-blocked OpenAlex remainder (~1,953 records) and Semantic Scholar. The corpus is not claimed to be exhaustive.

Key findings: system and benchmark papers dominate the corpus (674 of 1,016, 66%). Security and privacy (623 records) and data sensitivity (562) are the leading adoption drivers; sovereignty is explicit in only 110 records. Privacy is the most claimed benefit (567), while accuracy limitations (434) and evaluation gaps (366) are nearly as frequent. Vendor dependence splits: 134 records report reduced lock-in, 96 report dependence relocated to hardware, tooling, or skills.

## Contents

| Path | Description |
|---|---|
| `01_Research_Protocol.md` | Review protocol v1.3: research questions, eligibility criteria (I1–I8, E1–E8), screening, appraisal, and synthesis methods |
| `02_Search_Strategy.md` | Exact search strings, sources, dates, and per-source yields (PRISMA-S) |
| `07_OLIC_Framework.md` | The provisional Organisational LLM Infrastructure Choice framework, propositions P1–P7, verdicts, and certainty ratings |
| `08_PRISMA_Flow.md` | PRISMA 2020 flow counts and stage-by-stage accounting |
| `citation_search_log_2026-12-07.md` | Backward/forward citation searching log (25 seeds; 55 additional included studies) |
| `prescreen_results.csv` | Title/abstract screening decisions for all 4,700 screened records |
| `fulltext_results.csv` | Consolidated full-text screening decisions |
| `fulltext_results_rerun.csv`, `fulltext_results_rerun2.csv`, `fulltext_results_phase2.csv`, `fulltext_results_citation.csv` | Full-text decisions by retrieval phase (blocked-source reruns, phase-2 retrieval, citation searching) |
| `quality_appraisal_results.csv` | Type-specific quality appraisal for all 1,016 included studies (high 93, moderate 674, low 249) |
| `thematic_coding.csv` | Thematic coding for all 1,016 included studies |
| `workbooks_csv/` | CSV exports of every sheet of the four working workbooks (03 Master Literature, 04 Screening Log, 05 Quality Appraisal, 06 Thematic Synthesis), one file per sheet, named `<workbook>__<sheet>.csv` |
| `figures/` | Figure 1 (included studies per publication year), Figure 2 (deployment-architecture coding by year), Figure 3 (OLIC framework diagram), as SVG |

### Format notes

The title/abstract screening sheet is split into `04_Screening_Log__TitleAbstract_Screening_part1.csv` and `04_Screening_Log__TitleAbstract_Screening_part2.csv` (header row repeated in each) because of upload size limits; concatenating the two data sections reproduces the full 4,706-record sheet. The original workbooks are `.xlsx` files and the figures were also rendered as `.png`; those binary originals are not in this repository. The CSV sheet exports in `workbooks_csv/` and the SVG figures carry the same data and are provided so the package is fully machine-readable. Full texts of included studies are not redistributed here for copyright reasons; the master literature file records identifiers (DOIs/arXiv IDs) for retrieval from the original sources.

## How to cite

Talha, & Ulain, N. (2026). *Private and Sovereign Large Language Model Infrastructure: Organisational Adoption, Deployment, and Strategic Autonomy* [Systematic literature review manuscript, prepared for submission to Information and Software Technology]. Data package: https://github.com/Talha-Naveed/private-sovereign-llm-infrastructure-slr

## Funding and competing interests

This research received no external funding. The authors declare no known competing financial interests or personal relationships that could have appeared to influence the work reported in this review.
