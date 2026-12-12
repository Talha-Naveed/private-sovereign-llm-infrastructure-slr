# OLIC Framework: Development Record

## Organisational LLM Infrastructure Choice (OLIC) Framework

- **Status: PROVISIONAL.** Nothing in this file is an established finding. Every construct and proposition below is a working scaffold to be revised, merged, or discarded as evidence is extracted and synthesised. Proposition statuses below reflect the 1,016-study synthesis of 8 December 2026 and remain provisional until the still-blocked Semantic Scholar rerun and the OpenAlex remainder are resolved. (The 994-study revision of 7 December 2026 was recorded in the synthesis summary and submission draft but not in this file; this revision brings the framework counts from 939 directly to 1,016.)
- **Protocol:** v1.0, 26 November 2026; framework revision 6 December 2026 against protocol v1.3 search window
- **Primary research questions served:** RQ1 and RQ4, informed by RQ2 and RQ3
- **Evidence base for this revision:** 1,016 included studies; appraisal in `quality_appraisal_results.csv`, coding in `thematic_coding.csv`, synthesis in `synthesis_summary.md` and `06_Thematic_Synthesis.xlsx`

## 1. Purpose

OLIC explains how organisational conditions and decision factors lead to a choice among LLM deployment architectures (commercial API, private cloud, on-premises, hybrid, air-gapped, edge), and how that choice, mediated by governance capability, produces outcomes for data governance, vendor dependence, operational resilience, strategic autonomy, and competitive position. The framework explains when each architecture is appropriate; it does not recommend self-hosting by default.

## 2. Development process (fixed in protocol v1.0)

1. Extract organisational adoption factors from the included literature.
2. Identify recurring technical and economic decision variables.
3. Group factors into organisational antecedents, infrastructure decision factors, architecture choices, governance capabilities, and outcomes.
4. Identify relationships supported by multiple studies.
5. Compare findings across industries.
6. Develop the conceptual model.
7. Formulate propositions and identify areas requiring empirical validation.

Throughout, distinguish directly observed relationships, theoretical propositions, and author interpretation.

## 3. Provisional construct scaffold (to be tested against evidence)

| Layer | Provisional constructs | Source of scaffold |
|---|---|---|
| Organisational antecedents | Data sensitivity profile; regulatory exposure; sector and jurisdiction; organisational scale; technical capability and skills; existing infrastructure; risk posture | Protocol sections 2, 9, 10 |
| Infrastructure decision factors | Security and privacy requirements; performance and latency needs; total cost of ownership structure (CAPEX vs OPEX, inference volume, utilisation); scalability; model requirements (proprietary vs open-weight, fine-tuning); vendor dependence tolerance by layer (model, hardware, tooling, skills); sovereignty requirements by dimension (data, model, compute, operational, jurisdictional); minor factors: energy/sustainability, legacy integration | Protocol sections 9, 10; 614-study synthesis |
| Architecture choices | Commercial API; private cloud / VPC; on-premises; hybrid with workload routing; air-gapped; edge/on-device; confidential computing. Cross-cutting: model ownership (proprietary, open-weight), model access (API, weights, private endpoint), fine-tuning, multi-model routing, local RAG | Protocol sections 1, 10; 614-study synthesis |
| Governance capabilities | Access control; auditability and logging; compliance management; model lifecycle management; evaluation capability (benchmarking, red-teaming, quality monitoring); incident response; procurement and exit/portability provisions | Protocol section 9; 614-study synthesis |
| Outcomes | Data governance control; vendor dependence; operational resilience; strategic autonomy; productivity and performance; competitive advantage | RQ4 |

## 4. Propositions after 1,016-study synthesis (still provisional)

Statuses use the synthesis verdicts of 8 December 2026. Certainty is capped at moderate for every proposition: the corpus is technical-heavy, organisational empirical work is scarce, and retrieval phase 2 is complete but Semantic Scholar remains blocked and the OpenAlex remainder is unretrieved.

