# Loz Design Comparison: Alpha Baseline and V2 Evidence

## Scope and evidence limits

This comparison uses the files present in the supplied checkout as its evidence. The checkout has no `.git` directory, so commit history, historical branches, deleted files, and change authorship could not be inspected. The current file tree also contains no distinct V2 specification, proposal, grammar, architecture note, or V2 example set. Consequently, “new design” cannot yet be compared as a known design. This document records the alpha baseline and marks V2-dependent judgments unresolved rather than inventing requirements.

Evidence read includes `README.md`, `RELEASE_NOTES.md`, `docs/vision.md`, language syntax/reference, compiler/runtime/tooling docs, roadmap and limitations, Rust crate sources, examples, runtime bridge, and VS Code extension files. The source tree has a Rust workspace organized into lexer, AST, parser, semantic, optimizer, codegen, runtime, and CLI crates.

## Comparison matrix

| Area | Previous/current alpha design | V2 status / classification | Implementation implications |
| --- | --- | --- | --- |
| Language philosophy | Egyptian-built, compiled-first, hybrid interpreted/native, typed automation language; explicit tools, schemas, agents, workflows and LLM calls are a differentiator. | Unresolved: no V2 statement of purpose was found. | Keep the alpha identity as historical context, not assumed V2 requirement. Confirm intended audience and whether automation is still central before shaping APIs. |
| Syntax and grammar | C/Rust-like braces; `func`, `const`/`mut`, type annotations, explicit return types; declarations for `tool`, `agent`, `workflow`, `schema`, `struct`, `impl`, `async task`; comments in code only guarantee `//` although reference docs show `/* */`. | Retained only if V2 specification says so; otherwise unresolved. | `loz_lexer` and `loz_parser` implement concrete syntax, but docs disagree on block comments. Freeze a canonical grammar before parser changes and treat old examples as compatibility fixtures until migration policy is decided. |
| Type system | Scalar integer/float/bool/text/json/void types; arrays, maps, sets, named structs, references; semantic checker tracks symbols and types. `Int`/`Float` aliases appear in docs/lexer but AST `TypeName` has no `Int` or `Float` variant. | Unresolved; no V2 type rules found. | Any change affects AST, parser, semantic typing, interpreter values, optimizer, LLVM type mapping, runtime ABI and docs. Decide aliases, inference, ownership and error behavior centrally. |
| Memory model | References exist as syntax/type forms. Runtime docs mention possible leaks; no documented ownership/borrow/GC contract. | Unresolved. | Avoid building on undocumented pointer/lifetime behavior. First map pointer ownership in interpreter, LLVM and runtime, then specify a model before changing references or collection semantics. |
| Functions and abstractions | Functions, methods, tools, async tasks, agent tasks, and workflows coexist. Tools are ordinary callable declarations with special lowering/CLI relevance. Workflows are sequential zero-argument steps; agents expose tasks. | Unresolved whether these remain first-class or are replaced by general abstractions. | Existing declaration types and semantic registries are reusable if preserved. Consolidation/replacement would impact AST, analyzer, interpreter, LLVM names, CLI discovery and docs. |
| Compiler architecture | Source → lexer → AST/parser → semantic analyzer → optimizer → interpreter or LLVM IR → `llc`/`clang`; package/import resolution largely in CLI. | No V2 architecture diagram found. | Preserve crate boundaries provisionally. New requirements should first be mapped to pass ownership and shared semantics; avoid rewriting the front-end without evidence. |
| Runtime | Rust runtime exposes JSON/schema, Python subprocess bridge, LLM providers and input/text glue; interpreter has runtime values separately. Native runtime has C ABI entry points. | Unresolved. | ABI and interpreter/native parity require explicit tests. Any runtime change must inventory both execution paths and ownership/error conventions. |
| Standard library | Minimal built-ins/namespaces: `io`, `json`, `schema`, `python`, `llm`; external HTTP/filesystem absent in docs. | Unresolved. | Treat roadmap items such as HTTP/filesystem as alpha proposals only, not V2 commitments. Add only APIs named in the recovered V2 design. |
| Developer experience | CLI check/run/llvm-ir/build, project config, local path dependencies, `doctor`, VS Code TextMate grammar/snippets; docs say no LSP/formatter. | Unresolved; no new tooling direction found. | CLI and extension syntax tables can drift from compiler grammar. Plan synchronized tooling work after grammar decisions. |
| AI and tooling capabilities | Agent tasks, tools, workflow steps and `llm.ask`; providers include mock/Ollama/GitHub. Docs explicitly say no planner, memory, autonomous tool selection, parallel workflow or tool-calling loop. | Unresolved whether AI-native direction is retained, narrowed, or replaced. | Do not schedule advanced agent behavior from the old roadmap. Confirm threat model, determinism, permissions and runtime boundaries only if V2 retains these capabilities. |

### Classification summary

- **Retained:** None can be conclusively classified for V2 without a V2 source document. Alpha architecture is reusable candidate engineering, not an established V2 commitment.
- **Improved:** No evidence available to establish an improvement.
- **Replaced:** No evidence available to establish a replacement.
- **Removed:** No evidence available to establish removal.
- **New:** No V2-only feature can be substantiated from this checkout.
- **Unresolved:** All ten requested areas, including compatibility policy, remain unresolved as V2 requirements.

This conservative result is intentional: repository presence proves what the alpha implementation does, not what the user intends for V2.

## Material documentation/source discrepancies

1. `docs/language-reference.md` documents block comments, but the lexer only branches for `//`; `/*` is tokenized as slash then unexpected `*`.
2. Docs list `Int` and `Float` built-ins; lexer recognizes them, while `loz_ast::TypeName` lacks those variants. Semantic/parser mapping must be checked before calling them supported. The optimizer docs and numerous tests use `Int`, making this a real internal consistency question.
3. `docs/language-reference.md` says `Map`/`Set`, references, methods, casts and `for` loops are supported; AST has matching structures, but documentation does not establish backend parity. Existing codegen tests explicitly cover selected behavior, not every feature/backend combination.
4. README and architecture material claim broad runtime lowering; native examples script covers only six basic core examples. This is not evidence of full native parity for Python/LLM, async, collections or package imports.
5. Roadmap marks GitHub Actions as remaining before alpha packaging, while project structure and release notes describe GitHub Actions as configured. The checkout has `.github` files, but their contents should be reviewed as part of a clean baseline.
6. `docs/language-syntax.md` says it documents currently working syntax and only line comments, while the broader reference claims a larger syntax surface. One specification should become authoritative.

## Required next comparison input

To replace unresolved entries with a trustworthy classification, establish the intended V2 source set (for example, a design document, issue/branch export, or pasted proposal) and identify the Git repository/history. Then map each V2 rule to the alpha baseline above. Until then, no syntax or feature should be removed, preserved as a V2 guarantee, or added by assumption.
