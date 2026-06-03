# Contract: Trained Model Artifact (Model Card)

A trained CNN is reproducible and self-describing. Implemented by `src/dlsca/model.py`;
saved as `models/<name>.pt` (weights) + `models/<name>.card.json`.

## `<name>.card.json` (schema)

```json
{
  "name": "string",
  "label_model": "identity-256",
  "target_byte": "int 0-15 | per-byte",
  "arch": "string (layer summary)",
  "poi_window": [start, end],
  "normalization": { "mean": "float | [floats]", "std": "float | [floats]" },
  "train_set": "string (random-key TraceSet name)",
  "epochs": 0, "batch_size": 0, "lr": 0.0,
  "val_accuracy": 0.0,
  "seed": 0,
  "framework": "torch x.y.z", "device": "mps | cpu",
  "date": "YYYY-MM-DD"
}
```

## Required behavior (`model.py`)

- `build(input_len, n_classes=256) -> nn.Module`: compact 1-D CNN (research D3).
- `train(model, train_set, poi_window, seed, ...) -> card`: deterministic given `seed`
  (uses `seeds.set_all`); standardizes input with stats stored in the card.
- `save(model, card)` / `load(name) -> (model, card)`: weights + card together; `load`
  restores the same `poi_window` + `normalization` so inference matches training.

## Reproducibility obligation (Constitution III / FR-011)

Given the same `seed`, `train_set`, and `poi_window`, re-running `train` MUST reproduce the
recovered key (SC-002). The card records everything needed to re-run; `device` differences
(mps vs cpu) are noted but MUST NOT change the recovered key.

## Test obligations

- `save`→`load` restores identical predictions on a fixed input;
- card `poi_window`/`normalization` are applied on `load` (a model loaded and fed a raw trace
  produces the same output as during training).
