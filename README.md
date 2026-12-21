# Awesome AssemblyScript 😎

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome AssemblyScript packages, projects, tools, and resources.

AssemblyScript brings TypeScript-like syntax to WebAssembly with a focus on performance and low-level control. This list collects high-quality libraries, real-world projects, and learning resources from the ecosystem.

Inspired by https://github.com/sindresorhus/awesome

---

## Contents

- [Packages](#packages)
  - [Utility](#utility)
  - [Security](#security)
  - [Blockchain](#blockchain)
  - [Web](#web)
  - [Backend](#backend)
  - [Serialization](#serialization)
  - [Game Development](#game-development)
  - [Testing](#testing)
  - [Math & Numbers](#math--numbers)
  - [AST & Transforms](#ast--transforms)
  - [Build Tools](#build-tools)
  - [I/O](#io)
  - [Memory](#memory)
  - [Compression](#compression)
  - [WASI](#wasi)
  - [Lunatic VM](#lunatic-vm)
- [Projects](#projects)
  - [Games](#games)
- [Resources](#resources)


---

## Packages

### Utility

- [assemblyscript-regex](https://github.com/ColinEberhardt/assemblyscript-regex) - Regular-expression engine with a JavaScript-like RegExp API. (Partial syntax support; check compiler compatibility.)
- [as-container](https://github.com/yjhmelody/as-container) - Rust-like Result and Option types.
- [as-variant](https://github.com/MaxGraey/as-variant) - Variant type providing dynamic values.
- [as-string-sink](https://github.com/MaxGraey/as-string-sink) - Efficient string builder.
- [as-str](https://github.com/JairusSW/as-str) - UTF-16 and UTF-8 string views for slicing, searching, and trimming without copying character data. (Manual views allocate wrappers.)
- [as-random](https://github.com/MaxGraey/as-random) - Random number generators.
- [try-as](https://github.com/JairusSW/try-as) - Try/Catch exception support for AssemblyScript.

### Security

- [as-sha256](https://github.com/ChainSafe/ssz/tree/master/packages/as-sha256) - SHA-256 implementation in AssemblyScript with JavaScript bindings.
- [wasm-crypto](https://github.com/jedisct1/wasm-crypto) - Cryptographic primitives for hashing, message authentication, and digital signatures.
- [superfasthash](https://github.com/mjethani/superfasthash) - Non-cryptographic SuperFastHash implementation. (Unmaintained)
- [xoroshiro128starstar](https://github.com/krisselden/xoroshiro128starstar) - Seedable xoroshiro128** pseudorandom number generator. (Not cryptographically secure.)
- [rabin-wasm](https://github.com/hugomrdias/rabin-wasm) - Rabin fingerprinting.

### Blockchain

- [subscript](https://github.com/ascontract/subscript) - Subscript blockchain SDK.
- [biturbo](https://github.com/ewasm/biturbo) - Ethereum 1 EE using Turboproofs.
- [graph-ts](https://github.com/graphprotocol/graph-tooling/tree/main/packages/ts) - AssemblyScript library for writing subgraph mappings that index blockchain data with The Graph.
- [massa-as-sdk](https://github.com/massalabs/massa-as-sdk) - SDK for writing Massa smart contracts in AssemblyScript.
- [koinos-sdk-as](https://github.com/koinos/koinos-sdk-as) - SDK for writing Koinos smart contracts in AssemblyScript.

### Web

- [asdom](https://github.com/lume/asdom) - DOM bindings (WIP).
- [ecmassembly](https://github.com/aspkg/ecmassembly) - Bindings for JavaScript timers and promises; requires the AssemblyScript loader. (WIP)
- [fui-as](https://github.com/zion-sati/fui-as) - Build a11y-compliant WPF/SwiftUI-grade web apps in AssemblyScript running on the browser.

### Backend

- [as-lunatic](https://github.com/lunatic-solutions/as-lunatic) - High-level AssemblyScript bindings for Lunatic.

### Serialization

- [utf-as](https://github.com/JairusSW/utf-as) - UTF-8 and UTF-16 encoding, decoding, and validation with optional WebAssembly SIMD.
- [rlp](https://github.com/SteerProtocol/rlp) - RLP implementation.
- [json-as](https://github.com/JairusSW/json-as) - JSON implementation.
- [karmem](https://github.com/inkeliz/karmem) - Fast binary serialization format.
- [fass](https://github.com/JairusSW/fass) - Extremely fast schema-driven serializer.
- [as-proto](https://github.com/piotr-oles/as-proto) - Protobuf implementation.
- [as-msgpack](https://github.com/wapc/as-msgpack) - MessagePack implementation.
- [serial-as-borsh](https://github.com/gagdiez/serial-as/tree/main/borsh) - Borsh implementation.
- [serial-as-json](https://github.com/gagdiez/serial-as/tree/main/json) - JSON implementation. (Unmaintained)
- [assemblyscript-bson](https://github.com/nearprotocol/assemblyscript-bson) - BSON implementation. (Unmaintained)
- [assemblyscript-json](https://github.com/near/assemblyscript-json) - JSON implementation. (Unmaintained)

### Game Development

- [VectorEngine](https://github.com/battlelinegames/VectorEngine) - Vector rendering engine.
- [ASWebGLue](https://github.com/battlelinegames/ASWebGLue) - WebGL bindings.
- [koora](https://github.com/mrchantey/koora) - 3D game framework.

### Testing

- [as-pect](https://github.com/as-pect/as-pect) - Jest-like testing framework.
- [as-test](https://github.com/JairusSW/as-test) - Runtime-agnostic testing framework.
- [assemblyscript-unittest-framework](https://github.com/wasm-ecosystem/assemblyscript-unittest-framework) - Unit testing framework with assertions, function mocking, and coverage reporting.
- [vitest-pool-assemblyscript](https://github.com/themattspiral/vitest-pool-assemblyscript) - Vitest integration for running isolated AssemblyScript tests with coverage reporting.

### Math & Numbers

- [as-bignum](https://github.com/MaxGraey/as-bignum) - Fixed-size big numbers.
- [as-big](https://github.com/ttulka/as-big) - Arbitrary-precision decimal arithmetic.
- [as-bigint](https://github.com/polywrap/as-bigint) - Big integer math.
- [as-bignumber](https://github.com/polywrap/as-bignumber) - Arbitrary precision integers and decimals.
- [as-mpz](https://github.com/Hypercubed/as-mpz) - Arbitrary-precision integer library.

### AST & Transforms

- [visitor-as](https://github.com/as-pect/visitor-as) - Toolkit for building AssemblyScript transforms.

### Build Tools

- [WARPO](https://github.com/wasm-ecosystem/warpo) - Optimizing AssemblyScript-to-WebAssembly compiler. (Check compatibility with existing `asc` transforms.)

### I/O

- [wipc](https://github.com/JairusSW/wipc) - Frame-based socket and rpc over stdio. Supports any runtime.

### Memory

- [as-malloc](https://github.com/fabriciopashaj/as-malloc) - Lightweight malloc, realloc, and free.

### Compression

- [AS-LZMA](https://github.com/01alchemist/AS-LZMA) - LZMA implementation. (Unmaintained)

### WASI

- [wasi-shim](https://github.com/AssemblyScript/wasi-shim) - WASI shim for AssemblyScript.
- [as-wasi](https://github.com/jedisct1/as-wasi) - WASI API layer.

### Lunatic VM

- [as-lunatic](https://github.com/lunatic-solutions/as-lunatic) - WASI-like runtime with processes, IPC, networking, and distribution.

---

## Projects

- [Hoofdkantoor Demoscene](https://wasm-demo.codument.com/demo.html) - 90s demoscene in AssemblyScript.

### Games

- [Project-H](https://github.com/Tugcga/Project-H) - Pathfinding experiments and game.
- [wasmBoy](https://github.com/torch2424/wasmBoy) - Game Boy emulator.
- [atari2600-wasm](https://github.com/ColinEberhardt/atari2600-wasm) - Atari 2600 emulator.
- [wa-spectrum-engine](https://github.com/Dotneteer/wa-spectrum-engine) - ZX Spectrum emulator.
- [chess](https://github.com/mhonert/chess) - Chess engine.
- [gomoku-wasm](https://github.com/jolestar/gomoku-wasm) - Gomoku engine.
- [2d-videogame-in-assemblyscript](https://github.com/ttulka/2d-videogame-in-assemblyscript) - 2D platformer.

## Resources

- [Getting started](https://www.assemblyscript.org/getting-started.html) - Official guide to setting up a project and building and loading your first WebAssembly module.
- [Using the compiler](https://www.assemblyscript.org/compiler.html) - Reference for `asc` options, configuration, host bindings, and transforms.
- [Built with AssemblyScript](https://www.assemblyscript.org/built-with-assemblyscript.html) - Official ecosystem directory of AssemblyScript libraries and projects.
