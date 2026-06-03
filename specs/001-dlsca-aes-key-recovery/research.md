# Phase 0 Research: DLSCA AES-128 Key Recovery + Masking Defense

All decisions resolve the Technical Context. No `NEEDS CLARIFICATION` remain. Decisions
respect the constitution (reproducibility, hardware-safety, measure-don't-claim) and the
spec clarifications (identity/256-class CNN, full 16-byte key, first-order masking, 10× bar).

---

## D1. ML framework: PyTorch (not TensorFlow)

- **Decision**: PyTorch (`torch`), running on Apple-Silicon **MPS** when available, else CPU.
- **Rationale**: The headline target is a MacBook with no CUDA GPU; PyTorch's MPS backend
  gives a real speedup on Apple Silicon while staying CPU-portable for Intel. The CNN here is
  small, so framework choice is not performance-critical. PyTorch's explicit training loop is
  easier to make deterministic (single `seeds.py` controlling `torch`, `numpy`, and the data
  split), which matters for reproducibility (Constitution III). README already names PyTorch.
- **Alternatives considered**: TensorFlow/Keras (heavier macOS install via `tensorflow-macos`/
  `tensorflow-metal`, more version-pinning friction); plain NumPy MLP (insufficient for the
  CNN headline). The ASCAD reference implementations exist in both frameworks, so prior-art
  porting is not a deciding factor.

## D2. Trace storage: NumPy `.npz` + JSON capture manifest

- **Decision**: One `.npz` per capture campaign holding `traces` (float32 [N×S]),
  `plaintexts`/`keys`/`ciphertexts` (uint8 [N×16]); a sidecar `<name>.manifest.json` records
  capture config (board, sample rate, samples, gain, trigger, firmware hash, date, seed).
- **Rationale**: `.npz` is the de-facto ChipWhisperer/SCA interchange format, loads lazily,
  and keeps traces + labels atomic so analysis re-runs without the hardware (Constitution III,
  FR-006, SC-005). A separate human-readable manifest makes provenance auditable and supports
  the approvals/baseline notes (Constitution I/IV).
- **Alternatives considered**: ChipWhisperer's native project format (couples data to the CW
  project tooling, harder for a clean-machine reader); HDF5/ASCAD `.h5` (great for huge
  datasets but adds an `h5py` dependency we don't need at ≤50k traces); CSV (too large/slow,
  loses dtype).

## D3. CNN architecture: compact ASCAD-style 1-D CNN, identity (256-class) output

- **Decision**: Small 1-D CNN, a few `Conv1d → BatchNorm → ReLU → AvgPool` blocks, then
  flatten → dense → **256-way softmax** (identity model, label = S-box(p⊕k) value), trained
  with cross-entropy. Per-byte attack model (one model reused across bytes, or one per byte;
  decided in implementation), POI-windowed standardized input.
- **Rationale**: Matches the spec clarification (identity / 256-class, full key). An
  ASCAD-style compact CNN is the well-established DLSCA baseline, trains on a laptop, and is
  strong enough to reach rank 0 on an unprotected software-AES target. Output over 256 classes
  feeds directly into the log-likelihood key-ranking step (D5).
- **Alternatives considered**: MLP (weaker on misaligned/jittered traces); Hamming-weight
  9-class head (rejected by clarification, weaker, used only by the CPA control); large
  ResNet-style nets (unnecessary for an unprotected target, slower to train, harder to keep
  reproducible).

## D4. Two leakage models, one per attack, by design

- **Decision**: CPA control uses the **Hamming-weight** of the S-box output (FR-008); the CNN
  uses the **identity** S-box-output value (FR-009). Both target the first-round S-box of
  (plaintext ⊕ key) for the attacked byte.
- **Rationale**: This is intentional, not an inconsistency: CPA correlates a scalar
  power-model (HW is the standard, strongest first-order CPA model for this leakage), while the
  profiling CNN learns the full conditional distribution and benefits from the higher-
  information identity label. Using each model where it is strongest makes the CPA-vs-CNN
  comparison (SC-001 vs SC-002) a fair "classical best vs deep best".
- **Alternatives considered**: Forcing both to HW (handicaps the CNN); forcing both to
  identity (CPA on 256-valued identity is weaker/needs templates). Neither serves the
  control-then-headline narrative.

