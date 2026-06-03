# Feature Specification: DLSCA AES-128 Key Recovery + Masking Defense

**Feature Branch**: `001-dlsca-aes-key-recovery`

**Created**: 2026-05-31

**Status**: Draft

**Input**: User description: "Recover an AES-128 key from ChipWhisperer power traces using a CNN (DLSCA), with a Part-2 defense showing masked AES defeats it. Milestones: macOS bring-up, trace capture, CPA baseline, CNN attack, defense, content. See BACKLOG.md."

## Overview

Demonstrate, on hardware the operator owns, that a 16-byte AES-128 key can be recovered
from a target microcontroller's **power consumption** alone. A classical
control (CPA) proves the leak exists, then a deep-learning attack (a CNN, i.e.
DLSCA) is the headline. Then flip it: deploy a **masked AES** countermeasure and show the
same attacks now need far more traces or fail outright. The end product is a reproducible
repo and a clear two-part public writeup (attack, then defense).

This is an **educational / defensive** exercise on the operator's own kit. No third-party,
production, or unauthorized hardware is involved; all keys and data are self-generated test
material (see Constitution Principle II).

## Clarifications

### Session 2026-05-31

- Q: What concrete pass/fail bar should the masking defense meet (resolving "substantially harder" in SC-003)? → A: The defense passes if neither CPA nor the CNN reaches key rank 0 even when given 10× the trace count that recovered the unprotected key.
- Q: What is the scope of the Part-2 countermeasure (US3)? → A: First-order Boolean-masked AES only; operation shuffling is out of scope (optional future stretch).
- Q: What counts as "done" for the CNN attack (US2 / SC-002)? → A: Full 16-byte key recovery (demonstrate on one byte first, then extend to all 16, each reaching rank 0).
- Q: Which leakage/label model should the CNN use (FR-009)? → A: Identity model, label = S-box output value (0 to 255), 256-class classification.

## User Scenarios & Testing *(mandatory)*

> The "user" is the operator/researcher running the project, plus the eventual public
> audience of the writeup. Each story below is an independently demonstrable result,
> something that can stand on its own as a milestone and a LinkedIn-worthy artifact.

### User Story 1 - Prove the leak: capture traces and recover the key with CPA (Priority: P1) 🎯 MVP

The operator brings up the ChipWhisperer on macOS, captures power traces from their own
target running unprotected AES-128, and recovers the full key using Correlation Power
Analysis (the classical control). This proves the capture→leak→recovery pipeline works
before any neural network is trusted.

**Why this priority**: It is the smallest end-to-end slice that delivers the core value
("the chip leaks its key, and I can read it from power"). Everything else builds on a
verified capture pipeline and a confirmed leak. Per Constitution Principle V, this control
must exist before the CNN result is believed.

**Independent Test**: With the operator's own board attached, capture a trace set with a
fixed key + random plaintexts, run CPA on the S-box output, and confirm all 16 key bytes
match the known key. Record the number of traces required.

**Acceptance Scenarios**:

1. **Given** the ChipWhisperer kit and an approved toolchain install on macOS, **When** the
   operator runs the bring-up steps, **Then** the host detects the board and captures a
   plotted power trace from the target running AES.
2. **Given** a captured fixed-key trace set with metadata, **When** CPA is run against the
   S-box output (Hamming-weight model), **Then** the recovered 16-byte key equals the known
   key, and the trace count needed is recorded.
3. **Given** the captured traces, **When** a second person re-runs the CPA analysis from the
   saved trace files on a clean environment, **Then** they obtain the same recovered key
   without re-capturing.

---

### User Story 2 - DLSCA: recover the key with a CNN (Priority: P2)

The operator trains a convolutional neural network on profiling traces and uses it to
recover the key from a separate attack trace set, reporting attack quality as **guessing
entropy / key rank vs. number of traces**.

**Why this priority**: This is the project headline (the "AI" in the AI-side-channel
story), but it depends on a working capture pipeline and is only credible once the CPA
control (US1) confirms the leak.

**Independent Test**: Train the CNN on the profiling (random-key) set, attack the
fixed-key set, and confirm the correct key byte/full key reaches rank 0; plot guessing
entropy vs. number of attack traces and compare the trace budget against CPA.

**Acceptance Scenarios**:

1. **Given** a profiling trace set and a labeled point-of-interest window, **When** the CNN
   is trained, **Then** training completes on the operator's laptop and the model is saved.
2. **Given** the trained model and an attack trace set, **When** the attack ranks key
   guesses, **Then** the correct full key is recovered (rank 0) and a guessing-entropy curve
   vs. number of traces is produced.
3. **Given** a fixed random seed and the saved profiling/attack sets, **When** the training
   and attack are re-run, **Then** the key is recovered again (result is reproducible).

---

### User Story 3 - Defense: masked AES defeats the attack (Priority: P3)

The operator deploys a first-order Boolean-masked AES implementation to the same target and
re-runs both the CPA and CNN attacks, quantifying how much harder key recovery becomes.

**Why this priority**: This is Part 2 of the story and the responsible counterpart to the
attack (Constitution Principle II/VII). It depends on US1 and US2 existing as the baseline
to measure against.

