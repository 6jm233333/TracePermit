# Manuscript and Release Alignment

This repository accompanies the manuscript:

**TracePermit: LLMs can miss more mandatory reviews despite higher Macro-F1**

## Release information

| Item | Details |
|---|---|
| Benchmark | TracePermit |
| Release version | v1.0.0 |
| Release date | 20 August 2026 |
| Core cases | 600 |
| Policy-labelled variants | 1,472 |
| Total cases | 2,072 |

The manuscript studies missed mandatory specialist reviews despite higher Macro-F1 across model updates using the original TracePermit v1.0.0 benchmark.

The public release provides the benchmark, policy definitions, controller predictions and evaluation scripts. Additional analyses and delivery replay experiments are documented in the manuscript and its supplementary materials.

## Manuscript results and corresponding files

| Manuscript component | Public files | Verification route |
| --- | --- | --- |
| Seven split sizes and 2,072 total traces | `data/tracepermit_benchmark.jsonl` | `python scripts/verify_release.py` |
| 600 core traces, 200 stored groups, 167/233/200 adjudicated actions | `data/tracepermit_benchmark.jsonl` | `python scripts/verify_release.py` |
| Development/held-out stored-group isolation | `counterfactual_group_id`, `parent_counterfactual_group_id`, and `split` fields | `python scripts/verify_release.py` |
| Four held-out stress families with 80 traces each | `declared_transformation` in the benchmark | `python scripts/verify_release.py` |
| Rule-Conservative held-out results and supplementary confusion matrices | `outcomes/rule_conservative_outcomes.jsonl` | `python scripts/summarize_results.py` and direct count aggregation |
| Eighteen learned model-seed-condition cells and supplementary count table | `outcomes/learned_heldout_outcomes.jsonl` | `python scripts/summarize_results.py` and direct count aggregation |
| Complete-trace masking cross-check | learned outcomes plus `results/masking_summary.csv` | `python scripts/verify_release.py` |
| File integrity and record digests | `CHECKSUMS.sha256` and `record_sha256` | `python scripts/verify_release.py` |

Running the following commands validates the release and regenerates the
aggregate controller tables without downloading model weights:

```bash
python scripts/verify_release.py
python scripts/summarize_results.py
python -m unittest discover -s tests -v
```

## Supporting study materials

The manuscript and supplementary material report source-construction counts, expert qualifications, pre-adjudication reliability, and the experiment environment. The public benchmark provides adjudicated labels, policy-derived variants, and stored groups; it supports group-level evaluation and re-aggregation of the released predictions. Source-document independence, source-family assignment for individual variants, and individual-rater decisions require the original source and annotation records, which are unavailable in the release. Exact retraining also requires the original runtime and checkpoints. See `docs/DATA_CARD.md`, `docs/REPRODUCIBILITY.md`, and `docs/MODEL_ACCESS.md` for the available materials.

## Release version

The GitHub tag `v1.0.0` identifies the original benchmark, code, policy and outcome files. Documentation updates on the default branch retain those artifacts and numerical results. The manuscript and journal-formatted supplementary material are maintained separately.
