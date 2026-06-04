# Backlog: AI side-channel attack (DLSCA) on ChipWhisperer

Ordered, one-at-a-time tasks. Work top-down. Check off as you go.
Legend: `[ ]` todo · `[~]` in progress · `[x]` done · ⚠️ = known macOS gotcha.

> This project uses **spec-kit** (`/speckit-*` skills) + an **embedded multi-agent team**
> (`.claude/agents/`). Run Claude Code from inside this folder. The lead (spec-orchestrator)
> routes each phase; embedded agents (hardware-bringup, firmware-engineer, rtos-engineer,
> hil-tester) own the hardware work. **Every flash/install/USB step needs human approval.**

## Agent ↔ phase map
| BACKLOG phase | Owner agent(s) |
|---|---|
| 0 macOS bring-up | `hardware-bringup` |
| 1 AES firmware | `firmware-engineer` (+ `hardware-bringup` for flashing) |
| 2 Trace capture | `firmware-engineer` / `hardware-bringup` |
| 3 CPA baseline | `ml-engineer` |
| 4 CNN / DLSCA | `ml-engineer` |
| 5 Defense (masked AES) | `firmware-engineer` + `ml-engineer` |
| 6 Content / LinkedIn | `docs-writer` / `content-writer` |
| spec/plan/tasks gates | `spec-writer`, `planner`, `reviewer` |

---

## Phase 0: ChipWhisperer bring-up on macOS (do these one by one)

- [ ] **0.1 Identify exact hardware**: capture board (CW-Lite / CW-Nano / CW-Husky) and target (CW308 UFO + STM32/XMEGA, or CW-Lite 1-part). Write model numbers in `notes/hardware.md`.
- [ ] **0.2 Check Mac type**: Apple Silicon (arm64) vs Intel. ⚠️ Toolchain installs differ; record it.
- [ ] **0.3 Install Homebrew** (if missing): `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
- [ ] **0.4 Install USB lib** ⚠️ ChipWhisperer talks over libusb: `brew install libusb`
- [ ] **0.5 Install ARM toolchain**: `brew install --cask gcc-arm-embedded` (or `brew install arm-none-eabi-gcc`). Verify: `arm-none-eabi-gcc --version`
- [ ] **0.6 Create a Python env** ⚠️ use 3.9 to 3.11, not system Python: `python3 -m venv .venv && source .venv/bin/activate`
- [ ] **0.7 Install ChipWhisperer SW**: `pip install chipwhisperer jupyterlab` (or `git clone https://github.com/newaetech/chipwhisperer` + `pip install -e .` for the tutorials)
- [ ] **0.8 Plug in the board**, confirm macOS sees it: `system_profiler SPUSBDataType | grep -i newae`
- [ ] **0.9 Detect from Python**: `import chipwhisperer as cw; scope = cw.scope(); print(scope)`. ⚠️ If it can't claim USB, replug / ensure nothing else holds it.
- [ ] **0.10 Launch Jupyter**: `jupyter lab` and open the bundled tutorials.
- [ ] **0.11 Run SCA101 Lab 2 (capturing traces)** end-to-end (build, flash, capture). Capture a few power traces and plot them.
- [ ] **0.12 Record a verified baseline** in `notes/setup-verified.md` with versions + what worked.

## Phase 1: Target firmware (AES)
- [ ] **1.1** Build & flash the unprotected `simpleserial-aes` firmware to the target.
- [ ] **1.2** Verify encryption over serial: send a plaintext, get the expected ciphertext for a known key.
- [ ] **1.3** Record the trigger setup (GPIO trigger on encryption start) so captures align.

## Phase 2: Trace capture
- [ ] **2.1** Capture N traces with a *fixed* key + random plaintexts (start N≈5,000).
- [ ] **2.2** Capture a separate set with *random* key + random plaintext (profiling/attack split).
- [ ] **2.3** Save traces + metadata (plaintext, key, ciphertext) to disk (`.npy` / `.npz`).
- [ ] **2.4** Sanity-plot traces; confirm alignment and SNR around the first S-box round.

## Phase 3: Classical baseline (CPA), proves the leak before ML
- [ ] **3.1** Implement Correlation Power Analysis (Hamming-weight of S-box output) to recover 1 key byte.
- [ ] **3.2** Recover the full 16-byte key with CPA; note how many traces it took.
- [ ] **3.3** This is the "it definitely leaks" control before the neural net.

## Phase 4: Deep-learning side-channel attack (the headline)
- [ ] **4.1** Labels = S-box(plaintext ⊕ key) for the targeted byte (ID or HW model).
- [ ] **4.2** Preprocess: trim to the point-of-interest window, standardize/normalize.
- [ ] **4.3** Build a small CNN (Conv, BN, Pool, then dense) in PyTorch/TF on the MacBook.
- [ ] **4.4** Train the profiling model on the random-key set.
- [ ] **4.5** Attack: rank key guesses on the fixed-key set; measure **guessing entropy** vs #traces.
- [ ] **4.6** Recover the full key; compare #traces needed vs CPA (Phase 3).

