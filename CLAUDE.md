# Spec-driven development with an agent team

This project pairs **spec-kit** (the `/speckit-*` skills) with a reusable **Claude agent team**.
Agent teams are experimental: enable once via `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
in `~/.claude/settings.json` (env). Requires Claude Code v2.1.32+.

**Reusable teammate roles (`.claude/agents/`):**
- `spec-orchestrator`: lead; routes each spec-kit phase to a specialist, coordinates work.
- `spec-writer`: `/speckit-specify`, `/speckit-clarify` (the what/why).
- `planner`: `/speckit-plan`, `/speckit-tasks` (tech + task breakdown).
- `implementer`: `/speckit-implement` (writes the code; spawn several for parallel modules).
- `reviewer`: `/speckit-analyze` + the quality gate between phases.
- `tester`: writes/runs tests, verifies against acceptance criteria.
- `docs-writer`: keeps README/docs current; drafts public writeups.

**How to use:** your main session is the team **lead**. Run the sequential spec-kit steps
(constitution, specify, clarify, plan, tasks) solo. They don't parallelize, and a single
session is cheaper. At `/speckit-implement`, ask the lead to spawn teammates by agent name, e.g.
*"spawn two implementer teammates and a tester to work the tasks in parallel; require my approval
before any install/migration/deploy."* Give each implementer a distinct set of files to avoid conflicts.

**Always:** enforce the constitution (`.specify/memory/constitution.md`), keep `specs/` in sync,
and surface risky/irreversible steps (installs, migrations, deploys) for human approval.

# Profile: Embedded / Firmware

Extra teammate roles available (in `.claude/agents/`): `hardware-bringup`,
`firmware-engineer`, `rtos-engineer`, `hil-tester`.

**Routing additions for firmware work:**
- `/speckit-plan` → planner consults **hardware-bringup** (toolchain/probe feasibility) and **rtos-engineer** (timing/footprint constraints).
- `/speckit-implement` → **hardware-bringup** owns bring-up tasks, **firmware-engineer** writes drivers/app, **rtos-engineer** owns scheduling/ISRs, **hil-tester** verifies on target. Parallelize on distinct files only.

**Hard rule:** any step that flashes firmware, installs a toolchain/driver, claims a USB/debug
device, or drives power/GPIO is surfaced for human approval, never unattended.

<!-- SPECKIT START -->
Active feature: **001-dlsca-aes-key-recovery** (AES-128 DLSCA key recovery + first-order
masking defense). For technologies, project structure, data contracts, and reproduction
steps, read the current plan and its design artifacts:
- Plan: `specs/001-dlsca-aes-key-recovery/plan.md`
- Research (tech decisions): `specs/001-dlsca-aes-key-recovery/research.md`
- Data model & contracts: `specs/001-dlsca-aes-key-recovery/data-model.md`, `specs/001-dlsca-aes-key-recovery/contracts/`
- Quickstart (reproduce): `specs/001-dlsca-aes-key-recovery/quickstart.md`

Stack: Python 3.11 (chipwhisperer, numpy/scipy, PyTorch on MPS/CPU, JupyterLab, pytest) +
C firmware (arm-none-eabi-gcc). CPA = Hamming-weight model; CNN = identity/256-class.
Every flash/install/USB/power action is per-action human-approved (Constitution I).
<!-- SPECKIT END -->
