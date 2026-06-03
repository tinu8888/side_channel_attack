# Contract: Attack Result

The standard output of any attack (CPA or CNN), against any firmware variant. This is the
evidence object behind SC-001/002/003 and every public claim (Constitution V/VII).
Implemented by `src/dlsca/attack.py`; serialized to `results/<method>_<firmware>.json`.

## Schema

```json
{
  "method": "cpa | cnn",
  "firmware": "aes-unprotected | aes-masked",
  "dataset": "string (TraceSet name attacked)",
  "label_model": "hamming-weight | identity-256",
  "recovered_key": [16 ints 0-255],
  "known_key": [16 ints 0-255],
  "correct": [16 bools],
  "traces_to_rank0": "int | null (full-key recovery; null = not reached in budget)",
  "n_attack_traces": 0,
  "n_orderings": 0,
  "ge_curve": [floats],
  "seed": 0
}
```

## Required behavior (`attack.py`)

- `key_rank(scores, known_key) -> int[16]` gives the per-byte rank of the correct key from accumulated
  per-candidate scores.
- `guessing_entropy(per_trace_scores, known_key, n_orderings) -> float[T]` gives the mean correct-key
  rank vs. number of attack traces, averaged over `n_orderings` random trace orderings
  (guards against lucky ordering; research D5).
- `run(scores, known_key, ...) -> AttackResult` assembles the schema above;
  `traces_to_rank0` = smallest T where every byte's rank is 0, else `null`.

## Acceptance mapping

| Criterion | Assertion on AttackResult |
|-----------|---------------------------|
| SC-001 | `method=cpa, firmware=aes-unprotected → correct all True, traces_to_rank0` recorded |
| SC-002 | `method=cnn, firmware=aes-unprotected → correct all True`, `ge_curve` present |
| SC-003 | `firmware=aes-masked → traces_to_rank0 == null` within 10× the unprotected budget, for BOTH methods |

## Test obligations (`tests/test_attack.py`)

- on synthetic leakage with a known key, `key_rank` returns all zeros given enough traces;
- `guessing_entropy` is monotone-ish decreasing and reaches 0 for the unprotected synthetic case;
- `traces_to_rank0` is `null` when a byte never reaches rank 0 within the budget.
