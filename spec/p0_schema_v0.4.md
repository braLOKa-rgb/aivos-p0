# P0 — Minimal Deterministic Core — Normative Schema v0.4 (VERIFIED)

## Status
- Version: v0.4
- Verification: 2/2 reviews complete
  - Grok: PASS
  - Claude: FULL PASS
- Scope: P0 only (CONFORMANT input sequences only)

## Claim
For any CONFORMANT input sequence, two honest implementations MUST converge to identical final State and identical Root.

## Conformance Caps
- MAX_KEY_BYTES = 1024
- MAX_VALUE_BYTES = 1048576 (1 MiB)

---

## P0 Normative Schema v0.4

### 0. Constants (P0 Conformance Caps)
- MAX_KEY_BYTES = 1024
- MAX_VALUE_BYTES = 1048576

### 1. Types
- Byte: Octet; an unsigned integer in [0,255]
- Key: Sequence of Byte, 1 ≤ len ≤ MAX_KEY_BYTES
- Value: Sequence of Byte, 1 ≤ len ≤ MAX_VALUE_BYTES
- State: Finite map Key → Value with UNIQUE keys (no duplicates)
- Input: Put(k: Key, v: Value) | Delete(k: Key)
- Output: OK

Definitions:
- len(x) is the number of bytes in x (non-negative integer)

### 2. Genesis
- S0 = {} (empty map, zero entries)

### 3. Transition Function δ
δ : State × Input → State × Output

- δ(S, Put(k, v)) = (S[k ↦ v], OK)
- δ(S, Delete(k)) = (S \ {k}, OK)

Semantics:
- S[k ↦ v]: insert or overwrite key k with value v (unique key)
- S \ {k}: remove k if present; no-op if k ∉ S
- δ is total over all VALID inputs (see §4)
- DENY never occurs in P0

### 4. Input Validity and Conformance
#### 4.1 Valid Input
An input is valid iff:
- Put(k, v): 1 ≤ len(k) ≤ MAX_KEY_BYTES AND 1 ≤ len(v) ≤ MAX_VALUE_BYTES
- Delete(k): 1 ≤ len(k) ≤ MAX_KEY_BYTES

#### 4.2 Conformant Input Sequences
- The replay claim applies ONLY to sequences where every element is valid.
- Sequences containing any invalid input are NON-CONFORMANT for P0.
- Behavior for invalid inputs is undefined and out of scope.
- Conformant implementations MUST be able to process inputs up to the caps defined in §0.

### 5. Canonical Serialization
#### 5.1 Key Ordering (Total Order)
Keys are ordered lexicographically on raw bytes interpreted as unsigned integers in [0,255].

Compare(k1, k2):
- n = min(len(k1), len(k2))
- For i in 0..(n-1):
  - if k1[i] < k2[i]: LT
  - if k1[i] > k2[i]: GT
- If all first n bytes are equal:
  - if len(k1) < len(k2): LT
  - if len(k1) > len(k2): GT
  - else: EQ

Implication:
- If one key is a strict prefix of the other, the shorter key sorts first.

#### 5.2 Entry Encoding
- u16_be(x): 2-byte big-endian encoding (MSB first), 0 ≤ x ≤ 65535
  - byte0 = (x >> 8) & 0xFF
  - byte1 = x & 0xFF
- u32_be(x): 4-byte big-endian encoding (MSB first), 0 ≤ x ≤ 2^32-1
  - byte0 = (x >> 24) & 0xFF
  - byte1 = (x >> 
