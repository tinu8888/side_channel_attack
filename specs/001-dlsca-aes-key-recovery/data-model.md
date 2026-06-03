# Phase 1 Data Model: DLSCA AES-128 Key Recovery + Masking Defense

Derived from the spec's Key Entities + Functional Requirements. These are research-data
structures (on-disk artifacts + in-memory objects), not a relational schema.

---

## Entity: TraceSet

A captured campaign of power traces with aligned labels. Persisted as one `.npz` +
`.manifest.json` (see `contracts/trace-dataset.md`).

| Field | Type | Notes |
|-------|------|-------|
| `traces` | float32 [N × S] | N traces, S samples each (power measurements) |
| `plaintexts` | uint8 [N × 16] | per-trace AES-128 plaintext |
| `keys` | uint8 [N × 16] | per-trace key (constant rows for fixed-key set) |
| `ciphertexts` | uint8 [N × 16] | per-trace ciphertext (verifies correct encryption) |
| `manifest` | JSON (sidecar) | capture config + provenance (see below) |

**Variants** (FR-005): `fixed-key` (attack set: one key, random plaintexts) and
`random-key` (profiling set: random keys + plaintexts). Same schema; distinguished by
`manifest.role`.

**Validation**: all arrays share N; key rows constant ⇔ `role == "fixed-key"`;
AES-128(plaintext, key) == ciphertext for every row (sanity, FR-005); S ≥ POI window.

**State / lifecycle**: `captured` → `validated` (alignment + ciphertext check, FR-007) →
`analyzed`. Only `validated` sets feed CPA/CNN.

## Entity: CaptureManifest (provenance)

Sidecar JSON making a TraceSet reproducible and auditable (Constitution III/IV).

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | campaign id |
| `role` | enum | `fixed-key` \| `random-key` |
| `firmware` | enum | `aes-unprotected` \| `aes-masked` |
| `firmware_hash` | string | hash of the flashed binary |
| `board`, `target`, `host_arch` | string | hardware + host (BACKLOG 0.1 to 0.2) |
| `n_traces`, `n_samples` | int | dimensions |
| `scope` | object | sample rate, samples, gain, ADC clock, trigger source |
| `trigger` | string | GPIO trigger description (FR-007) |
| `seed` | int | capture-time RNG seed (FR-011) |
| `cw_version`, `date` | string | software version, capture date |
| `approval_ref` | string | pointer to the approval log entry (Constitution I) |

## Entity: TargetFirmware

The AES implementation running on the target.

| Field | Type | Notes |
|-------|------|-------|
| `variant` | enum | `aes-unprotected` (simpleserial-aes) \| `aes-masked` (first-order Boolean) |
| `binary_hash` | string | recorded in the manifest on flash |
| `trigger_gpio` | string | line raised at encryption start (alignment) |
| `protocol` | ref | simpleserial (see `contracts/simpleserial-protocol.md`) |

**Relationship**: a flashed TargetFirmware → produces → TraceSet(s).

## Entity: LeakageModel / Labels

The attacked intermediate and its label encoding (FR-008/009, research D4).

| Field | Type | Notes |
|-------|------|-------|
| `intermediate` | fixed | first-round `Sbox(plaintext[b] ⊕ key[b])` for byte b |
| `cpa_model` | fixed | Hamming weight (0 to 8) of the intermediate, CPA only |
| `cnn_label` | fixed | identity value (0 to 255) of the intermediate, CNN only |
| `target_byte` | int 0 to 15 | which key byte is being attacked |

## Entity: AttackModel (CNN)

Trained profiling network mapping a (windowed) trace → distribution over the 256 S-box
output values. Persisted as `.pt` + model card (`contracts/model-card.md`).

| Field | Type | Notes |
|-------|------|-------|
| `weights` | torch state_dict | the trained CNN |
| `poi_window` | [int, int] | sample range used as input (preprocess) |
| `normalization` | object | mean/std used to standardize input |
| `label_model` | fixed | `identity-256` |
| `seed`, `train_set`, `epochs`, `val_acc` | mixed | reproducibility + training summary |

**Relationship**: trained on a `random-key` TraceSet → applied to a `fixed-key` TraceSet.

## Entity: AttackResult

The success metric for one attack run, against one target variant (FR-010, SC-001/002/003).

| Field | Type | Notes |
|-------|------|-------|
| `method` | enum | `cpa` \| `cnn` |
| `firmware` | enum | `aes-unprotected` \| `aes-masked` |
| `recovered_key` | uint8 [16] | best-guess key |
| `correct` | bool [16] | per-byte rank-0 reached? |
| `traces_to_rank0` | int \| null | #traces for full recovery (null if not reached) |
| `ge_curve` | float [T] | guessing entropy vs #traces (averaged over orderings) |
| `n_orderings` | int | averaging count |
| Schema | ref | `contracts/attack-result.md` |

**Derived comparisons**:
- SC-001: CPA `traces_to_rank0` on `aes-unprotected`.
- SC-002: CNN `correct == all True` on `aes-unprotected` + `ge_curve`.
- SC-003 (defense pass): on `aes-masked`, both methods have `traces_to_rank0 == null`
  within 10× the unprotected `traces_to_rank0` budget.

## Entity: WriteupArtifact

A figure/metric backing a public claim (FR-014, SC-004, Constitution VII).

| Field | Type | Notes |
|-------|------|-------|
| `artifact` | file | figure in `results/` or metric value |
| `source` | ref | generating notebook/script + cell |
| `claim` | string | the public statement it supports |

**Validation**: every WriteupArtifact in `content/` resolves to a `source` in the repo
(SC-004 = 100% traceable).

---

## Entity relationships (summary)

```text
TargetFirmware --flash--> (produces) TraceSet[fixed-key | random-key] + CaptureManifest
LeakageModel ----labels--> TraceSet
TraceSet[random-key] --train--> AttackModel(CNN)
AttackModel + TraceSet[fixed-key] --attack--> AttackResult(cnn)
TraceSet[fixed-key] --CPA--> AttackResult(cpa)
AttackResult[unprotected] vs AttackResult[masked] --> Defense verdict (10× bar)
AttackResult + figures --> WriteupArtifact --> content/ (LinkedIn Part 1 & 2)
```