**Independent Test**: With the masked firmware flashed (after approval), capture an
equivalent trace set and re-run the identical CPA and CNN attacks; confirm neither reaches
key rank 0 within 10× the trace budget that broke the unprotected target, and quantify the
before/after difference.

**Acceptance Scenarios**:

1. **Given** the first-order-masked AES firmware flashed to the target (human-approved),
   **When** the operator captures traces and re-runs CPA, **Then** CPA does not recover the
   key even when given 10× the trace count that recovered the unprotected key.
2. **Given** the same masked-target traces, **When** the CNN attack from US2 is re-run
   unchanged, **Then** it does not reach key rank 0 within 10× the unprotected trace budget,
   and the before/after difference is quantified with the same metric (guessing entropy).

---

### User Story 4 - Publish: two-part writeup + reproducible repo (Priority: P4)

The operator produces a clean, accurate two-part public writeup (Post 1: the attack; Post
2: the defense) with figures drawn from real results, plus a README that lets a reader
reproduce the work.

**Why this priority**: The stated deliverable is a flagship public writeup. It depends on
the prior results existing, and every claim in it must trace back to a result in the repo
(Constitution Principles III & VII).

**Independent Test**: A reader following only the README and the saved trace files can
reproduce the CPA key recovery; every figure in the posts maps to a generating
script/notebook in the repo; prior work (ChipWhisperer tutorials, DLSCA literature) is
credited.

**Acceptance Scenarios**:

1. **Given** completed attack and defense results, **When** the writeup is drafted, **Then**
   every public claim and figure is backed by a corresponding artifact (plot, metric, or
   recovered key) in the repo.
2. **Given** the README, **When** a reader follows it on a clean machine using the saved
   traces, **Then** they can reproduce the CPA key recovery without access to the operator's
   hardware.
3. **Given** the writeup, **When** it is reviewed, **Then** it pairs the attack with the
   defense and credits prior work (it is not an attack-only how-to against a deployed
   product).

---

### Edge Cases

- **Host cannot claim the USB device** (another process holds it, or permissions): bring-up
  must surface a clear error and remediation rather than silently failing.
- **Traces are misaligned or low-SNR**: the capture/trigger setup must be verifiable so the
  point-of-interest window is consistent; misalignment is detected before attack, not after.
- **Apparent leak comes from the trigger, not the AES** (false positive): the CPA control
  guards against trusting a CNN that learned the trigger instead of the S-box.
- **CNN appears to succeed by luck** (overfit / favorable seed): results must hold across a
  recorded fixed seed and be reported honestly, including partial/negative outcomes.
- **Masked target still leaks** (imperfect masking, residual first-order leakage): report it
  honestly rather than claiming the defense is perfect.
- **Hardware-damaging action** (wrong flash, glitch/power config): blocked behind explicit
  per-action human approval.

## Requirements *(mandatory)*

### Functional Requirements

**Hardware safety & scope (Constitution I & II)**

- **FR-001**: Every action that flashes/erases firmware, installs or upgrades a
  toolchain/driver/package, claims or resets a USB/debug device, or drives power/clock/
  glitch/GPIO lines MUST be surfaced for explicit, per-action human approval before it runs.
- **FR-002**: The project MUST operate only on hardware the operator owns and controls, and
  MUST use only self-generated test keys, plaintexts, and traces.

**Bring-up (Milestone: macOS bring-up)**

- **FR-003**: The system MUST establish and record a verified baseline on macOS (board
  detected by the host, target builds and flashes, and a power trace is captured and plotted)
  before attack work begins.
- **FR-004**: The exact hardware (capture board + target) and host type (Apple Silicon vs
  Intel) MUST be recorded.

**Trace capture (Milestone: trace capture)**

- **FR-005**: The system MUST capture a trace set with a fixed key + random plaintexts, and a
  separate set with random keys + random plaintexts (profiling vs. attack split).
- **FR-006**: Each captured trace MUST be saved with its metadata (plaintext, key,
  ciphertext, and capture configuration) so analysis can be re-run without re-capturing.
- **FR-007**: The capture trigger (e.g. GPIO on encryption start) MUST be documented so
  traces align reproducibly, and trace alignment/quality MUST be sanity-checked before
  attack.

**Classical baseline, CPA (Milestone: CPA baseline)**

- **FR-008**: The system MUST recover the full 16-byte AES-128 key from the unprotected
  target using Correlation Power Analysis on the S-box output, and MUST record the number of
  traces required.

**Deep-learning attack, CNN (Milestone: CNN attack)**

- **FR-009**: The system MUST train a profiling CNN on the random-key set using the identity
  leakage model: labels are the S-box output value of (plaintext ⊕ key) for the targeted
  byte (256 classes, 0 to 255).
- **FR-010**: The system MUST recover the full 16-byte key from the attack set with the
  trained model (each byte demonstrated to rank 0) and MUST report attack quality as guessing
  entropy / key rank vs. number of traces.
- **FR-011**: All analysis MUST be reproducible: random seeds for splits/training are fixed
  and recorded, and notebooks/scripts run top-to-bottom on the recorded environment.

