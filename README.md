# `eth_abi` — Pure Blood Zero-Alloc Ethereum Contract ABI, Keccak-256 & Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/eth-abi/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/eth-abi/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/eth-abi@v0.1.0 --name eth_abi`
> **Docs & Benchmarks:** [blood-libs.github.io/eth-abi/](https://blood-libs.github.io/eth-abi/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.282 ms | 0.640 ms | **Blood 2.27× faster** |
| WASM32 `Oz` gz | 14.7 KiB | 25.4 KiB | -42% |
| Native ELF / RSS | 191.7 KiB / 1852 KiB | 342.2 KiB / 2192 KiB | -44% ELF |
| LLVM Tests | 69/69 passed (0.90s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room **Ethereum Contract ABI** encoder, decoder, legacy Keccak-256
signature calculator, human-readable Solidity signature parser, Solidity
`abi.encodePacked` tight packer, and zero-allocation `AbiCursor` /
`SliceAbiWriter` wire codecs in pure **Blood `v0.0.26`**, engineered for
semantic parity against [`rust-ethereum/ethabi`](https://github.com/rust-ethereum/ethabi)
(`ethabi 18.0.0`, `Apache-2.0`) and the
[Ethereum Contract ABI Specification](https://docs.soliditylang.org/en/latest/abi-spec.html).

## Capabilities & Scope

- **Core Types & Exact 256-Bit Integers (`types.blood`):**
  - Canonical ABI constants (`WORD_LEN = 32`, `ADDRESS_LEN = 20`, `SELECTOR_LEN = 4`,
    `MAX_NESTING_DEPTH = 32`, `MAX_ZERO_SIZE_ARRAY_LEN = 65_536`).
  - Zero-allocation `@derive(Copy, Eq, Hash, Show)` `AbiError` with 18 explicit
    variants (`EmptyInput`, `InvalidData`, `TruncatedData`, `InvalidOffset`,
    `InvalidLength`, `InvalidBool`, `InvalidAddressPadding`, `TrailingBytes`,
    `SelectorMismatch`, `InvalidSignature`, `InvalidParamType`, `InvalidHex`,
    `InvalidBitWidth`, `InvalidFixedBytesLength`, `TypeMismatch`, `BufferTooSmall`,
    `InvalidUtf8`, `DepthLimitExceeded`).
  - Zero-allocation `@derive(Copy, Eq, Ord, Hash, Show)` value types: `Word`
    (`[u8; 32]`), `Address` (`[u8; 20]`), `Selector` (`[u8; 4]`), big-endian
    4-limb `U256` (`from_be_slice`, `write_be_into`, `bit_len`, `fits_bits`,
    `as_u64`/`as_u32`, minimal hex), and two's-complement signed `I256`
    (`std.Ord`, `from_i64`, `as_i64`, `neg_wrapping`, `abs_u256`, `sign_extend`,
    `fits_bits`).
  - Complete `ParamType` and `Token` dynamic schema/value enums (`Address`,
    `Bytes`, `Int`, `Uint`, `Bool`, `String`, `Array`, `FixedBytes`, `FixedArray`,
    `Tuple`) with `is_dynamic`, `head_size`, `type_check`, `types_check`,
    `format_canonical`, `format_for_abi`, `format_display`, and `as_*` / `into_*`
    extractors.
- **Zero-Alloc Keccak-256 & Streaming Signatures (`keccak.blood`):**
  - Legacy Ethereum Keccak-256 (`0x01` padding, NOT NIST SHA3-256 `0x06`):
    `keccak256`, `keccak256_into`, `short_signature_bytes`, `short_signature_str`,
    `long_signature_bytes`, `long_signature_str`, and `selector_from_calldata`.
  - Streaming `short_signature(name, params)` and `long_signature(name, params)`:
    feeds canonical Solidity parameter type strings directly into `std.crypto.Keccak256`
    with **0 heap allocations** (no intermediate `Vec<String>`).
- **Type & Human-Readable Signature Parser (`signature.blood`):**
  - `parse_param_type` / `parse_param_type_bytes` for canonical Solidity types
    including arbitrarily nested tuples and mixed fixed/dynamic arrays.
  - `parse_function_signature` & `FunctionSignature` supporting canonical and
    human-readable Solidity declarations (optional `function` / `event` keyword,
    `memory`/`calldata`/`storage`/`indexed` modifiers, parameter names), computing
    the exact 4-byte `selector`, 32-byte `topic0()`, and `canonical()` form.
- **Dynamic ABI Codec & Solidity Tight Packing (`codec.blood`):**
  - Single-pass pre-sized ABI encoder (`encode`, `encode_into`, `encode_call`,
    `encode_call_into`) — computes exact head + tail byte length up front and
    writes directly into one pre-zeroed buffer without intermediate `Mediate` trees.
  - Recursive ABI decoder (`decode`, `decode_whole`, `decode_call`,
    `decode_call_whole`) with nesting-depth and zero-size array DoS guards, lossy
    UTF-8 string decoding matching `ethabi 18.0.0`, and tail-accurate `decode_whole`.
  - Solidity Non-Standard Packed Mode: `encode_packed`, `encode_packed_into`,
    and exact-width `encode_packed_typed` (e.g. Uniswap V3 path
    `(address, uint24, address)` -> 43 bytes and EIP-191 personal-sign digests).
- **Zero-Alloc Fast Wire Cursor & Writer (`cursor.blood`):**
  - `AbiCursor` (`@derive(Copy)` over `[u8]`): `from_calldata`, `at_frame`,
    `read_word`, `read_bytes32`, `read_address`, `read_address_strict`,
    `read_bool`, `read_u256`, `read_i256`, `read_u64`, `read_u32`,
    `read_u128_parts`, `read_i64`, `read_fixed_bytes_view`, `read_offset`,
    `read_bytes_view`, `read_str_bytes` (strict UTF-8), `enter_tuple`, and
    `enter_array`.
  - `SliceAbiWriter` (`@derive(Copy)` writing into caller `mut [u8]`):
    `write_selector`, `begin_frame`/`end_frame`, primitive word writers,
    `reserve_offset` / `reserve_offset_array`, in-place `patch_offset` /
    `patch_offset_at`, `write_bytes_tail`, `write_str_tail`, `begin_array_tail`,
    and `begin_tuple_tail` in **0 heap allocations**.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** streaming
  Keccak-256 & signature hashing, `SliceAbiWriter` + `AbiCursor` nested batch-order
  and `multicall(uint256,bytes[])` calldata round-trips, Uniswap V3
  `exactInputSingle` calldata codec, and `U256`/`I256`/hex wire operations all pass
  `@budget(max_heap_allocs: 0)` verification.
- **Verified & fuzz-hardened:** 69 BIR VM tests (`0 failed`, `0 refused`,
  `0 lint findings`) across `eth_abi_tests.blood` (57 Solidity ABI Spec &
  `ethabi 18.0.0` parity tests) and `budget_property_tests.blood` (5
  `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property suites, and 2
  zero-trap fuzz suites).

## Installation

Add `eth_abi` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "eth_abi", git: "https://github.com/Blood-Libs/eth-abi", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Dynamic Calldata Encode & Decode

```blood
let sig: eth_abi.FunctionSignature = eth_abi.parse_function_signature(
    "function transfer(address to, uint256 value)",
)?
assert sig.selector.to_hex() == "a9059cbb"

let to: eth_abi.Address = eth_abi.Address.from_hex("0x1111111111111111111111111111111111111111")?
let amount: eth_abi.U256 = eth_abi.U256.from_u64(1_000_000u64)

let calldata: Vec<u8> = eth_abi.encode_call(sig.selector, [.Address(to), .Uint(amount)])
let decoded: Vec<eth_abi.Token> = eth_abi.decode_call_whole(
    sig.selector,
    sig.params.view_of(),
    calldata.view_of(),
)?
assert decoded[0u64].as_address() == .Some(to)
assert decoded[1u64].as_uint() == .Some(amount)
```

### Zero-Alloc `SliceAbiWriter` + `AbiCursor` Calldata Round-Trip

```blood
let buf: [u8; 256] = [0u8; 256]
let sel: eth_abi.Selector = eth_abi.short_signature_str("multicall(uint256,bytes[])")

let w: eth_abi.SliceAbiWriter = eth_abi.SliceAbiWriter.new()
w.write_selector(mut buf, sel)?
w.write_u64(mut buf, 1_750_000_000u64)?
let slot: eth_abi.OffsetSlot = w.reserve_offset(mut buf)?
let prev: u64 = w.begin_array_tail(mut buf, slot, 1u64)?
let h0: u64 = w.reserve_offset_array(mut buf, 1u64)?
w.patch_offset_at(mut buf, h0, w.frame_base)?
w.write_dynamic_bytes_body(mut buf, [0xdeu8, 0xadu8, 0xbeu8, 0xefu8])?
w.end_frame(prev)

let pair: (eth_abi.Selector, eth_abi.AbiCursor) =
    eth_abi.AbiCursor.from_calldata(buf[0u64..w.written_len()])?
assert pair.0 == sel
let cur: eth_abi.AbiCursor = pair.1
assert cur.read_u64()? == 1_750_000_000u64
let arr: (eth_abi.AbiCursor, u64) = cur.enter_array()?
assert arr.1 == 1u64
assert std.bytes.eq(arr.0.read_bytes_view()?, [0xdeu8, 0xadu8, 0xbeu8, 0xefu8])
```

## Parity & Coverage vs Upstream `ethabi 18.0.0`

| Capability | Upstream `ethabi 18.0.0` | `eth_abi` `v0.1.0` |
|---|---|---|
| Core types (`Word`, `Address`, `Uint`/`U256`, `Int`/`I256`, `Selector`) | Yes (`ethereum-types`, `Int` aliased to `U256`) | Yes (dedicated signed `I256` with `std.Ord` & `sign_extend`, `@derive(Copy)`) |
| `ParamType` & `Token` (all 10 Solidity ABI kinds) | Yes (note: `Tuple` `type_check` panics if longer) | Yes (`type_check` checks tuple arity safely, `as_*` + `into_*` extractors) |
| Dynamic `encode` / `encode_into` / `encode_call` | Yes (`encode` via intermediate `Mediate`/`Word` trees) | Yes (single-pass pre-sized buffer + reusable `encode_into`) |
| Dynamic `decode` / `decode_whole` / `decode_call` | Yes (`decode_whole` fails on dynamic params) | Yes (`decode_whole` tracks full head+tail extent + depth/DoS guards) |
| Legacy Keccak-256 `short_signature` & `long_signature` | Yes (allocates formatted `String`) | Yes (streaming zero-alloc `@budget(max_heap_allocs: 0)`) |
| Type & signature parsing (`ParamType` / human-readable Solidity) | `param_type::Reader` (requires `serde` feature) | Yes (`parse_param_type` + `parse_function_signature`, always enabled) |
| Solidity `abi.encodePacked` (tight packing) | Not built-in | Yes (`encode_packed`, `encode_packed_into`, exact-width `encode_packed_typed`) |
| Zero-alloc wire cursor & slice writer | Not built-in | Yes (`AbiCursor`, `SliceAbiWriter`, verified `@budget(max_heap_allocs: 0)`) |
| Contract JSON ABI (`serde` / `serde_json`), `LenientTokenizer`, `Event::filter` | Optional `serde` / `full-serde` features | Out of scope in `v0.1.0` (zero external deps, `std` only) |

## Known Limitations

- JSON Contract ABI loading (`Contract::load`, `serde`/`serde_json` schema AST),
  string tokenizers (`LenientTokenizer`/`StrictTokenizer`), and high-level
  `Event::filter` topic builders are out of scope in `v0.1.0` to keep `eth_abi`
  100% dependency-free (`std` only). Human-readable Solidity function and event
  signatures (`parse_function_signature`, `short_signature`, `long_signature`)
  and raw calldata/event payload encoding & decoding are fully supported.
- `parse_param_type` strictly enforces canonical Solidity integer bit widths
  (`8..=256`, multiples of `8`), fixed byte lengths (`1..=32`), and rejects
  unrecognized scalar names (unlike `ethabi::param_type::Reader`, which maps any
  unrecognized scalar name to `Uint(8)` as a Solidity enum fallback).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`13645874651417975959`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 289-eth-abi Benchmark Workload (Ethereum Contract ABI Decode, Keccak-256 Signature Hashing & Re-Encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.282 ms/call | 0.640 ms/call | **Blood 2.27× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1852 KiB | 2192 KiB | -16% |
| **Native ELF binary** (stripped release) | 191.7 KiB | 342.2 KiB | -44% |
| **Release build time** (cold) | 1.9s | 6.5s | 3.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.409 ms/call | 1.042 ms/call | **Blood 2.55× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 61.5 KiB / **19.9 KiB** | 78.8 KiB / 28.6 KiB | -30% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 34.0 KiB / **14.7 KiB** | 59.2 KiB / 25.4 KiB | -42% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=69 executed=69 passed=69 failed=0 skipped=0 refused=0` (0.90s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.27× faster natively** (`0.282 ms` vs `0.640 ms`) and **Blood is 2.55× faster in WASM32** (-42% `Oz` gz), with `0 unsafe`, `caps: []`, -44% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
