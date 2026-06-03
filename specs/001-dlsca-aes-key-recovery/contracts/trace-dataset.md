# Contract: Trace Dataset (`.npz` + capture manifest)

The interchange format every analysis step reads. Producing a valid dataset is what lets a
clean machine reproduce the attack without hardware (SC-005). Implemented by
`src/dlsca/dataset.py`.

## Files

For a campaign named `<name>`:
- `traces/<name>.npz`: the arrays
- `traces/<name>.manifest.json`: provenance + capture config

## `.npz` arrays (keys are exact)

| Array | dtype | shape | Constraint |
|-------|-------|-------|------------|
| `traces` | float32 | (N, S) | N ≥ 1, S ≥ 1 |
| `plaintexts` | uint8 | (N, 16) | none |
| `keys` | uint8 | (N, 16) | rows constant ⇔ fixed-key |
| `ciphertexts` | uint8 | (N, 16) | `AES128_ECB_encrypt(plaintext_i, key_i) == ciphertext_i` ∀ i |

All four arrays MUST share the same N (first axis). Loader MUST raise on mismatch.

## `manifest.json` (schema)

```json
{
  "name": "string",
  "role": "fixed-key | random-key",
  "firmware": "aes-unprotected | aes-masked",
  "firmware_hash": "sha256:...",
  "board": "string", "target": "string", "host_arch": "arm64 | x86_64",
  "n_traces": 0, "n_samples": 0,
  "scope": { "sample_rate": 0, "samples": 0, "gain": 0, "adc_clock": "string", "trigger": "string" },
  "seed": 0,
  "cw_version": "string", "date": "YYYY-MM-DD",
  "approval_ref": "notes/approvals.md#<entry>"
}
```

## Required behavior (`dataset.py`)

- `save(name, traces, plaintexts, keys, ciphertexts, manifest)` writes both files
  atomically; refuses to overwrite without `overwrite=True`.
- `load(name) -> TraceSet` returns arrays + parsed manifest; validates shapes share N.
- `validate(ts) -> report` checks ciphertext consistency (sampled or full), fixed/random
  key invariant matches `role`, and `n_samples == traces.shape[1]`. Used before any attack
  (FR-007); failures are surfaced, not silently dropped.

## Test obligations (`tests/test_dataset.py`)

- round-trip `save`→`load` preserves arrays and manifest exactly;
- N-mismatch raises;
- `validate` flags a deliberately corrupted ciphertext row;
- fixed-key invariant detected for both roles.
