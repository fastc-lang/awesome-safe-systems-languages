# Comparison tables

Side-by-side comparisons of the most notable projects in [Awesome Safe Systems Languages](README.md). The tables cover a subset of the list, not every entry.

## Methodology

- **Sources.** Every cell is taken from the project's own README, documentation, licence file or official website. We did not use third-party summaries or our own impressions.
- **Date checked.** 2026-12-19. Projects move fast, so treat every cell as a snapshot taken on that date.
- **`?`** means we could not verify the cell from the project's own material. It does not mean "no".
- **"none documented"** means we looked in the sources above and found no such feature. The feature may still exist somewhere we did not look.
- **Status** comes from the GitHub API (or the project's own forge or site): *active* = a push in the last three months; *slowing* = last push 3 to 24 months ago; *dormant* = no push in over two years; *archived* = the repository is archived or the project says it has stopped. The month of the last push is shown. Star counts are left out on purpose, because they go stale.
- **Bias.** This list is curated by fastc-lang, which maintains [fastC](https://github.com/fastc-lang/fastC). fastC is described here only by what ships in 1.0; work planned for 2.0 is marked "in progress (2.0)". Other projects win many rows, and they should.
- **Corrections welcome.** If a cell is wrong or out of date, please open a pull request that links to the project's own docs.

## Contents

- [Compile-to-C and C-successor languages](#compile-to-c-and-c-successor-languages)
- [Verification approaches](#verification-approaches)
- [Languages designed for AI agents](#languages-designed-for-ai-agents)
- [Strengths and trade-offs](#strengths-and-trade-offs)

## Compile-to-C and C-successor languages

| Project | Output | Memory safety approach | Contracts | Capability or effect tracking | Build-time code execution | C interop | Status | Licence |
|---|---|---|---|---|---|---|---|---|
| [fastC](https://github.com/fastc-lang/fastC) | Readable C11 | Move-only owning pointers and lexical borrow checks, plus runtime checks (bounds, null, signed overflow) in safe code; `unsafe` blocks opt out | `@requires`/`@ensures`: syntactic prover, opt-in Z3, runtime trap fallback | Capability-typed I/O (capabilities are typed function arguments) | None (no build scripts) | Both ways (`extern "C"` calls; generated C header for exports) | active (2026-12) | MIT |
| [Wuffs](https://github.com/google/wuffs) | C (library code) | Bounds, overflow and null safety proven at compile time; no allocation, no syscalls | Compile-time assertions, checked by a proof checker (not SMT) | Hermetic: no ambient authority, cannot make syscalls | ? | Used from C/C++ like any C library | active (2026-12) | MIT and Apache-2.0 |
| [Austral](https://github.com/austral/austral) | C | Linear types | none documented | Linear capabilities | None (no macros) | Calls C | slowing (2025-07) | Apache-2.0 with LLVM exception |
| [Koka](https://github.com/koka-lang/koka) | C (also JavaScript, Wasm) | Perceus reference counting, no GC or runtime system | none documented | Effect types and handlers | ? | Calls C | active (2026-12) | Apache-2.0 |
| [Nim](https://github.com/nim-lang/Nim) | C, C++ or JavaScript | ARC/ORC reference counting (ORC is the default) | none documented | Effect system: exception tracking and user-defined tags | Yes (macros, compile-time evaluation) | Both ways (`importc`, `exportc`) | active (2026-12) | MIT |
| [V](https://github.com/vlang/v) | Human-readable C (also JavaScript, native) | GC by default; optional autofree, arena or manual | `requires`/`ensures` checked at runtime; experimental SMT proofs with `v verify` [^v] | none documented | Yes (compile-time functions) | Both ways | active (2026-12) | MIT |
| [Carp](https://github.com/carp-lang/Carp) | C | Linear types with ownership, borrowing and lifetimes; no GC | none documented | none documented | Yes (Lisp macros, compile-time scripting) | Calls C | active (2026-11) | Apache-2.0 |
| [C3](https://github.com/c3lang/c3c) | Native (LLVM) | Manual; runtime checks in safe mode | `@require`/`@ensure`: compile-time for simple cases, runtime in safe mode, assumed in unsafe mode [^c3] | none documented | Yes (compile-time execution, macros) | Both ways (full C ABI compatibility) | active (2026-12) | Compiler LGPL-3.0; stdlib and rest MIT |
| [Zig](https://ziglang.org) | Native (LLVM) | Manual, explicit allocators; runtime safety checks in Debug and ReleaseSafe | none documented | none documented | Yes (`comptime`; `build.zig` runs at build time) | Both ways (`@cImport`, `export`) | active (2026-12, [Codeberg](https://codeberg.org/ziglang/zig)) | MIT |
| [Odin](https://github.com/odin-lang/Odin) | Native (LLVM) | Manual, allocators via the context system; runtime bounds checks (switchable) | none documented | none documented | `when` compile-time conditionals; no macros documented | Calls C (foreign system) | active (2026-12) | zlib |
| [Hare](https://harelang.org) | Native (QBE) | Manual; bounds-checked arrays and slices | none documented | none documented | None (no comptime, generics or metaprogramming) | Both ways (C ABI superset) | active (0.26.3, 2026-12) | Stdlib MPL-2.0, compiler GPL-3.0 |
| [Vale](https://github.com/ValeLang/Vale) | Native (LLVM) | Generational references and single ownership | ? | none documented | ? | Both ways (externs and exports) | archived per its README [^vale] (last push 2026-09) | Apache-2.0 |
| [Cake](https://github.com/thradams/cake) | C89 | Static flow analysis of object lifetimes (ownership) for C | none documented | none documented | ? | Is C (C23 front end) | active (2026-12) | GPL-3.0 with an AI-training restriction addendum [^cake] |
| [ZetZ](https://github.com/zetzit/zz) | Plain C | All memory access proven defined by SMT symbolic execution at compile time | `where`/`model` clauses, proven with an SMT solver | none documented | Yes (procedural macros run at compile time) | Both ways (emits C and headers) | archived (2022-06) | MIT |

[^v]: V's docs call `v verify` experimental and limited to a documented subset. It uses Z3 or cvc5 and reports counterexamples. `-prod` builds erase the runtime checks.
[^c3]: From the C3 contracts page: in safe mode contracts are runtime asserts; otherwise a violation is unspecified behaviour and the compiler may assume contracts hold.
[^vale]: The Vale README says the project is archived and continues as [Valen](https://github.com/valen-lang/valen). The GitHub repository itself is not marked archived.
[^cake]: Cake's LICENSE file adds a clause forbidding use of the software for AI model training on top of GPL-3.0.

## Verification approaches

Automation levels: *automatic* = no proof annotations needed beyond the property or harness; *auto-active* = you write specifications, loop invariants and sometimes lemmas, and a solver does the rest; *interactive* = you write the proofs, helped by tactics.

| Project | What is verified | Technique | Automation | Counterexamples | Loop invariants and quantifiers | Output | Typical use |
|---|---|---|---|---|---|---|---|
| [fastC](https://github.com/fastc-lang/fastC) | Its own language | Syntactic discharger, then opt-in Z3 for linear-integer obligations (500 ms each); unproven clauses become runtime traps | Automatic (unproven clauses fall back to runtime checks) | In progress (2.0) | Loop invariants in progress (2.0); quantifiers ? | Readable C11 | Pre/postconditions on agent-written systems code |
| [Wuffs](https://github.com/google/wuffs) | Its own language | Built-in proof checker over compile-time facts; "not an SMT solver" | Auto-active (explicit `assert`, sometimes naming an axiom) | No (reports the failing bound and known facts) | Loop `pre`/`inv`/`post` required; quantifiers ? | C library | Decoders for untrusted file formats |
| [Dafny](https://github.com/dafny-lang/dafny) | Its own language | Verification conditions via Boogie, discharged by SMT (Z3) | Auto-active | Yes | Loop invariants; bounded and unbounded quantifiers | C#, Go, Python, Java, JavaScript | Verified programs that ship into mainstream runtimes |
| [F*](https://github.com/FStarLang/FStar) | Its own language | Dependent and refinement types; SMT (Z3) plus tactics | Auto-active, with tactic proofs when needed | ? | ? | OCaml, F#, C (via KaRaMeL), Wasm | Verified crypto and parsers (HACL*, EverParse) |
| [SPARK](https://github.com/AdaCore/spark2014) | Ada subset | Deductive proof (GNATprove) via Why3 to cvc5, Z3 and Alt-Ergo | Auto-active | Yes (`--counterexamples=on`) | `pragma Loop_Invariant`; quantifiers ? | Ada, compiled by GNAT | High-reliability and safety-critical software |
| [Whiley](https://github.com/Whiley/WhileyCompiler) | Its own language | Verifying compiler with its own theorem prover (WyTP); Boogie backend | Automatic and interactive (per WyTP) | ? | Quantifiers supported by WyTP; loop invariants ? | JavaScript, JVM, C backends | ? |
| [Verus](https://github.com/verus-lang/verus) | Rust (subset) | SMT (Z3) on verification conditions | Auto-active | ? | Loop invariants; `forall`/`exists` | Rust (built by rustc) | Rust systems code, including concurrent code |
| [Kani](https://github.com/model-checking/kani) | Rust | Bit-precise bounded model checking | Automatic (you write a harness) | Yes (concrete playback writes a unit test) | Loop unwinding bounds; loop contracts experimental; quantifiers ? | Rust (built by rustc) | Undefined behaviour and panics in `unsafe` Rust |
| [Creusot](https://github.com/creusot-rs/creusot) | Rust | Deductive: translation to Coma, Why3 to SMT solvers | Auto-active | ? | `#[invariant]` loop invariants; `forall` | Rust (built by rustc) | Functional correctness (for example the CreuSAT solver) |
| [Prusti](https://github.com/prusti/prusti) | Rust | Deductive, built on Viper | Automatic for panics and overflow; auto-active for contracts | Opt-in (`COUNTEREXAMPLE` flag) | Loop body invariants; `forall`/`exists` | Rust (built by rustc) | Absence of panics and overflows; contracts |
| [Frama-C](https://frama-c.com) | C (ACSL specs) | WP (weakest precondition) to Alt-Ergo, Z3, CVC4 or Coq; Eva abstract interpretation; E-ACSL runtime checks | Auto-active; "up to 98%" of VCs proved automatically on real case studies (per site) | ? | ACSL `loop invariant`; `\forall` | C (analyses existing code) | Industrial C; certification (DO-178, IEC 60880, Common Criteria EAL 6-7) |
| [CBMC](https://github.com/diffblue/cbmc) | C, C++ | Bounded model checking (loop unwinding, then a decision procedure) | Automatic | Yes (counterexample traces) | Unwinding by default; loop invariants and quantifiers via code contracts | C (analyses existing code) | Bounds, pointer safety and assertions in C/C++ |
| [ESBMC](https://github.com/esbmc/esbmc) | C, C++, CUDA, Python, Rust, Solidity and more | SMT-based bounded model checking and k-induction | Automatic | Yes | k-induction; experimental Lean 4 translation with user-supplied loop invariants | Analyses existing code | Runtime errors, data races and deadlocks |
| [VeriFast](https://github.com/verifast/verifast) | C, Rust, Java | Separation logic, modular symbolic execution | Auto-active (annotations and lemma functions) | ? | Loop invariants in separation logic; quantifiers ? | Analyses existing code | Memory and thread safety (for example a Linux USB keyboard driver) |
| [Lean 4](https://github.com/leanprover/lean4) | Its own language | Dependent type theory, proof assistant | Interactive, with automation tactics such as `grind` | ? | Specifications as dependent types | Native code | Mathematics (Mathlib) and verified software (AWS Cedar) |

## Languages designed for AI agents

| Project | Stated goal | Contracts or verification | Effects or capabilities | Structured diagnostics or MCP | Shipped agent skill | Output | Implemented in | Status |
|---|---|---|---|---|---|---|---|---|
| [fastC](https://github.com/fastc-lang/fastC) | "A systems language for verifiable AI-generated software" | `@requires`/`@ensures`: syntactic, opt-in Z3, runtime trap; counterexamples, refinement types and verification levels in progress (2.0) | Capability-typed I/O | JSON diagnostics; MCP server (`fastc mcp`) | No | Readable C11 | Rust | active (2026-12) |
| [Vera](https://github.com/aallan/vera) | "Designed for large language models to write" | Mandatory `requires`/`ensures`; Z3 proofs, counterexamples, runtime fallback | Typed algebraic effects; pure by default | JSON (`--json`) with stable codes; LSP with agent proof-delta methods; no toolchain MCP server (an MCP tool server is on the roadmap) | Yes (`SKILL.md`) | WebAssembly (CLI, browser, WASI 0.2) | Python | active (2026-12) |
| [Aver](https://github.com/jasisz/aver) | "Designed for AI to write and humans to review" | `verify` blocks (cases and laws); Lean proof export and Lean-checked artifact certificates | Effects in signatures; `aver capabilities` | JSON (`--json`); no MCP server found | Yes (`aver agent-connect` installs `SKILL.md` files) | Bytecode VM, Rust, wasm-gc, WASI 0.2 | Rust | active (2026-12) |
| [Deed](https://github.com/deed-lang/deed) | "Built for code that machines write and humans review" | Refinements, `where` and `ensures`; built-in checker labels each obligation proven, tested or guarded | Effect rows and explicit capabilities | JSON (`--format json`); MCP server (`deed mcp`); `deed review` receipts | none found | Interpreter, WebAssembly | Rust | active (2026-12) |
| [Fire](https://github.com/justrach/firelang) | "A programming language for AI agents, built to evolve with them" | `requires`/`ensures` and theorems; Z3 with counterexamples; optional Lean 4 replay | `uses [...]` effect lists; pure by default | JSON lint diagnostics; no MCP server found | Yes (agent guide `skill.md` on its site) | Native ARM64 and x86-64; Wasm for checked functions | Self-hosted, bootstrapped from a C11 seed | active (2026-12) |
| [Almide](https://github.com/almide/almide) | "When the model is wrong, the compiler names the fix" | No user contracts documented; `almide verify` checks witnesses (ownership, bounds, names, capabilities) for the shipped wasm | `effect fn` with explicit propagation | MCP server (`almide mcp`) with JSON results | Claude Code plugin and `llms.txt` | Native (via Rust), WebAssembly | Rust | active (2026-12) |
| [Neva](https://github.com/nevalang/neva) | Dataflow language; "extremely LLM-friendly" (repo description) | none documented | none documented | ? | In-repo `SKILL.md` under `.codex/skills/` | Go source, then native or Wasm | Go | active (2026-12) |
| [Edict](https://github.com/Sowiedu/Edict) | "A programming language designed for AI agents"; programs are JSON ASTs | Pre/postconditions verified by Z3, with counterexamples | Effect tracking (`pure`, `reads`, `writes`, `io`, `fails`); host capabilities via adapters | Typed JSON errors; MCP server | In-repo `SKILL.md` files under `.agent/skills/` | WebAssembly | JavaScript (Node.js) | active (2026-12) |
| [BAML](https://github.com/BoundaryML/baml) | "The programming language for agents" | none documented | none documented (typed, statically analysed errors) | ? | Yes (`baml skill add`; skills built into the CLI) | Runs standalone or is called from TypeScript, Python, Go, C#, Java and others | Rust | active (2026-12) |

## Strengths and trade-offs

| Project | Best at | Trade-off | Choose it when |
|---|---|---|---|
| [Wuffs](https://github.com/google/wuffs) | Decoders that are memory-safe with every check done at compile time, and as fast as C | Not general purpose: libraries only, no syscalls, no allocation; you annotate proofs by hand | You need a parser or decoder for untrusted input inside a C or C++ program |
| [fastC](https://github.com/fastc-lang/fastC) | I/O authority visible in signatures, no build-time code execution, readable C11 output | Young (1.0); proofs cover syntactic and linear-integer cases only; counterexamples, loop invariants and refinement types are not shipped yet | Agent-written code must be auditable by a human and portable to any C toolchain |
| [Austral](https://github.com/austral/austral) | Linear types plus linear capabilities, with a deliberately small feature set | Bootstrapping compiler without separate compilation; small standard library; slowing activity | You want capability-based security and linear resources in a strict, simple language |
| [Koka](https://github.com/koka-lang/koka) | Typed effects and handlers compiled to C without a GC | Its README calls it a research language "not quite ready for production use" | You want effect-typed functional programming with native output |
| [Nim](https://github.com/nim-lang/Nim) | Powerful macros and compile-time evaluation, C/C++/JS output, deterministic ARC/ORC memory management | Macros and compile-time evaluation run code during the build; no contracts | You want high-level ergonomics on top of a C toolchain |
| [Zig](https://ziglang.org) | C interop and cross-compilation (`zig cc` as a drop-in C/C++ compiler); `comptime` | Manual memory; safety checks depend on build mode; `build.zig` runs code at build time | You are replacing or extending a C build and toolchain |
| [C3](https://github.com/c3lang/c3c) | Staying close to C, with full ABI compatibility, slices, modules and contracts | Contracts are runtime asserts in safe mode and assumptions otherwise; manual memory | You are modernising C code a file at a time |
| [Hare](https://harelang.org) | Simplicity and stability; a QBE backend small enough for one person to understand | No generics or metaprogramming; fewer memory-safety guarantees than Rust; no proprietary OS support upstream | You write system tools for free operating systems and value a small toolchain |
| [Dafny](https://github.com/dafny-lang/dafny) | Auto-active verification with counterexamples in the editor | Targets C#, Go, Python, Java and JavaScript; no C output listed | You verify algorithms that ship into those runtimes |
| [F*](https://github.com/FStarLang/FStar) | Proof-oriented programming that ships: HACL* crypto in Firefox, Python and Linux | Dependent types and an extraction step to learn | You need high-assurance crypto or parsers extracted to C |
| [SPARK](https://github.com/AdaCore/spark2014) | Industrial high-reliability software, with commercial support | Ada only; the main line tracks a GNAT version that is not public | You build safety- or security-critical software that must be certified |
| [Verus](https://github.com/verus-lang/verus) | SMT-based proofs of Rust systems code, including raw pointers and concurrency | Supports a subset of Rust; its README warns features may be broken or missing | You already write Rust and want full functional correctness |
| [Kani](https://github.com/model-checking/kani) | Push-button, bit-precise checking of `unsafe` Rust, with concrete counterexample tests | Bounded by loop unwinding; loop contracts are experimental | You want to check `unsafe` blocks and panics in CI |
| [Frama-C](https://frama-c.com) | Analysing existing C with ACSL, with a certification track record | Obligations the solvers miss need manual proof (for example in Coq) | You must verify C you already have, to a certification standard |
| [CBMC](https://github.com/diffblue/cbmc) | Fully automatic bounded checking of C and C++, with counterexample traces | Bounded by loop unwinding unless you write contracts | You are hunting memory-safety bugs in existing C |
| [Lean 4](https://github.com/leanprover/lean4) | General theorem proving and programming in one system; Mathlib; AWS Cedar | You write proofs yourself (tactics help); not push-button | Your properties are beyond what an SMT solver can do automatically |
| [Vera](https://github.com/aallan/vera) | Mandatory contracts with Z3 counterexamples, designed for LLM authors; ships a `SKILL.md` | WebAssembly output only; draft specification; no variable names by design | Agent-generated code should run in a WebAssembly sandbox |