**Defense (Milestone: defense)**

- **FR-012**: The system MUST deploy a first-order Boolean-masked AES implementation to the
  same target and re-run the identical CPA and CNN attacks against it.
- **FR-013**: The system MUST quantify the before/after difference using the same metric
  (guessing entropy / trace count), MUST treat the defense as passing only if neither attack
  reaches key rank 0 within 10× the unprotected trace budget, and MUST report residual
  leakage honestly.

**Content (Milestone: content)**

- **FR-014**: The system MUST produce a two-part public writeup (attack, then defense) in
  which every public claim and figure is backed by an artifact in the repo, and which
  credits prior work.
- **FR-015**: The repo MUST include a README enabling a reader to reproduce the CPA key
  recovery from the saved traces without access to the operator's hardware.

### Key Entities

- **Power trace**: a single time-series measurement of the target's power consumption during
  one AES encryption.
- **Trace set**: a collection of traces with aligned metadata (plaintext, key, ciphertext,
  capture config); exists in fixed-key (attack) and random-key (profiling) variants.
- **Target firmware**: the AES implementation running on the target, in two variants: unprotected, and a
  first-order Boolean-masked protected variant.
- **Leakage model / labels**: the intermediate value attacked (S-box output of plaintext ⊕
  key for a byte), used by both CPA and the CNN.
- **Attack model (CNN)**: the trained profiling network mapping traces → key-byte hypothesis.
- **Attack result**: key-guess ranking and guessing-entropy curve vs. number of traces; the
  primary success metric, recorded for unprotected and protected targets.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The full 16-byte AES-128 key is recovered from the unprotected target by CPA,
  with the required trace count recorded.
- **SC-002**: The CNN (identity / 256-class model) recovers the full 16-byte key (every byte
  reaches rank 0) on the unprotected target, with a guessing-entropy-vs-traces curve recorded.
- **SC-003**: On the first-order-masked target, neither CPA nor the CNN reaches key rank 0
  even when given 10× the trace count that recovered the unprotected key; the before/after
  difference (trace count / guessing entropy) is quantified.
- **SC-004**: Every figure and claim in the public writeup maps to a generating
  script/notebook and a saved result in the repo (100% traceable).
- **SC-005**: A second person, using only the README and saved trace files on a clean
  machine, reproduces the CPA key recovery without the operator's hardware.
- **SC-006**: The verified bring-up baseline and the exact toolchain/library versions and
  host type are recorded in `notes/`.
- **SC-007**: No hardware-affecting action (flash/install/USB/power) occurs without a
  recorded, explicit human approval.

## Assumptions

- **Hardware**: a ChipWhisperer capture board (e.g. CW-Lite / CW-Nano / CW-Husky) with a
  target running AES (CW308 UFO + STM32/XMEGA, or a single-part CW-Lite target). Exact model
  is recorded during bring-up (BACKLOG 0.1) and does not change the spec's intent.
- **Host**: a MacBook (Apple Silicon or Intel) used for both capture orchestration and CNN
  training; training runs on the laptop without a dedicated GPU cluster.
- **AES variant**: software AES-128 with a known S-box; the standard `simpleserial-aes`
  unprotected firmware is the attack baseline (BACKLOG Phase 1).
- **Defense**: the countermeasure is a first-order Boolean-masked AES (shuffling is out of
  scope; see Out of Scope). The defense goal is the measurable 10× bar in SC-003, not a
  formal security proof.
- **Leakage model**: the CNN uses the identity model (256-class S-box output); the CPA
  control uses the Hamming-weight model. (The two attacks use different, standard models:
  CPA needs HW; the CNN headline uses the stronger identity model.)
- **Trace volumes**: starting points of ~5,000 traces for fixed-key capture and a separate
  random-key profiling set (BACKLOG Phase 2); actual counts are determined empirically and
  recorded. The "10× budget" in SC-003 is relative to whatever trace count recovered the
  unprotected key.
- **Targeted byte**: the attack is demonstrated on a single key byte first, then extended to
  the full 16-byte key (full recovery is required for "done", per SC-002).
- **Audience**: the public writeup targets a technical-but-general LinkedIn audience and is
  framed as education + defense, not as a weaponized how-to.

## Dependencies

- The ChipWhisperer hardware kit and its bundled SCA101/SCA201 tutorials.
- A macOS host with permission to install the required toolchain/SW (each install is
  human-approved per FR-001).
- The project's spec-kit + multi-agent workflow and the milestone breakdown in `BACKLOG.md`.
- Governed by `.specify/memory/constitution.md` (hardware safety, authorized scope,
  reproducibility, measure-don't-claim, real-target verification, honest communication).

## Out of Scope

- Attacking any hardware not owned by the operator, or any production/deployed key.
- Glitching/fault-injection attacks (this project is power-analysis only).
- Operation shuffling and higher-order masking countermeasures (first-order masking only;
  shuffling is a possible future stretch, not part of this feature).
- Recovering keys from anything other than the operator's AES target.
- A formally proven masking scheme; the defense goal is a measurable, quantified increase in
  attack difficulty, not a security proof.
