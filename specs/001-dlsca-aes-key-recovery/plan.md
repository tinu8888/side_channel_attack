# Implementation Plan: DLSCA AES-128 Key Recovery + Masking Defense

**Branch**: `001-dlsca-aes-key-recovery` | **Date**: 2026-05-31 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-dlsca-aes-key-recovery/spec.md`

## Summary

Recover an AES-128 key from a ChipWhisperer target's power traces. A classical
CPA control proves the leak, then a profiling CNN (the DLSCA headline, identity /
256-class model, full 16-byte key) recovers it. Then deploy a first-order Boolean-masked AES and show
neither attack reaches key rank 0 within 10× the unprotected trace budget. Delivered as a
reproducible repo (pinned toolchain, saved traces + metadata, fixed seeds, runnable
notebooks) plus a two-part public writeup.

Technical approach: ChipWhisperer Python API drives capture on a macOS host; firmware
(`simpleserial-aes` unprotected + a first-order-masked variant) is built with the ARM
embedded toolchain and flashed via the ChipWhisperer; analysis is NumPy (CPA) and PyTorch
(CNN) in Jupyter notebooks plus an importable, unit-testable `src/dlsca` Python package.

## Technical Context

**Language/Version**: Python 3.11 (supported 3.9 to 3.11); C11 for target firmware (built with
`arm-none-eabi-gcc`, ChipWhisperer firmware makefiles).

**Primary Dependencies**: `chipwhisperer` (capture + flashing API), `numpy`, `scipy`,
`matplotlib` (CPA + plots), `torch` (CNN, Apple-Silicon MPS / CPU), `jupyterlab`,
`pytest` (host tests). Target firmware uses the ChipWhisperer `simpleserial` + `crypto`
sources that ship with the kit.

**Storage**: Local filesystem. Traces + metadata in NumPy `.npz` (one archive per capture
campaign: `traces`, `plaintexts`, `keys`, `ciphertexts` arrays + a sidecar JSON capture
manifest). Trained models as `.pt` (PyTorch state dict + a JSON model card). No database.

**Testing**: `pytest` for host-side logic (CPA correlation math, S-box/leakage labels,
preprocessing, guessing-entropy/key-rank computation) on synthetic + recorded traces;
hardware-in-the-loop (HIL) manual verification on the real target for capture, flashing,
and end-to-end attack (Constitution VI).

**Target Platform**: macOS host (Apple Silicon arm64 or Intel x86_64) for capture
orchestration and CNN training; embedded target = ChipWhisperer-supported AES target
(primary assumption: CW308 UFO + STM32F4, or single-part CW-Lite/Nano target). Exact board
recorded at bring-up.

**Project Type**: Research project with three cooperating parts (target firmware + capture
orchestration + ML/analysis), not a web/mobile app. Single repo, multiple top-level dirs.

**Performance Goals**: CPA over ~5k traces completes in seconds to minutes on the laptop; CNN
profiling trains to convergence on the laptop (MPS/CPU) in roughly ≤1 hour; key recovery
(rank 0) achievable well within the captured attack-set size on the unprotected target.

**Constraints**: Constitution-bound. Every flash/install/USB/power action is
human-approved (I); own hardware + self-generated test keys only (II); reproducible
(pinned versions, saved traces+metadata, fixed seeds, top-to-bottom notebooks) (III); CPA
control before the CNN is trusted (V); verified on the real target (VI). Offline-capable;
no cloud GPU.

**Scale/Scope**: ~5k fixed-key (attack) traces + a separate random-key (profiling) set
(starting points, tuned empirically up to ~50k for the 10× defense budget); 16 key bytes;
2 firmware variants (unprotected, first-order masked); ~1 to 2 capture campaigns per variant.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

The constitution (`.specify/memory/constitution.md`, v1.0.0) has 7 principles. Gate status:

| # | Principle | Plan compliance | Status |
|---|-----------|-----------------|--------|
| I | Hardware Safety & Explicit Human Approval | All flash/install/USB/power steps are isolated into discrete, human-approved tasks; capture/analysis tasks (which only read saved data) are not gated. No "approve all". | ✅ PASS |
| II | Authorized & Ethical Scope | Only the operator's own ChipWhisperer kit; all keys/plaintexts/traces are self-generated test material; no third-party/production targets. | ✅ PASS |
| III | Reproducibility End-to-End | Pinned `requirements.txt` + recorded toolchain/host in `notes/`; traces saved with metadata + capture manifest; global seed fixed and recorded; notebooks run top-to-bottom. | ✅ PASS |
| IV | Verified Baseline Before Building | Phase 0 (bring-up) establishes & records build→flash→capture→plot baseline in `notes/setup-verified.md` before any attack work; documented GPIO trigger for alignment. | ✅ PASS |
| V | Measure, Don't Claim | CPA control (HW model) recovers the key before the CNN is trusted; attack quality always reported as guessing entropy / key rank vs #traces; defense judged by the 10× bar; partial/negative results reported. | ✅ PASS |
| VI | Verify on the Real Target | Host unit tests cover math only; a feature is "done" only after HIL verification against real captured traces. | ✅ PASS |
| VII | Clear, Honest Public Communication | Every writeup figure maps to a repo artifact (script/notebook + saved result); README reproduces CPA from saved traces; prior work credited; attack paired with defense. | ✅ PASS |

**Initial gate: PASS**. No violations, Complexity Tracking not required.
**Post-design re-check (after Phase 1): PASS**. The design below introduces no new
constitutional risk (data contracts are read-only schemas; the only hardware-touching
contract, `simpleserial`, is exercised solely through approved capture/flash tasks).

## Project Structure

### Documentation (this feature)

```text
specs/001-dlsca-aes-key-recovery/
├── plan.md              # This file
├── research.md          # Phase 0 output: tech decisions
├── data-model.md        # Phase 1 output: entities & schemas
├── quickstart.md        # Phase 1 output: clean-machine reproduction
├── contracts/           # Phase 1 output: data + interface contracts
│   ├── trace-dataset.md         # .npz layout + JSON capture manifest
│   ├── model-card.md            # trained-model artifact contract
│   ├── attack-result.md         # guessing-entropy / key-rank result schema
│   └── simpleserial-protocol.md # host↔target serial contract for capture
└── tasks.md             # Phase 2 output (/speckit-tasks, NOT created here)
```

### Source Code (repository root)

```text
firmware/                      # C target firmware (built with arm-none-eabi-gcc)
├── aes-unprotected/           # simpleserial-aes baseline (BACKLOG Phase 1)
└── aes-masked/                # first-order Boolean-masked AES variant (BACKLOG Phase 5)

