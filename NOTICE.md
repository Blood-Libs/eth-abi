# NOTICE

`eth_abi` (`Blood-Libs/eth-abi`) is an independent, clean-room pure Blood
implementation of the Ethereum Contract ABI binary encoder/decoder, legacy
Keccak-256 function/event signature hashing, human-readable Solidity ABI type
and signature parsing, Solidity non-standard tight packing (`abi.encodePacked`),
and zero-allocation wire cursor/writer codecs.

## Upstream Reference & Specification Studied

- **Project:** `rust-ethereum/ethabi` (crate `ethabi` `18.0.0`)
  - **Repository:** <https://github.com/rust-ethereum/ethabi>
  - **Crates.io `ethabi 18.0.0` VCS SHA (`.cargo_vcs_info.json`):** `beb208bf24df9c3d7639fa661e6a1ac87dee7886` (`path_in_vcs: "ethabi"`)
  - **Original Authors / Copyright:** Parity Technologies (`<admin@parity.io>`, Copyright 2015-2020 Parity Technologies), Artem Vorotnikov (`<artem@vorotnikov.me>`), Nicholas Rodrigues Lordello (`<nlordell@gmail.com>`), and `ethabi` contributors
  - **Original License:** Apache License, Version 2.0 (`Apache-2.0` in `Cargo.toml`; source headers dual-licensed under Apache-2.0 OR MIT)
- **Specification:** Ethereum Contract ABI Specification (Solidity)
  - <https://docs.soliditylang.org/en/latest/abi-spec.html>

## Semantics Implemented

- **Core types & exact 256-bit integers (`types.blood`):** 32-byte `Word`, 20-byte
  `Address`, 4-byte `Selector`, big-endian 4-limb `U256`, two's-complement signed
  `I256` (`std.Ord`, `sign_extend`, `fits_bits`, `neg_wrapping`, `abs_u256`),
  zero-allocation `@derive(Copy, Eq, Hash, Show)` `AbiError`, `ParamType`, `Token`
  (including `is_dynamic`, `head_size`, `type_check`, `types_check`, `format_display`,
  and hex codecs). Note: `Token.type_check` checks tuple arity before indexing
  fields, avoiding an index-out-of-bounds panic present in `ethabi 18.0.0` on
  oversized tuples.
- **Zero-allocation Keccak-256 & streaming signatures (`keccak.blood`):** legacy
  Ethereum Keccak-256 (`0x01` padding, NOT NIST SHA3-256 `0x06`) via `std.crypto`,
  `keccak256` / `keccak256_into`, `short_signature` / `long_signature` streaming
  canonical parameter types directly into `Keccak256` with zero heap allocations,
  and `selector_from_calldata`.
- **Type & signature parser (`signature.blood`):** `parse_param_type`,
  `parse_param_type_bytes`, `parse_function_signature`, `FunctionSignature`, and
  `format_canonical_signature`, supporting nested tuples, mixed fixed/dynamic
  arrays, optional `function`/`event` prefixes, storage modifiers, and parameter
  names with strict width and depth bounds.
- **Dynamic ABI codec & tight packing (`codec.blood`):** single-pass pre-sized
  `encode`, `encode_into`, `encode_call`, `encode_call_into`; recursive `decode`,
  `decode_whole`, `decode_call`, `decode_call_whole` with lossy UTF-8 string
  decoding, nesting-depth and anti-DoS array-length guards, and exact tail-aware
  `decode_whole` trailing-byte checking (fixing `ethabi 18.0.0`'s `decode_whole`
  on dynamic parameters); plus Solidity `encode_packed`, `encode_packed_into`,
  and exact-width `encode_packed_typed`.
- **Zero-allocation fast wire cursor & writer (`cursor.blood`):** `@derive(Copy)`
  `AbiCursor` (with zero-copy `read_bytes_view`, `read_str_bytes`, `enter_tuple`,
  `enter_array`, `read_address_strict`) and `@derive(Copy)` `SliceAbiWriter` +
  `OffsetSlot` (in-place head offset reservation & patching in caller `mut [u8]`
  buffers under `@budget(max_heap_allocs: 0)`).

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the Apache License, Version 2.0 (see `LICENSE`).