| ID | Proposition (revised wording) | Evidence basis (1,016-study corpus) | Status | Certainty |
|---|---|---|---|---|
| P1 | Higher data sensitivity, and separately higher regulatory exposure, shift architecture choice away from externally hosted commercial APIs toward private cloud, on-premises, or air-gapped deployment | 438 records link sensitivity or regulatory compliance to controlled architectures; security_privacy is the top adoption code (623) | supported | moderate |
| P2 | Hybrid deployment with explicit workload routing is preferred where workloads differ in sensitivity, so sensitive workloads stay controlled while general workloads use external capacity | hybrid coded in 158 records; routing_multi_model in 95 | supported | moderate |
| P3 | Infrastructure control increases strategic autonomy only when paired with governance capability (auditability, lifecycle and evaluation management, exit provisions); ownership alone does not produce autonomy | strategic_autonomy in 188 records, and 126 pair autonomy with auditability or data_governance codes (67% of autonomy records, up from 66% at 994); the ownership-versus-governance separation is still rarely isolated | direction supported, mechanism under-tested | low |
| P4 | Self-hosting reduces vendor dependence at the model layer but relocates dependence across hardware, tooling, and skills layers; relocation, not elimination, is the expected outcome | vendor_lockin_reduced 134 vs vendor_dependence_relocated 96 | supported | moderate |
| P5 | TCO advantage of private deployment depends on inference volume and utilisation; low or spiky volume favours API pricing | cost_tradeoff 255; only 124 records combine API comparison with a cost code and workload assumptions are rarely stated | direction supported, threshold untested | low |
| P6 | Open-weight models increase portability and inspection control but transfer security patching and evaluation burden to the organisation | Only 18 records combine local customisation/fine-tuning with maintenance burden; benefits are asserted more than measured | insufficient evidence | low |
| P7 | Sector moderates the antecedent-to-architecture relationship (defence, finance, healthcare, government show the strongest control requirements) | Control-oriented deployments concentrate in healthcare, government, finance, and defence contexts, while enterprise spans all architectures; finance/defence evidence remains thin | supported in pattern | low for finance/defence, moderate elsewhere |

## 5. Industry comparison plan

For each sector in scope (commercial enterprise, finance, private equity, government, defence, healthcare, technology, critical infrastructure), record: dominant architectures, stated drivers, sovereignty dimensions invoked, and evidence strength. Output lives in `06_Thematic_Synthesis.xlsx` (Theme_Summary and RQ_Evidence_Map tabs); this file summarises only cross-sector patterns that survive quality weighting.

## 6. Revision log

| Date | Change | Reason |
|---|---|---|
| 2026-11-26 | Scaffold and propositions P1 to P7 created | Protocol v1.0 setup; framework explicitly provisional |
| 2026-12-06 | Proposition statuses and certainty labels set from the 614-study synthesis (P1, P2, P4 supported; P3, P5 direction supported but under-tested; P6 insufficient evidence; P7 supported in pattern with finance/defence caveat). Constructs revised: sensitivity and regulatory exposure separated, workload routing made explicit, vendor dependence layered, evaluation capability added to governance, energy and legacy integration added as minor factors, confidential computing and edge treated as first-class architectures | First full synthesis; no verdict changed when the corpus grew from 555 to 614 studies. Framework remains provisional pending blocked-source reruns and 129 unretrieved reports |
| 2026-12-07 | Evidence counts refreshed from the 732-study synthesis (118 rerun includes appraised and coded). No proposition verdict or certainty label changed. P3 pairing evidence nearly doubled (55 to 102 records) but the ownership-versus-governance separation remains rarely isolated; P6 evidence unchanged at 17 records despite 118 new studies. Phase-2 retrieval of the 1,208 not-retrieved rerun reports was in progress at this revision (first screened batch: 43 includes appraised and coded in `qa_phase2.csv` / `tc_phase2.csv`, pending merge once phase 2 completes) | Rerun follow-up; framework remains provisional pending phase-2 completion and the still-blocked Semantic Scholar rerun |
| 2026-12-07 | Evidence counts refreshed from the 939-study synthesis (207 phase-2 includes appraised and coded and merged: 43 in batch 1, 164 in batch 2). No proposition verdict or certainty label changed. P3 pairing evidence grew 102 to 116 records but the pairing share is unchanged at 65% of autonomy records; P6 evidence grew by only one record (17 to 18) despite 207 new studies. Retrieval phase 2 is complete (1,208 attempted; 269 recovered and extracted; 258 assessed: 207 include, 51 exclude; 11 wrong-document retrievals and 13 pdf_no_text still not retrieved; 926 never recovered). Included total is final for the retrieved corpus; OLIC remains provisional because Semantic Scholar is still blocked and the search itself is incomplete | Phase-2 completion; framework remains provisional pending the still-blocked Semantic Scholar rerun |
| 2026-12-08 | Evidence counts refreshed from the 1,016-study synthesis (22 pre-submission rerun includes appraised and coded and merged). No proposition verdict or certainty label changed. P3 pairing evidence grew 120 to 126 records and the pairing share rose 66% to 67% of autonomy records; P6 evidence unchanged at 18 records despite 22 new studies. Pre-submission rerun (8 December 2026): OpenAlex Q1 remainder pages 12-13 retrieved (400 records; 286 new after dedup; 22 includes); Semantic Scholar still blocked (HTTP 429) and the OpenAlex remainder (Q1 pages 14 onward, Q2-Q4 beyond the first 200 each) remains unretrieved. Included total is final for the retrieved corpus and remains [PROVISIONAL]. Note: the 994-study revision of 7 December 2026 was recorded in synthesis_summary.md and manuscript_submission_draft.md but not in this file, so this revision moves the framework counts from 939 directly to 1,016 | Pre-submission rerun; framework remains provisional pending a further rerun of the still-blocked sources |
