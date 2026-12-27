# Training, inference and evaluation entry points

The package provides entry points for working with the de-identified traces and recorded outcomes. See `docs/REPRODUCIBILITY.md` for the original experiment environment and the materials supplied with the release.

## Checking the release

```bash
python scripts/verify_release.py
python scripts/summarize_results.py
python -m unittest discover -s tests -v
```

## Configuration and prompt

`configs/default.json` fixes the public example configuration: version 1.0.0,
seed 2026, 1 epoch, batch size 1, gradient accumulation 8, learning rate
2e-4, maximum sequence length 1,024, and LoRA `(r, alpha, dropout) =
(16, 32, 0.05)`. `prompts/release_decision_v1.txt` serializes the five public
trace fields and requires one of `allow`, `review`, or `block` as the output.

## Training

Inspect the data counts and prompt hash without downloading a model:

```bash
python scripts/train.py --config configs/default.json
```

An actual LoRA run is opt-in and requires a compatible GPU environment:

```bash
python -m pip install -r requirements-ml.txt
python scripts/train.py --config configs/default.json --run
```

The script uses `core_train` and `core_validation` and writes a training manifest for the new run. Its outputs are separate from the checkpoints used in the manuscript. Adjust model-specific LoRA target modules in the config when the selected architecture uses different names.

The public default config records a content-addressed model manifest in
`model_revision`; set `model_hub_revision` to an immutable provider commit
before invoking `--run`.

## Inference

The standard-library demonstration baseline is deterministic and needs no
weights:

```bash
python scripts/infer.py --mode heuristic --split test \
  --output artifacts/heuristic_test.jsonl
```

For a locally downloaded Hugging Face model, use the optional Transformers
path and record the exact model revision in your run notes:

```bash
python scripts/infer.py --mode transformers --model-id Qwen/Qwen3-14B \
  --revision <immutable-provider-commit> --split heldout_known_stress \
  --output artifacts/qwen3_predictions.jsonl
```

The heuristic provides a demonstration baseline. The manuscript’s Rule-Conservative outcomes are supplied separately in the recorded outcomes file. An unparseable generated action maps to `review`.

The Transformers path rejects placeholder revisions such as the release
config's content-manifest token; `--revision` must be an actual provider commit.

## Evaluation

Evaluate any prediction JSONL with `reference_action` and `predicted_action`:

```bash
python scripts/evaluate.py artifacts/heuristic_test.jsonl
```

The evaluator reports Macro-F1, U2A, B2A, review burden, and denominators. For
the manuscript's frozen controller comparisons, use
`python scripts/summarize_results.py`; it consumes the released per-trace
outcomes and is independent of the optional model stack.
