# Loz V2 Implementation Assessment

## Executive assessment

The available checkout contains a substantial alpha implementation, but it does not contain an identifiable V2 design and has no `.git` metadata. This prevents evidence-based decisions about which alpha behavior V2 retains, replaces, removes, or adds. The code assessment below identifies reusable components and likely change surfaces without prescribing a language design. Do not begin feature implementation until the V2 design and repository history are supplied or restored.

## Current implementation inventory

| Area | Evidence in source | Assessment |
| --- | --- | --- |
| Workspace | `Cargo.toml` declares eight Rust crates: CLI, lexer, AST, parser, semantic, optimizer, codegen, runtime. | Clear stage boundaries are a strength. `loz_codegen` contains both interpreter and LLVM paths; avoid splitting/replacing without demonstrated need. |
| Lexer/parser/AST | Token enum and hand-written recursive-descent parser; AST models functions, async tasks, tools, agents, workflows, schemas, structs/impl, loops, references and collections. Spans/diagnostics are shared in AST. | Strong basis for syntax iteration. Grammar is not an independent machine-readable spec, and docs conflict on comments/types. Every syntax change must update compiler, examples, extension, and docs together. |
| Semantic analysis | Central analyzer maintains symbols and registries for functions, modules, async tasks, tools, agents/tasks, workflows, methods, structs and schemas; checks control flow and expression typing. | Reusable for present language. If V2 changes modules, type rules, effects, ownership, declarations or errors, expect meaningful refactoring here, not just token additions. |
| Optimizer | Separate optimizer crate; docs describe constant folding, propagation and dead-branch cleanup. | Reusable only after semantic invariants and side-effect rules are stable. Run parity checks before relying on optimized interpreter/native execution. |
| Interpreter | Runtime values/environment/interpreter are separately organized under `loz_codegen::interpreter`. | Useful as a semantic reference and rapid execution path. Compare its behavior against LLVM for every V2-supported construct. |
| LLVM path | `loz_codegen::llvm` generates LLVM IR; CLI drives `llc` and `clang`. LLVM tests assert generated snippets for many constructs. | Existing implementation is an engineering asset, but current tests are not proof that all documented features work natively or that runtime ownership is safe. Backend work should follow stabilized AST/types/runtime ABI. |
| Runtime | Rust `loz_runtime` exports C ABI functions, including JSON operations; Python bridge exists at `runtime/python_bridge.py`; runtime dependencies include JSON/provider-related support. | Reuse available APIs behind explicit contracts. Pointer lifetime, allocation/free discipline, error signaling and interpreter/native parity need a focused audit before V2 broadens runtime use. |
| CLI/project loading | Large `crates/loz_cli/src/main.rs` handles CLI, config/project resolution, packages/imports, diagnostics and native build orchestration. | Current functionality is reusable. Its concentration of concerns is a likely extraction seam if V2 adds substantial package/module behavior, but refactor only against concrete requirements. |
| Editor | VS Code extension has TextMate grammar, language configuration, snippets and extension JS. | Syntax metadata can be updated cheaply after grammar is stable; no evidence of semantic editor support. |
| Examples/docs | Examples cover basics, async tasks, agents, JSON/schema, LLM providers, Python and local packages. Docs describe more than the native example script validates. | Retain as migration and regression corpus; classify each example only after V2 feature policy is known. |

## Alignment against V2

**Not determinable:** Since no new design was found, no component can be labeled compatible or conflicting with V2. Current functionality is aligned with the documented alpha vision only. A compatibility matrix must be completed once authoritative V2 requirements are available.

### Reuse candidates

- Source spans and diagnostic rendering in `loz_ast`.
- Explicit lexer/parser/AST separation.
- A separately testable semantic pass.
- Interpreter and LLVM execution paths.
- Optimizer as an optional pass.
- Existing CLI, project config, package examples, VS Code extension and runtime integrations where V2 retains them.

### Likely modification/refactor points (conditional)

- `loz_ast`: any new declarations, expressions, type representation, effects, ownership metadata or source-level constructs.
- `loz_lexer` and `loz_parser`: any grammar changes; synchronize syntax configuration and snippets.
- `loz_semantic`: any changed scope, module, type, function, effect, mutability, async or memory rules.
- `loz_codegen::interpreter` and `loz_codegen::llvm`: semantics and backend parity for each accepted construct.
- `loz_runtime` and `runtime/python_bridge.py`: runtime surface, ABI, errors and resource ownership.
- `loz_cli`: entrypoint/config/import/package behavior and commands.
- `docs/`, `examples/`, `scripts/`, and `vscode-loz/`: user-visible behavior and regression fixtures.

## Conflict and test risk register

1. **Unknown V2 specification:** highest risk; feature planning beyond repository inventory would be invention.
2. **Specification drift:** block-comment mismatch; `Int`/`Float` representation mismatch; differing syntax guide/reference scope.
3. **Backend divergence:** interpreter and LLVM both exist; broad docs may imply parity not proven by basic native script.
4. **Memory ownership:** runtime docs acknowledge potential leaks; raw pointers/C strings and native generated code cross ABI boundaries.
5. **Async semantics:** alpha `async task`/`await` executes sequentially. A true scheduler would change runtime and function representation substantially and is merely a previous roadmap proposal.
6. **Automation semantics:** workflow execution currently documents sequential zero-argument steps with no branching, chaining, retries or parallelism; agent support lacks planner/memory/autonomous tool selection.
7. **Test evolution:** parser/semantic/interpreter/codegen tests encode alpha behavior. Do not delete them on sight: mark retained, migrated, or obsolete against explicit V2 decisions.

## Required architecture decisions before implementation

These are inputs to solicit from the design owner, not decisions for this plan to make:

- Which document/commit is authoritative V2, and what is its version/status?
- Which alpha syntax/constructs remain supported, and what is the migration/deprecation policy?
- What are V2's type, mutability, reference, ownership and runtime error rules?
- Are interpreter and native output both required for every core construct? Which is normative?
- Which agent/tool/workflow/LLM/Python capabilities remain language-level, library-level, or out of scope?
- Is async still desired; if so, what observable concurrency model is specified?
- What targets/platforms and ABI are required?
- What compiler diagnostics, formatter/LSP/editor support are in V2 scope?

## Validation approach for future milestones

Do not run or add tests as part of this assessment. When implementation is authorized, use existing crate tests and examples as the baseline, then add narrowly scoped tests derived from accepted V2 rules. For each core construct require lexer/parser/semantic coverage, interpreter behavior, LLVM IR/native behavior if applicable, diagnostics, and editor/doc synchronization. Keep a feature parity table keyed by language rule. Gate tests on external LLVM/Python/provider availability only where the integration contract requires it.
