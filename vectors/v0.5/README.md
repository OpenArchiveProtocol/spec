# OAP v0.5 Conformance Test Vectors

Language-neutral JSON, hex, and binary fixtures verifying byte-identical compliance across Go (`oap-go`), TypeScript (`opreturn.xyz`), Rust, and Python implementations:

- `01-jcs-cbor/` — Strict integer-only RFC 8785 JCS sorting (UTF-16 code unit key order), float/duplicate-key rejection, and Deterministic CBOR round-trip fixtures.
- `02-packing-v1.1/` — 477-byte Canonical Packing Standard v1.1 multi-file directory fixture (`btih: 74315edc...`, `btmh: d0ec013e...`), `.gitattributes` preservation, and `a/b` before `a.txt` component-wise raw UTF-8 ordering.
- `03-crypto-keysets/` — Genesis `oap-pub:blake3:...` derivation, `ed25519` + `ml-dsa-65` hybrid verification, BIP-340 `secp256k1-schnorr` (`kind:2003` bridge), Strict No-Downgrade rejection, and `slh-dsa-sha2-128s` cold recovery rotation.
- `04-bitcoin-opreturn-baton/` — 56–80 byte `"OAP\x05"` `OP_RETURN` wire vectors (`genesis_baton`, `baton_verified`, `unverified_spoof`, and `baton_reset_claim`) + recursive `Commitment Digest` $D_N$.
