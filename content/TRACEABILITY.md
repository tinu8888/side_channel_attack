# Traceability: public claims to repo artifacts (SC-004, Constitution VII)

Every claim and figure in the public writeup ([`post1-attack.md`](post1-attack.md),
[`post2-defense.md`](post2-defense.md)) maps to a generating notebook and a saved result in
the repo. Target: 100% traceable. Status below: **100%** for both Part 1 (the attack) and
Part 2 (the defense). Part 2 now reports a measured on-hardware result; every defense claim
maps to a saved artifact.

## Part 1: the attack (post1-attack.md)

| Claim / figure | Backing artifact |
|---|---|
| Target = CW-Nano + onboard STM32F0, unprotected `simpleserial-aes` (TINYAES128C) | `notes/hardware.md`, `notes/setup-verified.md` |
| Firmware verified vs FIPS-197 vector `69c4e0d8..b4c55a` before capture | `notes/setup-verified.md`, `docs/US1_AES_KEY_RECOVERY.md` §4 |
| Known key on chip = `000102030405060708090a0b0c0d0e0f` | `known_key` in `results/cpa_aes-unprotected.json` and `results/cnn_aes-unprotected.json` |
| Idle vs trigger-aligned AES trace | `results/bringup_trace.png`, `results/aes_unprotected_trace.png` |
| Leakage spikes around round 1 (SNR) | `results/snr_unprotected.png` (`notebooks/02_cpa_baseline.ipynb`) |
| CPA correct key candidate towers over 255 wrong guesses | `results/cpa_corr_peak.png` (`notebooks/02_cpa_baseline.ipynb`) |
| CPA recovers full key, `traces_to_rank0 = 100` | `results/cpa_aes-unprotected.json` (`recovered_key`, `correct`, `traces_to_rank0`); `results/cpa_ge_curve.png` |
| CPA leakage model = Hamming weight of S-box output | `label_model: "hamming-weight"` in `results/cpa_aes-unprotected.json` |
| CNN model = identity / 256-class, profiling split (random-key train, fixed-key attack) | `label_model: "identity-256"`, `method: "cnn"` in `results/cnn_aes-unprotected.json`; `notebooks/03_cnn_dlsca.ipynb` |
| Per-byte points of interest | `results/cnn_snr_poi.png` (`notebooks/03_cnn_dlsca.ipynb`) |
| CNN recovers full key, `traces_to_rank0 = 12` | `results/cnn_aes-unprotected.json` (`recovered_key`, `correct`, `traces_to_rank0`); `results/cnn_ge_curve.png` |
| Per-byte CNN validation accuracy ~3 to 7% on 256 classes | `val_accuracy` printed per byte in `notebooks/03_cnn_dlsca.ipynb` |
| ~8× fewer traces (12 vs 100), side by side | `results/cpa_vs_cnn_ge.png` (derived from both result JSONs) |
| Reproducible from saved traces, fixed seed | `seed: 0` in both result JSONs; SC-005; `docs/US1_AES_KEY_RECOVERY.md` §9d |
| Trained on Apple-Silicon MPS | `notes/hardware.md` (compute device = mps) |

## Part 2: the defense (post2-defense.md)

Measured on the CW-Nano with an own Cortex-M0 first-order masked AES. Every claim maps to a
saved artifact:

| Claim / figure | Backing artifact |
|---|---|
| Kit masked AES (ANSSI / RIOUBSAES / KNARFRANK) is Cortex-M4/AVR only, does not build for the M0; exact errors | `firmware/aes-masked/README.md`, `notes/hardware.md` |
| Own masked AES is functionally exact (FIPS-197 across 100k mask seeds) | `firmware/aes-masked/test/test_masked_host.c`, `firmware/aes-masked/BUILD.md` |
| Own masked AES builds + fits the M0 (ROM 17.9%, RAM 45.7%) | `firmware/aes-masked/BUILD.md` |
| Masked firmware flashed + HIL-verified on chip (ciphertext `69c4e0d8..b4c55a`) | `notes/approvals.md#2026-06-02-flash-masked` |
| Masked build keeps identical simpleserial + trigger contract (attacks re-run unchanged) | `firmware/aes-masked/src/dlsca_aes_indep.c`, `specs/001-dlsca-aes-key-recovery/contracts/simpleserial-protocol.md` |
| Masked trace sets captured (N=5000 fixed-key + random-key), ciphertexts verified | `traces/masked_fixedkey.manifest.json`, `traces/masked_randomkey.manifest.json`, `notes/approvals.md#2026-06-02-capture-masked` |
| Pass/fail bar = neither attack reaches rank 0 within 10× the unprotected budget | `specs/001-dlsca-aes-key-recovery/spec.md` (US3 acceptance) |
| Unprotected budgets to beat = ~100 (CPA), ~12 (CNN) | `results/cpa_aes-unprotected.json`, `results/cnn_aes-unprotected.json` |
| CPA fails on masked: not recovered at 5000 traces (`traces_to_rank0 = null`) | `results/cpa_aes-masked.json` |
| CNN fails on masked: not recovered at 5000 traces (`traces_to_rank0 = null`) | `results/cnn_aes-masked.json` |
| Before/after guessing entropy (attack succeeds vs defense holds) | `results/us3_defense_ge.png` (`scripts/us3_figure.py`) |
| Reproducible: capture (gated) → attack → figure | `scripts/us3_capture_masked.py`, `scripts/us3_attack_masked.py`, `scripts/us3_figure.py`, `scripts/README.md` |

## Result

Both parts: every public claim and figure resolves to a `results/*.json` / `results/*.png` (or
a manifest / approval-log entry) plus generating code. **100% traceable (SC-004 met).**
