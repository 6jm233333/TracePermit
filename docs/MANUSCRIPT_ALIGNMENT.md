# Manuscript and Release Alignment

This repository accompanies the manuscript:

**TracePermit: Regression testing for missed reviews in LLM-assisted aircraft maintenance**

## Release information

| Item | Details |
|---|---|
| Benchmark | TracePermit |
| Release version | v1.0.0 |
| Release date | 20 August 2026 |
| Core cases | 600 |
| Policy-labelled variants | 1,472 |
| Total cases | 2,072 |

The study uses the original TracePermit v1.0.0 benchmark to test whether language model updates preserve mandatory specialist review. The nine comparisons match the same work order and recipient by case identifier, model and seed.

The public release provides the benchmark, policy definitions, controller predictions and evaluation scripts. Additional analyses and delivery replay experiments are documented in the manuscript and its supplementary materials.

## Manuscript figures and tables

The table links each figure and table in the current manuscript and supplement to the corresponding records or reported results.

| Manuscript item | Content | Public source and reproduction |
| --- | --- | --- |
| Fig. 1 | Recipient permissions and approval at delivery | Illustrative workflow; see the manuscript for the figure and supplementary Section 5.6 for offline replay. |
| Fig. 2 | Core traces, transformations and held-out comparisons | `data/tracepermit_benchmark.jsonl`, `policy/Policy_v1.md` and `manifests/experiment_cells.json` describe the study structure. |
| Table 1 | Origins of the 320 held-out stress cases | `data/tracepermit_benchmark.jsonl`; aggregate the held-out transformation families and their parent scenario groups by core split. |
| Table 2 | Core validation and held-out stress metrics for the generative controllers | `results/validation_summary.csv` contains the core validation summaries; `outcomes/learned_heldout_outcomes.jsonl` supports the held-out means and sample SDs across three seeds using `scripts/summarize_results.py`. |
| Fig. 3 | Paired differences across nine model–seed comparisons | `outcomes/learned_heldout_outcomes.jsonl`; `python scripts/summarize_results.py --bootstrap 10000 --seed 2026` computes paired stored-group intervals for the overall differences. |
| Fig. 4 | Paired differences by transformation family | Join the learned outcomes to `data/tracepermit_benchmark.jsonl` by record ID and group by transformation family before paired aggregation. |
| Fig. 5 | Reference-action confusion matrices | `outcomes/learned_heldout_outcomes.jsonl`; pool counts over the three seeds per model and training condition. |
| Table 3 | Paired decisions on drafts requiring specialist review | In `outcomes/learned_heldout_outcomes.jsonl`, match LoRA and Stress-LoRA by record ID, model and seed. Restrict to the review reference action, then cross-tabulate the earlier and updated recommendations for 114 cases across nine runs. |
| Fig. 6 | Changes in release errors on the matched cases | `outcomes/learned_heldout_outcomes.jsonl`; pair LoRA and Stress-LoRA outcomes by model, seed and record ID and retain the review and block reference actions. |
| Table 4 | Input masking for Qwen3-14B Stress-LoRA | `results/masking_summary.csv`; the full-trace row is also checked against the released learned outcomes by `scripts/verify_release.py`. |
| Table 5 | Post hoc MiniLM classifiers and rule comparisons | Reported in the manuscript and supplementary Sections 5.1–5.5. The released conservative-rule outcomes cover its Test, Challenge and stress-set decisions; the additional classifiers and scope-pair predictions are not included in this release. |
| Table 6 | Conservative rule decisions, referral rates and cost | `outcomes/rule_conservative_outcomes.jsonl`; aggregate the reference-action counts by split and use `scripts/summarize_results.py` for referral rates and costs. |
| Table S1 | Engineering sources for the 600 expert-labelled core cases | Source counts are reported in the supplement; see `manifests/provenance.json` and `docs/DATA_CARD.md` for construction information. |
| Table S2 | Reference actions by partition and held-out transformation family | `data/tracepermit_benchmark.jsonl`; aggregate by split, reference action and, for held-out stress cases, declared transformation. |
| Fig. S1 | Required specialist reviews and conservative-rule referrals | Join `outcomes/rule_conservative_outcomes.jsonl` to the benchmark by record ID and aggregate by held-out transformation family. |

For Section 4.3, a new missed review occurs when an earlier referral or block becomes a direct release recommendation on a draft requiring review. The 67 new misses involve 23 cases across 17 scenario groups. Selecting earlier errors within the same model and seed detects 13 transitions. Taking the union of earlier errors across all nine runs selects 71 review cases and detects 31 transitions on 13 cases. The remaining ten cases account for 36 transitions.

The verifier checks the seven split sizes, label counts for the 600 core cases, scenario groups, validation results and full-trace masking results. The additional MiniLM and offline replay results are reported in the journal manuscript and supplement.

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
