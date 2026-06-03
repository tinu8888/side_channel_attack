---
description: "Task list for DLSCA AES-128 key recovery + masking defense"
---

# Tasks: DLSCA AES-128 Key Recovery + Masking Defense

**Input**: Design documents from `specs/001-dlsca-aes-key-recovery/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: INCLUDED. Not as generic TDD, but because each file in `contracts/` defines
explicit **Test obligations** and the constitution mandates host-side unit tests
(Principle VI: math verified on host; III: reproducibility). Tests cover host logic only;
hardware behavior is verified hardware-in-the-loop (HIL) inside the relevant story tasks.

**Organization**: Tasks are grouped by user story (spec.md priorities) so each story is an
independently deliverable, demonstrable increment. User stories also map to `BACKLOG.md`
phases.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: US1 through US4 (user-story phases only; Setup/Foundational/Polish carry no label)
- **⚠️**: Hardware-safety gate for tasks that flash firmware, install SW, claim USB, or drive the
  target. Per-action human approval REQUIRED before running, logged in `notes/approvals.md`
  (Constitution I). Writing the *code* for these is not gated; *running* it is.

## Path Conventions

Research-project layout (plan.md): `firmware/`, `src/dlsca/`, `notebooks/`, `tests/`,
`traces/`, `models/`, `results/`, `notes/`, `content/` at repository root.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Repo skeleton, pinned environment, reproducibility scaffolding.

- [x] T001 Create the repository directory structure per plan.md (`firmware/{aes-unprotected,aes-masked}/`, `src/dlsca/`, `notebooks/`, `tests/`, `traces/`, `models/`, `results/`, `notes/`, `content/`) and a `.gitignore` that excludes large `traces/*.npz` and `models/*.pt` by default
- [x] T002 Create `requirements.txt` with pinned host dependencies (`chipwhisperer`, `numpy`, `scipy`, `matplotlib`, `torch`, `jupyterlab`, `pytest`) targeting Python 3.9 to 3.11 per research D1
- [x] T003 [P] Create the `src/dlsca/` package skeleton (`__init__.py` exporting the public modules) per plan.md structure
- [x] T004 [P] Implement `src/dlsca/seeds.py`: `set_all(seed)` seeds Python `random`, NumPy, and `torch` (MPS/CPU determinism flags) from one integer (research D6, FR-011)
- [x] T005 [P] Create `notes/` scaffolding: `hardware.md`, `setup-verified.md`, and `approvals.md` (approval-log template with date / action / what-was-approved columns) per Constitution I/III/IV
- [x] T006 [P] Add `pytest` config (`pyproject.toml` or `pytest.ini`) and an empty `tests/` package so the suite runs from a clean checkout

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Host-side modules + their tests that EVERY attack story depends on. These are
pure-software (operate on saved data), so they carry no hardware gate and unblock US1/US2/US3.

**⚠️ CRITICAL**: No user story attack work can begin until this phase is complete.

- [x] T007 [P] Implement `src/dlsca/leakage.py`: AES-128 S-box, `hamming_weight()` (CPA model), `identity_label()` (CNN 256-class), and `intermediate(plaintext, key, byte)` = S-box(p⊕k) (FR-008/009, research D4, data-model LeakageModel)
- [x] T008 [P] Implement `src/dlsca/dataset.py`: `.npz` `save`/`load`/`validate` + JSON capture manifest, per `contracts/trace-dataset.md` (shape/N checks, ciphertext + fixed/random-key invariants) (FR-006)
- [x] T009 [P] Implement `src/dlsca/preprocess.py`: POI windowing + standardization (store/restore mean/std) per research D3 and `contracts/model-card.md`
- [x] T010 Implement `src/dlsca/attack.py`: `key_rank()`, `guessing_entropy()` (averaged over N orderings), and `run() → AttackResult` JSON per `contracts/attack-result.md` (FR-010, research D5); depends on T007
- [x] T011 [P] Implement `src/dlsca/capture.py`: ChipWhisperer orchestration (`connect`, `program`, `capture_trace`, `campaign`) per `contracts/simpleserial-protocol.md`; hardware-touching functions raise a clear "needs approval" guard and write `approval_ref` into the manifest (Constitution I, research D9). `connect()` MUST catch a USB-claim failure and surface an actionable error plus remediation (replug / release the device / check no other process holds it) rather than failing silently (spec Edge Case: "Host cannot claim the USB device"). Module authoring only; no capture is run here
- [x] T012 [P] Write `tests/test_leakage.py`: S-box correctness vs known vectors, HW range 0 to 8, identity range 0 to 255 (test obligation: data-model LeakageModel)
- [x] T013 [P] Write `tests/test_dataset.py`: `save`→`load` round-trip, N-mismatch raises, `validate` flags a corrupted ciphertext row + fixed/random-key invariant (test obligations: trace-dataset contract)
- [x] T014 [P] Write `tests/test_preprocess.py`: windowing bounds + standardization round-trip (mean≈0/std≈1, restorable)
- [x] T015 [P] Write `tests/test_attack.py`: on synthetic leakage with a known key, `key_rank`→0 with enough traces, `guessing_entropy` trends to 0, `traces_to_rank0` is `null` when a byte never reaches rank 0 (test obligations: attack-result contract)

**Checkpoint**: Host attack engine is unit-tested green (`pytest -q`) before touching hardware.

---

## Phase 3: User Story 1 - Prove the leak: capture + CPA key recovery (P1) 🎯 MVP

**Goal**: Bring up the ChipWhisperer on macOS, capture traces from the operator's own
unprotected-AES target, and recover the full 16-byte key with CPA. (BACKLOG Phases 0 to 3.)

**Independent Test**: From the operator's board, capture a fixed-key set + run CPA on the
S-box output → all 16 key bytes match the known key; trace count recorded. A second person
re-runs CPA from the saved `.npz` on a clean machine and gets the same key (SC-005).

- [x] T016 [US1] Set up `firmware/aes-unprotected/` build (Makefile referencing the kit's `simpleserial-aes` + crypto sources, ARM toolchain) producing a flashable binary (BACKLOG 1.1)
- [x] T017 ⚠️ [US1] Install toolchain/SW on macOS (`brew install libusb`, ARM toolchain, `pip install -r requirements.txt`); approval-gated; log in `notes/approvals.md` (BACKLOG 0.3 to 0.7)
- [x] T018 ⚠️ [US1] Create + run `notebooks/00_bringup.ipynb`: detect scope (`cw.scope()`), capture and plot one power trace; approval-gated (BACKLOG 0.8 to 0.11, FR-003)
- [x] T019 [US1] Record the verified baseline in `notes/setup-verified.md` + exact board/host in `notes/hardware.md`, and note in `notes/hardware.md` whether the kit ships a first-order masked-AES target (`simpleserial-aes` masked build); this sizes T030 (FR-003/004, SC-006, Constitution IV)
- [x] T020 ⚠️ [US1] Build + flash `aes-unprotected`; verify a known (key, plaintext) returns the correct AES-128 test-vector ciphertext over serial; approval-gated (BACKLOG 1.2, simpleserial contract HIL)
- [x] T021 [US1] Implement `src/dlsca/cpa.py`: Correlation Power Analysis over the HW model, producing per-candidate scores consumable by `attack.run()` (FR-008); depends on T007/T010
- [x] T022 [P] [US1] Write `tests/test_cpa.py`: CPA recovers the key on synthetic HW-leakage traces (host-only, no hardware)
- [x] T023 ⚠️ [US1] Create + run `notebooks/01_capture.ipynb`: capture a fixed-key set (~5k, random plaintexts) and a separate random-key profiling set → `traces/*.npz` + manifests; sanity-plot alignment/SNR around the first-round S-box; approval-gated (FR-005/006/007, BACKLOG 2.1 to 2.4)
- [x] T024 [US1] Create + run `notebooks/02_cpa_baseline.ipynb`: recover the full 16-byte key by CPA, record `traces_to_rank0` → `results/cpa_aes-unprotected.json` (SC-001, BACKLOG 3.1 to 3.3)
- [x] T025 [US1] Verify reproduction: re-run `02_cpa_baseline.ipynb` from saved `.npz` only (no hardware) and confirm identical recovered key (SC-005, Constitution III)

**Checkpoint**: MVP. The chip's key is read from power, proven by a classical control, and
reproducible from saved traces. Demonstrable as a standalone LinkedIn artifact.

---

## Phase 4: User Story 2 - DLSCA: recover the key with a CNN (P2)

**Goal**: Train an identity-model (256-class) CNN on the profiling set and recover the full
key from the attack set, reporting guessing entropy vs #traces. (BACKLOG Phase 4.)

**Independent Test**: Train on the random-key set, attack the fixed-key set → full key
reaches rank 0; GE-vs-traces curve produced; result reproducible under the fixed seed.

- [x] T026 [US2] Implement `src/dlsca/model.py`: compact 1-D CNN (`build`/`train`/`save`/`load`) with 256-class identity head + model card, per research D3 and `contracts/model-card.md` (FR-009); depends on T009 (preprocess), T004 (seeds)
- [x] T027 [P] [US2] Write `tests/test_model.py`: `save`→`load` restores identical predictions; loaded card re-applies `poi_window`/`normalization` (test obligations: model-card contract)
- [x] T028 [US2] Create + run `notebooks/03_cnn_dlsca.ipynb`: train the CNN on the random-key set, recover the full 16-byte key from the fixed-key set, plot guessing entropy vs #traces, compare trace budget to CPA → `results/cnn_aes-unprotected.json` (FR-010, SC-002); uses `attack.py` from T010
- [x] T029 [US2] Verify reproducibility: fixed-seed re-run of training+attack recovers the same key; record seed + versions (FR-011, Constitution III)

**Checkpoint**: The DLSCA headline works on the unprotected target and is reproducible.

---

## Phase 5: User Story 3 - Defense: masked AES defeats the attack (P3)

**Goal**: Flash a first-order Boolean-masked AES and show neither CPA nor the CNN reaches
key rank 0 within 10× the unprotected trace budget. (BACKLOG Phase 5.)

> ✅ **DONE (2026-06-02).** Initial deferral (the kit's ANSSI/RIOUBSAES/KNARFRANK masked AES
> is Cortex-M4/AVR only; the Nano is Cortex-M0) was resolved by writing an own portable C
> first-order Boolean-masked AES for the M0 (`firmware/aes-masked/src/`). Flashed + HIL-verified
> + captured on the CW-Nano; both attacks fail at 5000 traces (CPA + CNN `traces_to_rank0=None`,
> mean key rank ~100), well past the 10× bar. Diagnosis trail and a fixed `connect()` clock bug
> are in `notes/approvals.md`. Result: `results/us3_defense_ge.png` + `results/{cpa,cnn}_aes-masked.json`.

**Independent Test**: With masked firmware flashed, capture an equivalent set and re-run the
identical CPA + CNN attacks → both fail to reach rank 0 within 10× budget; before/after
quantified.

- [x] T030 [US3] Set up `firmware/aes-masked/` build: own portable C first-order Boolean-masked AES (`src/dlsca_masked_aes.c` + `dlsca_aes_indep.c`) exposing the identical simpleserial command/response + trigger (FR-012); kit's masked AES is M4/AVR-only so implemented from scratch for the M0. Host attack code unchanged. Host-correct (FIPS-197 over 100k mask seeds), builds + fits CWNANO (ROM 17.9%/RAM 45.7%). See `firmware/aes-masked/BUILD.md`.
- [x] T031 ⚠️ [US3] Built + flashed `aes-masked` to the Nano; HIL-verified test-vector ciphertext over serial (key `000102…0f` → `69c4e0d8…b4c55a`); approval-gated, logged `notes/approvals.md#2026-06-02-flash-masked`.
- [x] T032 ⚠️ [US3] Captured masked fixed-key + random-key sets (N=5000 each) → `traces/masked_*.npz` + manifests; approval-gated, logged `notes/approvals.md#2026-06-02-capture-masked`.
- [x] T033 [US3] Re-ran the unchanged CPA + CNN on the masked traces (`scripts/us3_attack_masked.py`); applied the 10× bar: both fail at 5000 traces (`traces_to_rank0=None`) → `results/cpa_aes-masked.json`, `results/cnn_aes-masked.json`, before/after `results/us3_defense_ge.png` (FR-013, SC-003). (Implemented as `scripts/us3_*.py` rather than `notebooks/04_defense.ipynb`.)

**Checkpoint**: Part-2 defense result is established and quantified against the baseline.

---

## Phase 6: User Story 4 - Publish: two-part writeup + reproducible repo (P4)

**Goal**: Produce the two-part public writeup and a README that reproduces the work; every
public claim backed by a repo artifact. (BACKLOG Phase 6.)

**Independent Test**: A reader using only the README + saved traces reproduces the CPA
recovery; every figure maps to a generating notebook/script; prior work credited.

- [x] T034 [P] [US4] Generate the figures backing the posts into `results/` (raw trace plot, CPA correlation peak, GE-vs-traces curves for unprotected + masked) from the notebooks (SC-004 sources, BACKLOG 6.1)
- [x] T035 [P] [US4] Draft `content/post1-attack.md`: Part 1 (the attack: capture → CPA control → CNN), explaining *why* it leaks; cite ChipWhisperer SCA101/SCA201 + DLSCA literature (FR-014, Constitution VII)
- [ ] T036 [P] [US4] Draft `content/post2-defense.md`: Part 2 (masking defeats the attack), with the quantified 10× before/after (FR-014, Constitution VII)
- [x] T037 [US4] Update root `README.md`: clean reproduction instructions for the CPA recovery from saved traces, no hardware required (FR-015, SC-005)
- [x] T038 [US4] Verify traceability: every figure/claim in `content/` resolves to a `results/` artifact + generating cell (SC-004 = 100%); record the mapping

**Checkpoint**: Flagship two-part writeup complete and fully reproducible.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final reproducibility, quality, and compliance closeout.

- [ ] T039 [P] Freeze the environment: `pip freeze > notes/requirements.lock.txt` and record host arch + toolchain versions in `notes/hardware.md` (Constitution III, SC-006)
- [ ] T040 [P] Run the full host test suite green (`pytest -q`) from a clean checkout
- [ ] T041 [P] Polish `content/` for clarity (optionally via the humanizer skill): accurate, non-hype, attack paired with defense (Constitution VII)
- [ ] T042 Final constitution compliance check: every hardware action has a logged approval in `notes/approvals.md` (SC-007), seeds + versions recorded, no public claim without a backing artifact

---

## Dependencies & Execution Order

### Phase dependencies

- **Setup (P1)** → no deps; start immediately.
- **Foundational (P2)** → depends on Setup; **BLOCKS all user stories**.
- **US1 (P3)** → depends on Foundational. The MVP.
- **US2 (P4)** → depends on Foundational + US1's captured trace sets (uses the profiling/attack `.npz` and `attack.py`).
- **US3 (P5)** → depends on US1 + US2 existing as the baseline to measure against (re-runs their attacks unchanged).
- **US4 (P6)** → depends on US1 through US3 results.
- **Polish (P7)** → depends on all desired stories.

### Story independence notes

- US1 is fully independent and shippable alone (the MVP).
- US2 reuses US1's captured data; if re-scoped, US2 could capture its own sets, but as planned it consumes US1's `.npz`.
- US3 deliberately reuses US1+US2 attack code unchanged (that's the point of the comparison).

### Within a story

- Module code before the notebook that uses it (e.g., T021 `cpa.py` before T024 notebook).
- Foundational tests (T012 through T015) can run as soon as their module exists.
- ⚠️ Hardware tasks are strictly sequential per session and each needs approval.

---

## Parallel Opportunities

- **Setup**: T003, T004, T005, T006 in parallel (different files) after T001/T002.
- **Foundational**: T007, T008, T009, T011 in parallel (independent modules); then T010 (needs T007); tests T012 through T015 in parallel once their modules land.
- **US1**: T022 (`test_cpa.py`) is [P] and host-only, so it can be written while hardware tasks (T017/T018/T020/T023) await approval.
- **US4**: T034, T035, T036 in parallel (figures + two drafts are different files).
- **Polish**: T039, T040, T041 in parallel.
- ⚠️ Hardware-gated tasks (T017, T018, T020, T023, T031, T032) never run in parallel and never unattended.

### Parallel example: Foundational

```bash
# After Setup, launch the independent host modules together:
Task: T007 Implement src/dlsca/leakage.py
Task: T008 Implement src/dlsca/dataset.py
Task: T009 Implement src/dlsca/preprocess.py
Task: T011 Implement src/dlsca/capture.py
# Then T010 attack.py (depends on T007), then tests T012 through T015 in parallel.
```

---

## Implementation Strategy

### MVP first (US1 only)

1. Phase 1 Setup → 2. Phase 2 Foundational (tests green) → 3. Phase 3 US1.
4. **STOP & VALIDATE**: full key recovered by CPA + reproducible from saved traces.
5. This alone is a demonstrable result and a publishable post.

### Incremental delivery

US1 (prove the leak) → US2 (the CNN headline) → US3 (the defense) → US4 (publish). Each
adds value without breaking the previous; each is independently testable.

### Team / parallelization (per CLAUDE.md routing)

At `/speckit-implement`, host modules (`src/dlsca/*`) and tests can be split across
**implementer** + **tester** teammates on distinct files. Firmware tasks → **firmware-engineer**;
bring-up/flash/capture → **hardware-bringup** (+ **hil-tester** for HIL verification);
content → **docs-writer**/**content-writer**. ⚠️ Every flash/install/USB/capture step is
surfaced to the human for approval, never unattended (Constitution I).

---

## Notes

- Tests are host-only by design (Constitution VI: math on host, behavior on target). The
  real attacks are verified HIL inside US1 through US3.
- `[P]` = different files, no incomplete dependency. ⚠️ = human-approved hardware action.
- Commit after each task or logical group; record approvals as they happen in `notes/approvals.md`.
