# Changelog

All notable changes to `eth_abi` (`Blood-Libs/eth-abi`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & 256-Bit Integers (`types.blood`):** ABI constants (`WORD_LEN`,
  `ADDRESS_LEN`, `SELECTOR_LEN`, `MAX_NESTING_DEPTH`, `MAX_ZERO_SIZE_ARRAY_LEN`),
  zero-allocation `@derive(Copy, Eq, Hash, Show)` `AbiError` (18 variants),
  `Word`, `Address`, `Selector`, big-endian 4-limb `U256`, two's-complement
  signed `I256` (`std.Ord`, `sign_extend`, `fits_bits`, `neg_wrapping`,
  `abs_u256`), hex codecs, and complete `ParamType` / `Token` enums with
  `is_dynamic`, `head_size`, safe `type_check`/`types_check`, canonical/ABI
  formatting, and `as_*`/`into_*` extractors.
- **Zero-Allocation Keccak-256 & Signatures (`keccak.blood`):** legacy Ethereum
  Keccak-256 (`0x01` padding) `keccak256` / `keccak256_into`,
  `short_signature_bytes` / `short_signature_str`, `long_signature_bytes` /
  `long_signature_str`, `selector_from_calldata`, and zero-allocation streaming
  `short_signature` / `long_signature`.
- **Type & Signature Parser (`signature.blood`):** `parse_param_type`,
  `parse_param_type_bytes`, `parse_function_signature`, `FunctionSignature`, and
  `format_canonical_signature` for canonical and human-readable Solidity
  function/event signatures.
- **Dynamic ABI Codec & Solidity Tight Packing (`codec.blood`):** single-pass
  pre-sized `encode`, `encode_into`, `encode_call`, `encode_call_into`;
  recursive `decode`, `decode_whole`, `decode_call`, `decode_call_whole` with
  depth and anti-DoS guards; plus `encode_packed`, `encode_packed_into`, and
  exact-width `encode_packed_typed`.
- **Zero-Allocation Fast Wire Codec (`cursor.blood`):** `@derive(Copy)`
  `AbiCursor` (zero-copy slice views, strict address/bool/UTF-8 readers,
  nested tuple/array frame traversal) and `@derive(Copy)` `SliceAbiWriter` +
  `OffsetSlot` (in-place head offset reservation & patching).
- **Verification Suite:** 69 BIR VM tests (`0 failed`, `0 refused`,
  `0 lint findings`) across `eth_abi_tests.blood` (57 Solidity ABI Spec &
  `ethabi 18.0.0` parity tests) and `budget_property_tests.blood` (5
  `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property tests, and 2
  zero-trap fuzz suites).
