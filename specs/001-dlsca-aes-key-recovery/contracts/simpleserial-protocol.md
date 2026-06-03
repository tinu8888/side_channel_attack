# Contract: Host ↔ Target Capture Protocol (simpleserial)

The only hardware-touching contract. Exercised exclusively through human-approved capture/
flash tasks (Constitution I). Implemented by `src/dlsca/capture.py` over the ChipWhisperer
`simpleserial` target API. Both firmware variants (`aes-unprotected`, `aes-masked`) expose
the same protocol so attacks re-run unchanged across them (FR-012).

## Target firmware obligations

- Accept a 16-byte key set command and a 16-byte plaintext command (simpleserial `'k'`/`'p'`).
- On plaintext: raise the **trigger GPIO** at the start of the AES round to be captured,
  perform AES-128 encryption, lower the trigger, and return the 16-byte ciphertext.
- `aes-masked` performs first-order Boolean-masked AES but presents the identical command/
  response and trigger semantics (only the internal leakage differs).

## Host obligations (`capture.py`)

- `connect() -> (scope, target)`: `cw.scope()` + `cw.target()`; configure scope from the
  campaign's intended manifest `scope` block; **gated: requires approval** (claims USB).
- `program(variant)`: `cw.program_target(...)` with the built binary; records
  `firmware_hash`; **gated: flashes firmware**.
- `capture_trace(key, plaintext) -> (wave, ciphertext)`: one armed capture via
  `cw.capture_trace`; verifies ciphertext == AES128(plaintext, key).
- `campaign(role, n, key_mode) -> TraceSet`: loops capture, assembles arrays + manifest
  (incl. `approval_ref`, `seed`), returns a TraceSet ready for `dataset.save`.

## Safety / gating (Constitution I)

`connect`, `program`, and any `campaign`/`capture_trace` that drives the target are
**per-action human-approved** and logged in `notes/approvals.md`. Functions operating only on
already-saved `.npz` (everything in `cpa.py`/`model.py`/`attack.py`) are **not** gated.

## Verification (HIL, Constitution VI)

- After flashing `aes-unprotected`: send a known (key, plaintext); assert the returned
  ciphertext equals the AES-128 test vector (BACKLOG 1.2).
- Confirm trace alignment around the trigger before bulk capture (FR-007, BACKLOG 2.4).
