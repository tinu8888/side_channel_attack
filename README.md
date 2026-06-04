# AI side-channel attack on ChipWhisperer (DLSCA)

Recover a secret AES key from a chip's **power consumption** using a neural network,
with no access to the key itself. A hands-on **AI + embedded + hardware security** project.

> Status: 🟢 **US1 + US2 + US3 done.** AES-128 key recovered on a CW-Nano by CPA (~100 traces) **and** by a CNN/DLSCA (~12 traces, ~8× fewer). **US3 defense achieved on the same board:** an own first-order masked AES (written in C for the Cortex-M0, since the kit's masked AES is Cortex-M4/AVR only) defeats both attacks: neither CPA nor the CNN recovers the key in 5000 traces (see [`results/us3_defense_ge.png`](results/us3_defense_ge.png), [`firmware/aes-masked/`](firmware/aes-masked/)).
> Target: flagship LinkedIn post (2-part: attack, then defense)

🎓 **New to side-channel attacks?** Start with the beginner's guide: [`docs/LEARNING.md`](docs/LEARNING.md) (plain-language, step by step, no prior background needed).

📄 **Two-page illustrated primer (PDF):** [`docs/primer/simple-attack-and-defense.pdf`](docs/primer/simple-attack-and-defense.pdf) (how a key leaks and how masking stops it, with diagrams).

📄 **Full US1 walkthrough** (goal, how to run, how to test, what to expect, how it was achieved): [`docs/US1_AES_KEY_RECOVERY.md`](docs/US1_AES_KEY_RECOVERY.md)

### Results (the writeup)
- [`content/post1-attack.md`](content/post1-attack.md): Part 1, the attack. CPA (~100 traces) vs a CNN/DLSCA (~12 traces, ~8× fewer). Covers what leaks and why the learned model wins.
- [`content/post2-defense.md`](content/post2-defense.md): Part 2, the masking defense. Achieved on the CW-Nano with an own Cortex-M0 first-order masked AES; both attacks fail at 5000 traces (`results/us3_defense_ge.png`).
- [`content/TRACEABILITY.md`](content/TRACEABILITY.md): every public claim/figure mapped to its generating artifact (SC-004).
- Key figures: `results/cpa_vs_cnn_ge.png` (the ~12 vs ~100 headline), `results/cpa_corr_peak.png`, `results/cpa_ge_curve.png`, `results/cnn_ge_curve.png`.

### Quick start: reproduce the key recovery (no hardware)
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e . --no-deps
pytest -q                         # 39 host tests
# with traces/unprotected_fixedkey.npz present, run notebooks/02_cpa_baseline.ipynb (Run All)
# → recovers 000102...0e0f, traces_to_rank0 = 100 (CPA)
# notebooks/03_cnn_dlsca.ipynb (Run All) → same key, traces_to_rank0 = 12 (CNN/DLSCA)
```

## What it does
While a target microcontroller runs AES, its power draw leaks hints about the data. We:
1. Capture thousands of **power traces** with the ChipWhisperer.
2. Train a **CNN** on the MacBook to map traces to key bytes.
3. Recover the secret key from the leakage (**DLSCA**).
4. *(Part 2, done)* Add a first-order **masking countermeasure** (own Cortex-M0 masked AES) and re-run the attacks: neither recovers the key in 5000 traces. See `content/post2-defense.md` and `results/us3_defense_ge.png`.

## Hardware
- ChipWhisperer-Nano (capture + onboard STM32F0 target) running unprotected `simpleserial-aes`. MacBook for CNN training (Apple-Silicon MPS).

## How this project is run (spec-kit + multi-agent team)
Installed with the **embedded profile** of `~/Desktop/spec-team-template`:
- **spec-kit from source** provides the `/speckit-*` skills (hyphenated).
- **multi-agent team** in `.claude/agents/`:
  - Core: `spec-orchestrator` (lead/router), `spec-writer`, `planner`, `reviewer`, `implementer`, `tester`, `docs-writer`
  - Embedded: `hardware-bringup`, `firmware-engineer`, `rtos-engineer`, `hil-tester`
  - Project-specific: `ml-engineer`, `content-writer`
- Routing + hardware-safety rules are in `CLAUDE.md`; phased tasks in `BACKLOG.md`.

### Workflow
```
/speckit-constitution   # review/refine the seeded embedded constitution
/speckit-specify        # what & why (AES key recovery + masking defense)
/speckit-clarify
/speckit-plan           # tech: chipwhisperer + Jupyter, NumPy CPA, PyTorch CNN
/speckit-tasks
/speckit-analyze
/speckit-implement      # spawn embedded + ml teammates in parallel here
```

⚠️ **Every flash / install / USB / power step is surfaced for human approval, never unattended.**

## References
- ChipWhisperer SCA101/SCA201 Jupyter tutorials (ship with the kit)
- Deep-Learning Side-Channel Analysis (DLSCA) literature

---
Part of my AI + embedded series. See ../../AI-Embedded-Project-Ideas.md (project #7).
