<!--
SYNC IMPACT REPORT
==================
Version change: (unversioned starter) → 1.0.0  [initial ratification]
Bump rationale: First formal ratification of the project constitution. The seeded
  6-principle embedded starter had no version/governance metadata; this establishes
  the baseline at MAJOR 1.0.0.

Modified principles (starter → ratified):
  - "Hardware safety first" → "I. Hardware Safety & Explicit Human Approval" (expanded:
    enumerated approval-gated actions; approval is per-action, not blanket).
  - (new)                   → "II. Authorized & Ethical Scope" (own hardware only;
    educational/defensive intent; no third-party or production targets).
  - "Reproducible toolchain" → "III. Reproducibility End-to-End" (broadened from
    toolchain pinning to data, seeds, and runnable notebooks).
  - "Bring-up before features" → "IV. Verified Baseline Before Building" (kept, folds in
    debuggable-behavior guidance).
  - (new)                   → "V. Measure, Don't Claim" (CPA control before ML; report
    guessing entropy / #traces; no cherry-picked results).
  - "Test on target, not just host" → "VI. Verify on the Real Target" (kept; HIL).
  - (new)                   → "VII. Clear, Honest Public Communication" (LinkedIn writeups
    are accurate, reproducible, and credit prior work).

Folded / removed as standalone principles:
  - "Resource-aware design" → folded into IV (applies to target/masked-AES firmware).
  - "Deterministic, debuggable behavior" → folded into IV and VI.

Added sections: Constraints & Workflow Expectations; Governance (amendment procedure,
  versioning policy, compliance review).

Templates requiring updates:
  - .specify/templates/plan-template.md ............. ✅ compatible (generic
    "Constitution Check" gate auto-derives from this file; no edit needed)
  - .specify/templates/spec-template.md ............. ✅ compatible (no edit needed)
  - .specify/templates/tasks-template.md ............ ✅ compatible (no edit needed)
  - .specify/templates/checklist-template.md ........ ✅ compatible (no edit needed)

Follow-up TODOs: none. RATIFICATION_DATE set to today (initial adoption).
-->

# ChipWhisperer DLSCA Project Constitution

A deep-learning side-channel analysis (DLSCA) project: recover an AES key from a target
microcontroller's power traces with a neural network, then defeat the attack with masking
countermeasures, and write it up clearly for a public audience. These principles are
non-negotiable for every `/speckit-*` phase (specify → plan → tasks → implement) and bind
both the human and every agent teammate.

## Core Principles

### I. Hardware Safety & Explicit Human Approval

Any action that touches physical hardware or the host's device/toolchain state MUST be
surfaced to the human and explicitly approved **before** it runs, never unattended and
never batched behind an "approve all". Approval is **per-action**: consent to flash once
is not consent to flash again with different firmware.

Approval-gated actions include, at minimum:

- Flashing or erasing firmware on the target.
- Installing or upgrading toolchains, drivers, SDKs, or system packages (`brew`, `pip`
  into a shared env, casks, kernel/USB extensions).
- Claiming or resetting a USB / debug device, or changing its permissions.
- Driving power, clock, glitch, or GPIO lines (including voltage/clock glitching).

**Rationale**: A wrong flash, glitch voltage, or power config can damage hardware or the
host. When uncertain, default to the safe option and ask. Agents MUST stop and request
approval rather than proceed on assumption.

### II. Authorized & Ethical Scope

This project attacks **only hardware the operator owns and controls**, for **educational
and defensive** purposes (understanding leakage, then mitigating it). The project MUST NOT
target third-party devices, production systems, deployed keys, or any hardware without
documented authorization.

- Keys, plaintexts, and traces used are self-generated test material, not real secrets.
- Public writeups describe technique and defense, not a how-to against a specific
  deployed product.

**Rationale**: Side-channel analysis is dual-use. The line between security research and
abuse is consent and scope; this constitution keeps the project unambiguously on the
research/defense side.

### III. Reproducibility End-to-End

A clean machine MUST be able to reproduce the result from the repository. This covers the
full chain (toolchain, capture, and analysis), not just the build.

- **Toolchain & environment**: exact versions of the ARM toolchain, ChipWhisperer SW,
  Python, and key libraries are pinned and documented; host OS/arch (Apple Silicon vs
  Intel) is recorded.
- **Data**: captured traces are saved with their metadata (plaintext, key, ciphertext,
  capture config) so any analysis can be re-run without re-capturing.
- **Determinism**: random seeds for splits, training, and augmentation are fixed and
  recorded; results report the seed used.
- **Notebooks/scripts run top-to-bottom** on the recorded environment without manual
  fix-ups, or the gap is documented.

**Rationale**: A side-channel result that can't be reproduced is an anecdote. Pinning the
chain is also what makes the LinkedIn writeup credible (Principle VII).

### IV. Verified Baseline Before Building

Establish and record a working baseline before building features on top of it, and keep
behavior debuggable.

- Bring-up baseline: build → flash → first-boot/blink → capture aligns → debug probe
  attaches, recorded in `notes/` before feature work begins.
- Target firmware respects flash/RAM/timing budgets; the capture trigger (GPIO on
  encryption start) is documented so traces align reproducibly.
- Failures are observable (LED codes, UART/RTT logs, clear errors) rather than silent.

**Rationale**: Most "the attack doesn't work" bugs are actually capture/alignment/baseline
problems. A recorded baseline makes regressions obvious and saves hardware sessions.

### V. Measure, Don't Claim

Claims about leakage and attack success MUST be backed by measurements, not narrative.

- The classical control (CPA on Hamming-weight of the S-box output) runs and recovers key
  bytes **before** the neural network is trusted; it proves the leak exists.
- Attack quality is reported with honest metrics: **guessing entropy / key rank vs number
  of traces**, and the trace count needed for full-key recovery.
- The masking defense is evaluated with the **same** attacks and metrics; the before/after
  difference is quantified, not asserted.
- Negative and partial results are reported, not hidden; no cherry-picked best run.

**Rationale**: DLSCA is easy to fool yourself with (leakage from the trigger, overfitting,
lucky seeds). A measured control and standard metrics keep conclusions honest.

### VI. Verify on the Real Target

Logic may be unit-tested on the host (CPA math, preprocessing, model code), but a feature
is **not verified until it runs against real traces from the actual hardware**. Anything
timing-, capture-, or peripheral-dependent is checked hardware-in-the-loop.

**Rationale**: The host can validate math; only the target validates the physics. Power
leakage, alignment, and noise are properties of the real setup.

### VII. Clear, Honest Public Communication

Public writeups (LinkedIn posts, README, repo) MUST be accurate, reproducible, and fair.

- Every claim shown publicly is backed by a result in the repo (a plot, a metric, a
  recovered key), per Principles III and V.
- The writeup explains the *why* (what leaks, why the defense helps), not just screenshots.
- Prior work and tutorials (e.g. ChipWhisperer SCA101/SCA201, DLSCA literature) are
  credited.
- The attack story is paired with the defense story; the post does not read as an
  attack-only how-to (Principle II).

**Rationale**: The deliverable is a flagship public writeup. Its value and integrity
depend on being something a reader could verify and reproduce, presented responsibly.

## Constraints & Workflow Expectations

- The project runs through spec-kit phases with a multi-agent team (see `CLAUDE.md` and
  `BACKLOG.md`). The lead routes phases; embedded agents own hardware tasks.
- Hardware sessions are deliberate: capture configs, versions, and outcomes are written to
  `notes/` (e.g. `notes/hardware.md`, `notes/setup-verified.md`) as they happen.
- Work proceeds one hardware step at a time (per `BACKLOG.md`); parallel agent work is
  limited to distinct files / non-hardware tasks.
- Secrets-by-construction: only self-generated test keys/data live in the repo.

## Governance

This constitution supersedes ad-hoc practice for the project. All `/speckit-*` artifacts
(spec, plan, tasks, implementation) MUST comply; the `reviewer` agent and the human gate
between phases check compliance, and the plan's "Constitution Check" gate derives from the
principles above.

- **Amendment procedure**: Propose the change in a PR/commit that edits this file, states
  the rationale, and updates the Sync Impact Report. The human operator approves
  amendments. Dependent templates (`plan`, `spec`, `tasks`, `checklist`) are re-checked for
  alignment on every amendment.
- **Versioning policy** (semantic):
  - **MAJOR**: backward-incompatible governance change, meaning a principle removed or redefined.
  - **MINOR**: a new principle/section added, or material expansion of guidance.
  - **PATCH**: clarifications, wording, typo fixes; no change in obligations.
- **Compliance review**: Hardware-safety (I) and authorized-scope (II) are non-negotiable
  and have **no** silent override: any deviation requires an explicit, documented human
  decision recorded in `notes/`. Other principles may be deviated from only with a
  justification captured in the plan's Complexity Tracking table.

**Version**: 1.0.0 | **Ratified**: 2026-05-31 | **Last Amended**: 2026-05-31
