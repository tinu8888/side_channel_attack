# Contributing

Thank you for your interest in contributing to `side_channel_attack`. Every hardware-free test and analysis check runs locally on macOS or Linux without a ChipWhisperer-Nano.

## Local setup

You need Python 3.9 to 3.11 (per `pyproject.toml`) and a C compiler (`cc`, `clang`, or `gcc`):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e . --no-deps
```

## Running tests

**Host-side Python test suite (no hardware or `.npz` traces needed):**

```bash
pytest -q
```

Tests cover leakage modeling, CPA, preprocessing, dataset handling, the CNN model (when `torch` is installed), and masked-AES correctness (compiling `firmware/aes-masked/src/dlsca_masked_aes.c` on the host). Tests that require large captured `.npz` trace files skip themselves automatically when those files are absent.

**Standalone C masked-AES host test (100,000 random mask seeds + FIPS-197 vectors):**

```bash
cc -O2 -Wall -Wextra -std=c11 \
  firmware/aes-masked/src/dlsca_masked_aes.c \
  firmware/aes-masked/test/test_masked_host.c \
  -o /tmp/test_masked_host && /tmp/test_masked_host
```

**Python syntax check:**

```bash
find src scripts tests -name '*.py' -print0 | xargs -0 python -m py_compile
```

## Hardware policy

Do not commit captured `.npz` trace archives or trained `.pt` weights (both are gitignored). Any change that flashes firmware, claims a USB device, or captures traces on a physical board should keep hardware interaction explicit and separate from host-side tests.

## Areas where contributions are welcome

- **TVLA leakage evaluation:** adding non-specific fixed-vs-random t-test scripts and host tests for synthetic and captured traces.
- **Additional Cortex-M targets:** build notes or compatibility checks for STM32F3/F4 or other ChipWhisperer targets alongside the existing Cortex-M0 (`CWNANO`) port.
- **Trace analysis & metrics:** improved alignment/preprocessing utilities, second-order attack baselines, or visualization refinements.
- **Documentation & reproducibility:** clarifications in `docs/`, `scripts/README.md`, or `firmware/aes-masked/BUILD.md`.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make focused changes with tests for new behavior.
3. Run `pytest -q` and the C host test above before opening a pull request.
