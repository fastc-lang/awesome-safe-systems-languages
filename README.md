# Awesome Safe Systems Languages [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Languages and tools that make low-level code safer: by compiling to C, by proving contracts, by typing capabilities, or by being designed for code that AI agents write and humans review.

Curated by [fastc-lang](https://github.com/fastc-lang). We maintain [fastC](https://github.com/fastc-lang/fastC), which is listed below alongside the projects we learn from. Inclusion is about ideas, not popularity. Corrections and additions are welcome: see [Contributing](#contributing).

Status markers: 🗄️ archived · 💤 no commits in two years.

See the [comparison tables](COMPARISON.md) for side-by-side features, verification approaches and trade-offs of the most notable projects.

## Contents

- [Compile to C](#compile-to-c)
- [Safer C and C successors](#safer-c-and-c-successors)
- [Contracts and SMT-checked languages](#contracts-and-smt-checked-languages)
- [Verifiers for existing languages](#verifiers-for-existing-languages)
- [Capabilities and effects](#capabilities-and-effects)
- [Designed for AI agents](#designed-for-ai-agents)
- [Proof assistants and verified compilation](#proof-assistants-and-verified-compilation)
- [Libraries worth vendoring](#libraries-worth-vendoring)
- [Comparison tables](#comparison-tables)
- [Contributing](#contributing)

## Compile to C

Languages whose compiler output is C you can read, audit and build with any C toolchain.

- [Wuffs](https://github.com/google/wuffs) - Safe language for parsing untrusted file formats. Compile-time bounds and overflow proofs, emits readable C. Used in production in Chromium.
- [fastC](https://github.com/fastc-lang/fastC) - Capability-typed I/O, mandatory `@requires`/`@ensures` contracts (syntactic, interval, bit-precise Z3 with counterexamples, runtime), refinement types and loop invariants; checks the verifier proves are removed from the generated C. Proof-backed `@panics(never)` and spec `@example`s the contract must entail. Spec files with a human approval gate for spec changes, signed with SSH keys. No executable build scripts. Memory safety is partial: escape analysis and move semantics rule out references that outlive their local, use after free and double free in safe code, but the prelude and runtime are trusted, `unsafe` and FFI are unchecked, and leaks are possible. Emits C11 (also MSVC on Windows); the prelude includes SHA-256/HMAC (unaudited) and a linear-time regex.
- [Austral](https://github.com/austral/austral) - Linear types and capability-based security, with a C backend.
- [Koka](https://github.com/koka-lang/koka) - Effect-typed functional language, compiles to C with Perceus reference counting.
- [Nim](https://github.com/nim-lang/Nim) - Systems language with a C backend and macros.
- [V](https://github.com/vlang/v) - Simple, fast language that compiles to C.
- [Carp](https://github.com/carp-lang/Carp) - Statically typed Lisp without a GC, with borrow checking, compiles to C.
- [Cake](https://github.com/thradams/cake) - C23 front end and transpiler with static ownership and flow analysis.
- [Aether](https://github.com/aether-lang-dev/aether) - Actor-based systems language that compiles to readable C.
- [Lobster](https://github.com/aardappel/lobster) - Statically typed game-scripting language with a C/C++ backend.
- [KaRaMeL](https://github.com/FStarLang/karamel) - Extracts verified Low* (F*) code to readable C. Powers HACL*.
- [Eurydice](https://github.com/AeneasVerif/eurydice) - Compiles a subset of Rust to C, for verified code.
- [ZetZ](https://github.com/zetzit/zz) - 🗄️ SMT-verified language that transpiled to C. The closest ancestor of this whole category.
- [Ivory](https://github.com/GaloisInc/ivory) - 💤 Haskell-embedded language that generates memory-safe C for embedded systems.
- [Kit](https://github.com/kitlang/kit) - 💤 Systems language with type inference and traits, compiles to C.

## Safer C and C successors

- [C3](https://github.com/c3lang/c3c) - Evolution of C with `@require`/`@ensure` contracts, modules and C ABI compatibility.
- [Zig](https://ziglang.org) - C replacement with comptime, explicit allocators and excellent cross-compilation (development moved to Codeberg).
- [Odin](https://github.com/odin-lang/Odin) - Data-oriented C alternative.
- [C2](https://github.com/c2lang/c2compiler) - C evolution with modules and no headers.
- [Cone](https://github.com/jondgoodwin/cone) - Safe systems language with gradual memory management.
- [Vale](https://github.com/ValeLang/Vale) - 🗄️ Memory-safe systems language using generational references and regions.
- [Ante](https://github.com/jfecher/ante) - Safe, low-level functional language.
- [Hylo](https://github.com/hylo-lang/hylo-new) - Mutable value semantics instead of references.
- [Carbon](https://github.com/carbon-language/carbon-lang) - Experimental successor to C++.
- [Checked C](https://github.com/checkedc/checkedc) - 💤 Bounds-checked extension of C.
- [Hare](https://harelang.org) - Small systems language (sourcehut).

## Contracts and SMT-checked languages

- [Dafny](https://github.com/dafny-lang/dafny) - Verification-aware language, SMT-backed, compiles to several targets.
- [F*](https://github.com/FStarLang/FStar) - Proof-oriented language with dependent types; low-level subset extracts to C.
- [SPARK](https://github.com/AdaCore/spark2014) - Formally verifiable subset of Ada.
- [Whiley](https://github.com/Whiley/WhileyCompiler) - 💤 Language with verified pre/postconditions and invariants.
- [Spectre](https://github.com/spectrelang/spectre) - Low-level design-by-contract language.
- [Briev](https://github.com/Randozart/briev-lang) - Contract-enforced language with an LLVM backend.
- [P](https://github.com/p-org/P) - Formal modelling language for asynchronous event-driven systems.

## Verifiers for existing languages

- [Verus](https://github.com/verus-lang/verus) - SMT-based verification for Rust systems code.
- [Kani](https://github.com/model-checking/kani) - Bit-precise model checker for Rust.
- [Creusot](https://github.com/creusot-rs/creusot) - Deductive verifier for Rust.
- [Prusti](https://github.com/prusti/prusti) - Viper-based verifier for Rust.
- [Aeneas](https://github.com/AeneasVerif/aeneas) - Translates Rust to pure functional models for proof.
- [Flux](https://github.com/flux-rs/flux) - Refinement types for Rust.
- [CBMC](https://github.com/diffblue/cbmc) - Bounded model checker for C and C++.
- [ESBMC](https://github.com/esbmc/esbmc) - SMT-based bounded model checker for C, C++ and more.
- [VeriFast](https://github.com/verifast/verifast) - Modular separation-logic verifier for C, Rust and Java.
- [Frama-C](https://frama-c.com) - Analysis and deductive verification of C with ACSL (GitLab).
- [VCC](https://github.com/microsoft/vcc) - 🗄️ Verifier for concurrent C.

## Capabilities and effects

- [Pony](https://github.com/ponylang/ponyc) - Actor language with reference capabilities.
- [Austral](https://github.com/austral/austral) - Capability-based security with linear types (also above).
- [Koka](https://github.com/koka-lang/koka) - Row-typed effects (also above).
- [Verona](https://github.com/microsoft/verona) - Research language for concurrent ownership.
- [Cadence](https://github.com/onflow/cadence) - Resource-oriented smart-contract language with capabilities.
- [Weir](https://github.com/weir-lang/weir) - Effect handlers typed as capabilities.
- [March](https://github.com/march-language/march) - Functional language with explicit capabilities.

## Designed for AI agents

A new category: languages that optimise for code an agent writes and a human reviews.

- [Vera](https://github.com/aallan/vera) - Mandatory contracts proved with Z3 or checked at runtime, typed effects, ships an Agent Skill. Compiles to WASM.
- [fastC](https://github.com/fastc-lang/fastC) - Capability signatures a reviewer can read, contracts with counterexamples from `fastc prove`, mutation testing of proven specs with `fastc mutate`, spec files whose changes need a person's approval (`specs.lock` gate with SSH-signed approvals, no MCP approve tool, a CI check), spec `@example`s checked against the contract, `fastc test`, misleading-contract lints, MCP server (including a standard-library lookup), Agent Skill and JSON diagnostics. Compiles to C11.
- [Aver](https://github.com/jasisz/aver) - Effects in signatures, verify blocks and Lean proof export.
- [Deed](https://github.com/deed-lang/deed) - Contracts, effect rows and explicit capabilities, built for code agents write and humans review.
- [Fire](https://github.com/justrach/firelang) - Contracts and theorems for AI agents, native and WASM output.
- [Almide](https://github.com/almide/almide) - Built so LLMs write it correctly; the compiler names the fix.
- [Neva](https://github.com/nevalang/neva) - Dataflow language with an LLM-friendly design.
- [Edict](https://github.com/Sowiedu/Edict) - Agents write the AST directly as JSON.
- [BAML](https://github.com/BoundaryML/baml) - DSL for typed LLM function calls.
- [Frama-C MCP](https://github.com/sysprog21/frama-c-mcp) - MCP server that gives agents Frama-C analysis and proofs on C.

## Proof assistants and verified compilation

- [Lean 4](https://github.com/leanprover/lean4) - Theorem prover and programming language.
- [CompCert](https://github.com/AbsInt/CompCert) - Formally verified optimising C compiler.
- [CakeML](https://github.com/CakeML/cakeml) - Verified implementation of ML with a verified compiler.

## Libraries worth vendoring

Small, permissively licensed C libraries with no build scripts: good references for any compile-to-C ecosystem.

- [cJSON](https://github.com/DaveGamble/cJSON) - Ultralightweight JSON parser in ANSI C.
- [json.h](https://github.com/sheredom/json.h) - Single-header JSON parser.
- [tiny-regex-c](https://github.com/kokke/tiny-regex-c) - 💤 Small, portable regex engine.
- [SQLite](https://sqlite.org) - The most deployed database, as a single C file.

## Comparison tables

[COMPARISON.md](COMPARISON.md) compares the most notable projects side by side: compile-to-C and C-successor languages, verification approaches, languages designed for AI agents, and a strengths and trade-offs table. Every cell is sourced from the project's own docs.

## Contributing

Open a pull request that adds one entry per line, in the form `- [Name](link) - Description.`, in the right section. Entries must be open source and must be safer than plain C in some concrete, stated way. Please mark archived (🗄️) or dormant (💤) projects.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
