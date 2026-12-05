# Voltis ledger

Public record of every Voltis call. Written by the Voltis worker; never edited by hand, never force-pushed.

Each hour the agent seals its calls into a Merkle tree and posts the root in an SPL Memo on Solana. This repo holds what the root commits to, so anyone can check that no call was edited, added or removed after the fact.

## Layout

- `rounds/NNNNNN.json`: one sealed round: leaves (canonical JSON), Merkle root, proofs, the Memo signature.
- `obs/<round>.jsonl`: quote-vault reads (balance, slot) used for grading.
- `labels/<round>.jsonl`: outcomes, decided at T_c+6h10m. Misses stay in.
- `ondemand/YYYY-MM-DD.jsonl`: on-demand checks.

## Verify

1. Hash each leaf: `leaf = sha256(0x00 ‖ canonical_json)`; nodes: `sha256(0x01 ‖ L ‖ R)`.
2. Rebuild the root and compare it to the Memo in the round's transaction.
3. Re-grade from `obs/`: COLLAPSE iff the quote vault is below 0.3 × Q0 at both T_c+6h and T_c+6h10m.
