# OAP Core v0.5 JSON Schemas & Conformance Vectors

**Canonical Domain:** `openarchiveprotocol.org` (`/schemas/v0.5/`)  
**Applies To:** `oap.core@0.5` (`spec/core.md`)

## Schema Files (`/schemas/v0.5/`)

- `keyset.schema.json` — Publisher Keyset Descriptor (`sequence == 0` genesis and key rotations, `policy`, `next_recovery_commitments`).
- `tree.schema.json` — Detached File Tree object (`oap-treeobj:blake3:<hex>`).
- `manifest.schema.json` — Immutable Content Manifest (`oap:blob` / `oap:tree`, `slices`, `previews`, extensible `relations` and `metadata.extensions`).
- `event.schema.json` — Publication Lifecycle Event (`publish`, `update`, `new_version`, `supersede`, `revoke`, `tombstone`, `rotate_keys`).
- `location.schema.json` — Ephemeral/Replaceable Location Announcement (`endpoints`, `available_slices`, `expires_at`).
- `checkpoint.schema.json` — Dual-root (`blake3` + `sha3-256`) Incremental and Full Catalog Checkpoint header + CBOR CDDL mapping.

## Conformance Test Vectors (`/vectors/v0.5/`)

1. `01-jcs-cbor-roundtrip/` — Positive and negative integer-only RFC 8785 JCS and Deterministic CBOR vectors (float rejection, duplicate JSON key rejection).
2. `02-filetree-packing-v1.1/` — 477-byte Canonical Packing Standard v1.1 parity fixture (`btih: 74315edc...`, `btmh: d0ec013e...`), component-wise raw UTF-8 ordering (`a/b` before `a.txt`), and `.gitattributes` retention.
3. `03-crypto-keysets/` — `ed25519` + `ml-dsa-65` hybrid keysets, Strict No-Downgrade rejection, `secp256k1-schnorr` (`kind:2003` bridge) `classical_witness`, and `slh-dsa-sha2-128s` cold recovery rotation.
4. `04-batch-witness-aggregation/` — Multi-manifest batch signed once with `ed25519` + `ml-dsa-65` and standalone Merkle inclusion branch proofs.
5. `05-bitcoin-opreturn-baton/` — 56–80 byte `"OAP\x05"` `OP_RETURN` wire vectors (`Seq #0` Genesis Baton, `Seq #1` verified `vin[0] -> vout[1]` spend, third-party spoof rejection, and `Flags Bit 3` Baton Reset).
