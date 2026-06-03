# Quickstart: DLSCA AES-128 Key Recovery + Masking Defense

Two paths: **(A) reproduce the attack from saved traces** (no hardware, satisfies SC-005),
and **(B) full capture on your own ChipWhisperer** (hardware steps are human-approved per
Constitution I). ⚠️ = a step that needs explicit approval before it runs.

## Prerequisites

- macOS (Apple Silicon arm64 or Intel x86_64).
- Python 3.9 to 3.11.
- For path B only: your own ChipWhisperer kit + AES target, and the ARM embedded toolchain.

## Setup (both paths)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt        # pinned versions (Constitution III)
```

Record your environment once (reproducibility):

```bash
pip freeze > notes/requirements.lock.txt
python -c "import platform; print(platform.platform(), platform.machine())" >> notes/hardware.md
```

---

## Path A: Reproduce from saved traces (no hardware)

Given the published `traces/*.npz` in the repo:

```bash
jupyter lab
```

Run, top to bottom:

1. `notebooks/02_cpa_baseline.ipynb` → recovers the full 16-byte key by CPA; prints
   `traces_to_rank0` (**SC-001**). This is the clean-machine reproduction (**SC-005**).
2. `notebooks/03_cnn_dlsca.ipynb` → trains the identity-model CNN and recovers the full key;
   plots guessing entropy vs #traces (**SC-002**).
3. `notebooks/04_defense.ipynb` → re-runs both attacks on the masked-target traces; shows
   neither reaches rank 0 within 10× the unprotected budget (**SC-003**).

Each notebook's first cell calls `dlsca.seeds.set_all(SEED)` so results are deterministic
(**FR-011**). Every figure is written to `results/` and is the artifact behind a writeup
claim (**SC-004**).

Run the host test suite (no hardware needed):

```bash
pytest -q          # CPA math, labels, preprocessing, key-rank / guessing-entropy, dataset I/O
```

---

## Path B: Full capture on your own hardware

> Every step below marked ⚠️ flashes firmware / installs software / claims USB / drives the
> target and MUST be individually approved and logged in `notes/approvals.md` (Constitution I).
> Only your own hardware; only self-generated test keys (Constitution II).

1. ⚠️ Install toolchain/SW (BACKLOG 0.3 to 0.7): `brew install libusb`, ARM toolchain,
   `pip install chipwhisperer jupyterlab`.
2. ⚠️ Plug in the board; confirm detection (`00_bringup.ipynb`) and capture one plotted
   trace → record the verified baseline in `notes/setup-verified.md` (**FR-003/004**,
   Constitution IV).
3. ⚠️ Build + flash `firmware/aes-unprotected`; verify a known test vector over serial
   (BACKLOG 1.2).
4. ⚠️ `01_capture.ipynb`: capture a fixed-key set (~5k) and a random-key profiling set →
   `traces/*.npz` + manifests (**FR-005/006**).
5. Run Path A notebooks 02→03 on your captured data (CPA control before the CNN, per
   Constitution V).
6. ⚠️ Build + flash `firmware/aes-masked`; capture the equivalent set; run `04_defense.ipynb`
   for the 10× verdict (**FR-012/013**, **SC-003**).
7. Draft `content/` Part 1 (attack) + Part 2 (defense); confirm every figure traces to a
   `results/` artifact (**SC-004**, Constitution VII).

---

## Definition of done (acceptance)

| Check | Where |
|-------|-------|
| Full key recovered by CPA, trace count recorded | `02_cpa_baseline.ipynb` → `results/cpa_aes-unprotected.json` |
| Full key recovered by CNN + GE curve | `03_cnn_dlsca.ipynb` → `results/cnn_aes-unprotected.json` |
| Masked target: both attacks fail within 10× budget | `04_defense.ipynb` → `results/*_aes-masked.json` |
| Clean machine reproduces CPA from saved traces | Path A step 1 |
| Every public claim backed by a repo artifact | `content/` ↔ `results/` |
| No hardware action without recorded approval | `notes/approvals.md` |
