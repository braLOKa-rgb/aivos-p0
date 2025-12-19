# P0 Test Vectors v0.4

These test vectors validate canonical serialization, ordering, and replay
determinism for the P0 minimal deterministic core.

---

## TV1 — Genesis (empty)
- Input sequence: []
- Final state: {}
- Serialization (hex): <empty>
- Root:
  af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262

---

## TV2 — Single Put (01 → 02)
- Input: Put(k=0x01, v=0x02)
- Final state: { 01 → 02 }
- Serialization:
  0001010000000102
- Root:
  6867a3fedc60dbb7711044270dce24b9fd4acf74982f3a74403c3c0c90928cc0

---

## TV3 — Overwrite
- Input: Put(01→02), Put(01→03)
- Final state: { 01 → 03 }
- Serialization:
  0001010000000103
- Root:
  f9e7bfd45ff39de1cc0f753e13400f7da6c33d69b70ae54fa90fac7166abed41

---

## TV4 — Prefix Ordering
- Input: Put(61→62), Put(6162→63)
- Final state: { 61→62, 6162→63 }
- Serialization:
  0001610000000162000261620000000163
- Root:
  a681b1cef17f2f442c719877b5095bd7bc26e109af17d0cb9a0f5f87f4f0d722

---

## TV5 — High-bit Ordering (01 < 80)
- Input: Put(80→01), Put(01→02)
- Final state: { 01→02, 80→01 }
- Serialization:
  00010100000001020001800000000101
- Root:
  15257098fe13a43a83e8db0d156849e1662d6afeb1f94957a5f3b20cdba19507

---

## TV6 — High-bit Ordering (7F < 80)
- Input: Put(80→01), Put(7F→02)
- Final state: { 7F→02, 80→01 }
- Serialization:
  00017f00000001020001800000000101
- Root:
  50743379fc30e86cd76dc4079402d49f0841b8541e13a3f101e682810b649083