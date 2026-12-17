## I'm Yarne
 
MSc Computer Science student at **KU Leuven**, working at the bottom of the stack: compilers, programming languages, and the systems they run on. I'm particularly interested in **type systems and program verification**, **secure compilation**, and **hardware capabilities (CHERI)** as a foundation for safer low-level software. I plan to pursue a PhD in this area after my master's.
 
[Website](https://yarne.me) · [Blog](https://yarne.me/blog) · [LinkedIn](https://www.linkedin.com/in/yarne-ramakers/) · [Contact](https://yarne.me/contact)
 
### Highlights
 
- **Security research.** Found and reported [CVE-2026-124906](https://www.cve.org/CVERecord?id=CVE-2026-124906), a heap use-after-free in Firefox's WebRender IPC layer reachable from web content ([MFSA 2026-125](https://www.mozilla.org/security/advisories/mfsa2026-125/), fixed in Firefox 160 / ESR 153.7). [Write-up →](https://yarne.me/blog/firefox-uaf)
- **Rust compiler.** Fixed a misleading diagnostic in rustc's pattern checking: constants of non-structural types (e.g. `TypeId`) used in patterns now report the correct error instead of a pointer error ([rust-lang/rust#166839](https://github.com/rust-lang/rust/pull/166839), fixes [#166630](https://github.com/rust-lang/rust/issues/166630)).
- **Vig** *(in development, source to be released)*. A pure functional language in which types are sets, with refinement checking discharged to Z3. Includes inductive lemma proving and termination checking; implemented as a ~15k-line nanopass compiler in Rust. [Design notes →](https://yarne.me/blog/vig-revisited)
 
### Selected projects
 
| Project | Description | Stack |
|---|---|---|
| [hart](https://github.com/Vigintillionn/hart) | Desktop IDE and time-travel debugger for RV32IM assembly, backed by a RISC-V emulator that uses GADTs to rule out invalid machine states at compile time. | Haskell, Tauri, Svelte |
| [nodrama](https://github.com/Vigintillionn/nodrama) | Compiler from DRAMA, the decimal teaching assembly used at KU Leuven, to native RV64IM Linux executables, emulating its 10-digit ten's-complement machine on RISC-V. | OCaml, C, RISC-V |
| [niri-sidebar](https://github.com/Vigintillionn/niri-sidebar) | Sidebar window manager for the Niri Wayland compositor; earned 100+ stars in its first week. | Rust |
| [lambda-repl](https://github.com/Vigintillionn/lambda-repl) | Untyped λ-calculus interpreter with hand-written monadic parser combinators and small-step semantics. | Haskell |
| [Tabiya](https://tabiyachess.app) | Web app for building, sharing and drilling chess opening repertoires as interactive trees, with in-browser Stockfish analysis. *(closed source)* | SvelteKit, Rust |
 
### Writing
 
- [How a Haskell slide deck found a use-after-free in Firefox](https://yarne.me/blog/firefox-uaf)
- [Vig revisited: SMT-verified set types](https://yarne.me/blog/vig-revisited)
- [Building a bulletproof emulator in Haskell with GADTs](https://yarne.me/blog/gadts)
- [Rust Quirks 1: From lifetimes to ghosts](https://yarne.me/blog/ghostcells)
- [Stop using regex, build parsers instead](https://yarne.me/blog/parsers)
 
### Tools
 
Rust · Haskell · OCaml · C · LLVM · RISC-V · Linux