## Phase 5: Defense (Part 2 of the post)
- [ ] **5.1** Flash a masked / shuffled AES implementation to the target.
- [ ] **5.2** Re-run the CPA and CNN attacks against the protected target.
- [ ] **5.3** Show the attack now needs far more traces (or fails); quantify the difference.

## Phase 6: Content / LinkedIn
- [ ] **6.1** Capture screenshots: trace plots, CPA correlation peak, guessing-entropy curve.
- [ ] **6.2** Record a short screen video of the key being recovered.
- [ ] **6.3** Draft Post 1 (the attack) and Post 2 (the defense).
- [ ] **6.4** Write a clean repo README so people can follow along.

## Phase 7: Documentation correctness QA
- [x] **7.1** Team fact-check pass (done 2026-06-03): three reviewer agents verified every
  claim/number/figure in the public and teaching docs (primer md/tex, `docs/LEARNING.md`,
  `README.md`, `content/post1-attack.md`, `content/post2-defense.md`, `content/TRACEABILITY.md`)
  against ground truth (`results/*.json`, `src/dlsca/` code, `firmware/aes-masked/`,
  `notes/approvals.md`). Primer and LEARNING.md verified fully correct (no changes). Fixes: (a)
  removed stale "pending hardware" text in `post1-attack.md` that contradicted the completed US3;
  (b) corrected a broken `contracts/` path in `TRACEABILITY.md`; (c) added the whole-firmware fit
  numbers (ROM 17.90% / RAM 45.70%) to `firmware/aes-masked/BUILD.md` so the traceability citation
  resolves. Primer source unchanged, so the PDF did not need rebuilding. Humanizer pass: edited
  prose clean, zero em/en dashes across all docs.

## Phase 8: Masking test suite (data stays SAFE and stays RECOVERABLE)

Goal: prove two things together, not just one. (A) Correctness: after masking, the original
data is still fully recoverable (encrypt then decrypt returns the exact plaintext, and the
masked ciphertext equals standard AES). (B) Safety: the secret key does not leak (the attacks
fail). A pass requires BOTH to hold at once. New tests go in `tests/`; new checks reuse the
saved masked traces in `traces/` and results in `results/` (no hardware needed for the analysis
parts). Requested 2026-06-04.

> **DONE 2026-06-04** (run via tester agents + a live hardware roundtrip). New foundation:
> `src/dlsca/aes_ref.py` (verified AES-128 decrypt) and `firmware/aes-masked/test/masked_cli.c`
> (host CLI for the real masked C). Tests: `tests/test_masked_correctness.py` (4),
> `tests/test_masked_safety.py` (7); full suite 50 passed. Verdict artifact
> `results/masking_verdict.json` = "PASS - data protected AND fully recoverable".

### Group A - correctness (we get the original data back)
- [x] **8.1** Masked encrypt equals standard AES: 1000 random (key, plaintext, mask seed) cases,
  masked C output == `aes128_encrypt_block`. PASS.
- [x] **8.2** Roundtrip recovery: 1000 cases, `aes128_decrypt_block(masked_ct, key) == pt`. PASS.
  Original data fully recovered.
- [x] **8.3** Output independent of the mask: each fixed (pt, key) over 60 mask seeds gives one
  identical ciphertext. PASS.
- [x] **8.4** On-hardware data recovery: decrypted ciphertexts saved in `traces/masked_*.npz`
  back to their recorded plaintexts (seeded 300-row subset per set). PASS. Also confirmed LIVE:
  16 fresh masked encryptions on the Nano, 16/16 decrypt back to the original
  (`notes/approvals.md#2026-06-04-live-roundtrip-masked`).
- [x] **8.5** Masked == unprotected ciphertext (interoperable): masked C output == reference AES
  (which the unprotected firmware implements). PASS.

### Group B - safety (the key does not leak)
- [x] **8.6** CPA fails on masked: `traces_to_rank0 == null`, key not recovered. PASS.
- [x] **8.7** CNN fails on masked: `traces_to_rank0 == null`, key not recovered. PASS.
- [x] **8.8** First-order leakage gone: max HW(Sbox) correlation unprotected ~0.82 vs masked
  ~0.06 (about 13x lower, at the noise floor) over the active S-box window. PASS.
- [x] **8.9** Same CPA pipeline both targets: all 16 byte ranks 0 on unprotected (recovered),
  not all 0 on masked (not recovered). PASS.

### Group C - the combined claim
- [x] **8.10** Safe AND correct together: `scripts/us3_verdict.py` writes
  `results/masking_verdict.json` asserting roundtrip recovery AND both attacks failing, plus the
  unprotected baseline. Verdict: PASS. 
- [x] **8.11** Mask freshness / no fixed-mask shortcut: at the leakiest unprotected (byte, sample)
  the masked correlation is ~0.01 and masked ciphertexts are essentially all unique, ruling out a
  stale/fixed mask. PASS.

---

## Notes / blockers
<!-- log issues + fixes here as you hit them -->