## D5. Attack metric: incremental log-likelihood key ranking → guessing entropy

- **Decision**: For each candidate key byte, accumulate per-trace log-probabilities
  (CNN: model output for the hypothesized S-box value; CPA: correlation peak) over a growing
  number of attack traces; report **key rank** (position of the correct byte) and **guessing
  entropy** (rank averaged over several random trace-orderings) vs. number of traces.
- **Rationale**: Guessing entropy vs #traces is the standard, honest DLSCA success metric the
  spec mandates (FR-010, SC-002) and the basis of the 10× defense bar (SC-003). Averaging over
  shuffled orderings guards against lucky-ordering artifacts (Constitution V, edge case).
- **Alternatives considered**: Single-ordering rank (noisy, can look lucky); accuracy on the
  intermediate value (doesn't translate to key-recovery effort).

## D6. Reproducibility mechanics

- **Decision**: A single `src/dlsca/seeds.py` seeds Python `random`, NumPy, and `torch`
  (incl. MPS/CPU determinism flags) from one recorded integer; the seed and full library
  versions (`pip freeze` → `requirements.txt`) and host/toolchain versions go in `notes/`.
  Notebooks call `seeds.set_all(SEED)` in their first cell and run top-to-bottom.
- **Rationale**: Directly implements Constitution III / FR-011 / SC-005. One seed source
  avoids the classic "forgot to seed the dataloader" non-determinism.
- **Alternatives considered**: Per-notebook ad-hoc seeding (error-prone); not seeding (fails
  the reproducibility gate).

## D7. Masking countermeasure: first-order Boolean masking on the target

- **Decision**: Build a first-order Boolean-masked AES firmware variant (`firmware/aes-masked`)
  (masked S-box / masked state so first-order power leakage of the S-box output is removed),
  flashed to the same target. Shuffling and higher-order masking are out of scope (spec).
- **Rationale**: Matches the clarification (first-order masking only). First-order masking is
  the canonical, well-documented SCA countermeasure and is exactly what defeats a first-order
  CPA and a first-order-trained CNN, producing the SC-003 result. ChipWhisperer ships
  masked-AES reference targets, reducing firmware risk.
- **Alternatives considered**: Shuffling (deferred, a different mechanism, harder to attribute);
  hiding/desync (out of scope); higher-order masking (overkill for the demonstration).

## D8. Hardware-safety workflow (Constitution I)

- **Decision**: Discrete, individually-approved tasks for: toolchain/SW installs, plugging/
  claiming the USB device, each firmware **build+flash**, and any capture run that drives the
  target. Each approval is logged in `notes/` with date + what was approved. Pure analysis
  tasks (operating on saved `.npz`) carry **no** gate.
- **Rationale**: Implements per-action approval (I) while keeping the fast inner loop
  (analysis on saved data) friction-free, which also reinforces reproducibility (you mostly
  work from saved traces).
- **Alternatives considered**: Single up-front blanket approval (violates "per-action, no
  approve-all"); gating analysis too (needless friction, discourages reproducible re-runs).

## D9. Capture orchestration via the ChipWhisperer Python API

- **Decision**: Use `chipwhisperer` (`cw.scope()`, `cw.target()`, `cw.program_target()`,
  `cw.capture_trace()`) wrapped in `src/dlsca/capture.py`; trigger on the firmware's GPIO at
  encryption start; record scope config into the manifest (D2).
- **Rationale**: The supported, documented path (matches the bundled SCA101/SCA201 tutorials),
  handles flashing + serial + capture coherently, and centralizing it in one module keeps the
  hardware surface small and the notebooks thin (Constitution III/I).
- **Alternatives considered**: Raw libusb/serial (reinvents the SDK, fragile); third-party
  capture tools (unnecessary, the kit's API is sufficient).

---

## Open items intentionally deferred to bring-up (empirical, not blocking)

- Exact board model + host arch → recorded in `notes/hardware.md` (BACKLOG 0.1 to 0.2).
- Final trace counts (the ~5k start and the 10×-budget ceiling) → tuned from observed SNR /
  guessing-entropy convergence and recorded with each campaign.
- POI window bounds → chosen from the SNR plot around the first-round S-box (BACKLOG 2.4).
