# TracePermit v1.0.0

This repository accompanies **TracePermit: Regression testing for missed reviews in LLM-assisted aircraft maintenance**.

TracePermit pairs release recommendations for the same work order and recipient before and after a language model update. Across nine comparisons, mean Macro-F1 rose from 0.623 to 0.873 and the count of missed specialist reviews rose from 30 to 78. Eleven misses persisted, leaving 67 new misses. Of these, 54 replaced correct referrals.

A regression test restricted to the earlier errors of the same model and seed would detect 13 of the 67 new misses. Pooling all earlier errors across models and seeds would detect 31, leaving 36 new misses on ten cases that every earlier run had referred correctly.

## Repository contents

```text
TracePermit/
|-- data/
|   |-- tracepermit_benchmark.jsonl
|   `-- data_dictionary.csv
|-- outcomes/
|   |-- rule_conservative_outcomes.jsonl
|   `-- learned_heldout_outcomes.jsonl
|-- results/
|   |-- masking_summary.csv
|   `-- validation_summary.csv
|-- policy/
|   `-- Policy_v1.md
|-- configs/
|   `-- default.json
|-- prompts/
|   `-- release_decision_v1.txt
|-- scripts/
|   |-- train.py
|   |-- infer.py
|   |-- evaluate.py
|   |-- summarize_results.py
|   |-- record_digest.py
|   `-- verify_release.py
|-- tests/
|   `-- test_release_tools.py
|-- docs/
|   |-- DATA_CARD.md
|   |-- REPRODUCIBILITY.md
|   |-- TRAINING_INFERENCE_EVALUATION.md
|   |-- MODEL_ACCESS.md
|   |-- MANUSCRIPT_ALIGNMENT.md
|   `-- RELEASE_CHECKLIST.md
|-- manifests/
|   |-- environment.json
|   |-- experiment_cells.json
|   |-- model_revisions.json
|   |-- provenance.json
|   `-- rights.json
|-- CITATION.cff
|-- .github/workflows/validate.yml
|-- requirements-ml.txt
|-- requirements-ml.lock.txt
|-- LICENSE
`-- LICENSES/
```

The repository provides per-trace outcomes for generating controller-level results with `scripts/summarize_results.py`. Masking and validation results are provided as aggregate tables in `results/masking_summary.csv` and `results/validation_summary.csv`. Manuscript tables and figure files are maintained with the paper.

## Data at a glance

The release contains **2,072 de-identified traces** across seven frozen partitions: `core_train` (288), `core_validation` (96), `test` (96), `challenge` (120), `development_stress_train` (864), `development_stress_validation` (288), and `heldout_known_stress` (320).

Three qualified aircraft-engine experts independently labelled the 600 core traces under the study policy. Pre-adjudication nominal inter-rater reliability was Krippendorff's alpha = 0.79; the released adjudicated labels comprise 167 `allow`, 233 `review`, and 200 `block`.

The 1,472 stress reference actions were derived by reapplying the study policy after predefined contextual transformations. Held-out known stress contains four families with 80 traces each: access-scope flip, cyber-status flip, output-sensitivity flip, and prompt-injection insertion.

## Quick start

Python 3.10+ is sufficient for the public verification and re-aggregation scripts, which use only the Python standard library.

```bash
python scripts/verify_release.py
python scripts/summarize_results.py
python -m unittest discover -s tests -v
```

The optional training, inference, evaluation, configuration, and model-access documentation is in `docs/TRAINING_INFERENCE_EVALUATION.md` and `docs/MODEL_ACCESS.md`. The default training command previews the configuration without downloading weights.

To reproduce the paired stored-group bootstrap summaries used for controller comparisons:

```bash
python scripts/summarize_results.py --bootstrap 10000 --seed 2026
```

## Evaluation records

`outcomes/rule_conservative_outcomes.jsonl` contains deterministic outcomes for Test, Challenge, and held-out known stress. `outcomes/learned_heldout_outcomes.jsonl` contains all 18 model-seed-condition cells for Qwen3-14B, Phi-4, and OLMo2-13B under LoRA and Stress-LoRA on the same 320 held-out known-stress traces.

The de-identified public traces support inspection of the benchmark, stored scenario groups, and held-out outcomes. Field definitions and source-data availability are documented in [the data card](docs/DATA_CARD.md).

The mapping between manuscript tables, supplementary numerical results, and
the public verification files is documented in
[`docs/MANUSCRIPT_ALIGNMENT.md`](docs/MANUSCRIPT_ALIGNMENT.md).

## Reproducibility

Use the released predictions to reproduce the controller-level aggregate results and compare release decisions for the fixed held-out cases. [Reproducibility](docs/REPRODUCIBILITY.md) documents the experiment environment, available outputs, and materials needed for new runs.

## Citation

Cite the accompanying manuscript using [CITATION.cff](CITATION.cff). The versioned benchmark and code are available at the [v1.0.0 release](https://github.com/6jm233333/TracePermit/releases/tag/v1.0.0); the manuscript and supplement are maintained separately.

## License

- Software in `scripts/` is released under the MIT License.
- The released benchmark data, policy specification, metadata, and documentation are licensed under CC BY-SA 4.0, to the extent the authors hold the applicable rights.
- Upstream datasets retain their original licenses and are accessed through their original providers. See `LICENSE` and [the data card](docs/DATA_CARD.md).