src/dlsca/                     # importable, unit-tested Python package (host-side)
├── __init__.py
├── capture.py                 # ChipWhisperer capture orchestration (scope/target setup, trigger)
├── dataset.py                 # .npz read/write + capture manifest (the trace-dataset contract)
├── leakage.py                 # AES S-box, HW model (CPA) + identity labels (CNN); FR-008/009
├── cpa.py                     # Correlation Power Analysis (NumPy); FR-008
├── preprocess.py             # POI windowing, standardization (FR-009)
├── model.py                   # CNN architecture + train/save/load (PyTorch); FR-009/010
├── attack.py                  # key-rank / guessing-entropy ranking engine; FR-010
└── seeds.py                   # central seed control (FR-011)

notebooks/                     # Jupyter: the runnable, reproducible story
├── 00_bringup.ipynb           # detect scope, capture+plot one trace (Phase 0)
├── 01_capture.ipynb           # capture fixed-key + random-key sets → .npz (Phase 2)
├── 02_cpa_baseline.ipynb      # CPA full-key recovery (Phase 3)
├── 03_cnn_dlsca.ipynb         # train CNN, recover full key, GE curve (Phase 4)
└── 04_defense.ipynb           # masked target: re-run CPA+CNN, 10× bar (Phase 5)

tests/                         # pytest: host-side logic only (Constitution VI)
├── test_leakage.py            # S-box, HW, identity labels
├── test_cpa.py                # CPA recovers key on synthetic/recorded traces
├── test_preprocess.py
├── test_attack.py             # key-rank / guessing-entropy correctness
└── test_dataset.py            # .npz round-trip + manifest validation

traces/                        # captured .npz datasets + manifests (git-ignored if large)
models/                        # trained .pt + model cards
notes/                         # hardware.md, setup-verified.md, approvals log (Constitution I/III/IV)
results/                       # generated figures + metrics backing the writeup (Constitution VII)
content/                       # LinkedIn Part 1 (attack) + Part 2 (defense) drafts (Phase 6)
requirements.txt               # pinned host dependencies (Constitution III)
```

**Structure Decision**: Research-project layout (not the single/web/mobile defaults).
Firmware, host Python package, notebooks, and tests are separated so that (a) host logic is
unit-testable independent of hardware (Constitution VI), (b) notebooks stay thin
(orchestration in `src/dlsca`, narrative in notebooks), keeping them runnable top-to-bottom
(Constitution III), and (c) hardware-touching code (`capture.py`, firmware) is isolated from
pure analysis (`cpa.py`, `attack.py`, `model.py`) so approval gates (Constitution I) apply
to a small, clear surface.

## Complexity Tracking

> No constitutional violations; this section intentionally left empty.
