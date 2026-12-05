# Loz V2 Continuation Plan

## Purpose and plan status

This is a continuation plan, not an implementation change. It is grounded in the source and documents present in this checkout. The checkout has no `.git` metadata and contains no distinct V2 design/specification. The alpha baseline is visible; the requested historical evolution and new direction are not. Therefore the first milestone is to establish those sources and a traceable V2 baseline. All later feature work is gated on that input so the project does not silently inherit alpha features or invent a replacement design.

Related reports: [design comparison](LOZ_DESIGN_COMPARISON.md) and [implementation assessment](LOZ_V2_IMPLEMENTATION_ASSESSMENT.md).

## Historical design analysis (available evidence)

The available material presents Loz as an Egyptian-built, compiled-first hybrid language for typed automation and AI agents. Its design emphasizes visible tools, schemas, agent tasks, workflows and LLM calls; Python interoperability; an interpreter for iteration; and LLVM native output. Alpha syntax includes typed functions, constants/mutable bindings, control flow, collections, structs/impl, references, async tasks, and automation declarations. The compiler uses distinct Rust crates for lexer, AST, parser, semantic analysis, optimizer, codegen, runtime and CLI.

The repository's `docs/roadmap.md` labels core/compiler/runtime/automation/package/editor features as completed for alpha and lists online packages, LSP, real async, HTTP/filesystem, permissions and memory cleanup as future alpha roadmap items. Those entries show intended past direction only; they do not establish V2 requirements. With Git history absent, no claims can be made about which design decisions were changed, abandoned, or implemented in a particular commit.

## Previous versus new design

The alpha baseline and the evidence gaps are recorded in [LOZ_DESIGN_COMPARISON.md](LOZ_DESIGN_COMPARISON.md). All ten requested categories are currently unresolved as a V2 comparison because no V2 design was discoverable in the checkout. No removals, replacements, improvements, or new features are asserted. The next design owner action is to restore/provide the intended V2 spec and Git history (or an export of relevant commits/branches and deleted documents). Once available, record a requirement ID for every V2 rule and classify each alpha behavior as retained, improved, replaced, removed, new, or unresolved.

## New design technical assessment

No V2-specific grammar, spec, architecture diagram, proposal, changed example set, or new design source file was present in the enumerated project tree. Thus the technical assessment is deliberately limited to the alpha implementation and likely impact surfaces. Existing architecture offers reusable compiler stages, source spans/diagnostics, an interpreter, LLVM generation, a runtime ABI, project CLI, examples and editor metadata. The principal risks visible today are documentation/source drift, uncertain interpreter/native parity, runtime memory ownership, and the alpha mismatch between sequential async syntax and a scheduler. These become V2 risks only if their areas are retained or changed by the forthcoming design.

## Continuation principles

1. Treat the recovered V2 design as the source of truth once the owner identifies it.
2. Keep alpha behavior as historical context and regression material until each feature receives an explicit disposition.
3. Preserve stage boundaries and correct reusable implementation; refactor only when a traced V2 requirement needs it.
4. Turn design rules into a single versioned specification and link implementation/tests/examples to those rules.
5. Require interpreter/native parity only where the V2 design specifies both execution paths.
6. Do not start advanced runtime, agent, async, package, or tooling work ahead of its specified foundations.

## Sequential implementation milestones

### Milestone 0 — Recover evidence and establish the V2 baseline (immediate next milestone)

**Objective:** Make the actual V2 direction and historical record available and auditable.

**Design requirements:** Identify the authoritative V2 spec and its status; identify repository history/branches and relevant design artifacts; do not infer missing language rules.

**Reuse:** Current inventory and discrepancy findings in this document and the two companion reports.

**Required work:** Restore a Git checkout with `.git`, or provide commit/branch/log and deleted-file evidence; locate/provide the V2 proposal; identify canonical alpha docs; collect current unstaged/untracked status in the original repository; build a requirement-to-evidence table with links, dates/commit IDs, and confidence; list unresolved design questions for the owner.

**Dependencies:** None.

**Tests:** No code tests. Verify document paths, source references, and history provenance.

**Acceptance criteria:** A reader can identify historical decisions from commits and distinguish them from the V2 source of truth; every V2 requirement has a stable ID/source; unknowns are explicit.

**Risks:** The supplied checkout may be a source export missing commits or untracked design files. An old design document may not be authoritative.

**Definition of Done:** Historical evidence and V2 design source are available and the owner confirms which is authoritative. If the source remains unavailable, pause feature milestones and request it.

### Milestone 1 — Publish the V2 language and compatibility specification

**Objective:** Convert the user's design into a precise, testable contract before compiler changes.

**Design requirements:** Preserve the owner's intent; define syntax, types, memory, functions/abstractions, runtime, standard library, tooling and AI scope; explicitly classify alpha features and migration behavior.

**Reuse:** Existing `docs/language-reference.md`, `docs/vision.md`, examples and docs only as source material; lexer/parser behavior as the alpha comparison baseline.

**Required work:** Produce canonical grammar/spec sections; decision log for ambiguities; alpha-to-V2 feature matrix; error/diagnostic expectations; execution/backend support matrix; examples for each accepted core rule; deprecation/removal and compatibility policy.

**Dependencies:** Milestone 0.

**Tests:** Specification review checklist; example parse/type expectations expressed as fixtures (not implementation tests yet).

**Acceptance criteria:** No rule relies on implied alpha behavior; open questions are either answered by owner or explicitly deferred with affected scope blocked.

**Risks:** Documentation and code expose behavior that may differ from remembered historical intent; accidental expansion beyond the new design.

**Definition of Done:** Owner-approved canonical V2 contract and complete disposition of existing alpha features.

### Milestone 2 — Architecture and migration design

**Objective:** Map each accepted rule to the smallest viable set of existing components and migration tasks.

**Design requirements:** Trace each spec requirement into frontend, semantic, execution, runtime and tooling surfaces; preserve reusable code where compatible.

**Reuse:** Rust crate boundaries, AST/source spans, analyzer pass structure, interpreter, LLVM backend, C ABI runtime, CLI and extension.

**Required work:** Create requirement-to-component dependency graph; audit interpreter/LLVM parity and runtime ownership; define intermediate representations or AST changes only when necessary; decide golden compatibility/migration fixtures; identify external tool/platform constraints.

**Dependencies:** Milestone 1.

**Tests:** Architecture review and traceability audit; no implementation tests.

**Acceptance criteria:** Every planned code task points to a V2 rule; every impacted alpha feature has a disposition; no unexplained rewrite is proposed.

**Risks:** Underestimated shared semantics between CLI imports, analyzer, interpreter, LLVM and runtime; hidden ABI assumptions.

**Definition of Done:** Ordered implementation backlog with component ownership, dependency edges, measurable acceptance, and explicit out-of-scope list.

### Milestone 3 — Implement the V2 core frontend

**Objective:** Implement only the V2 grammar and core AST/type representation accepted in Milestone 1.

**Design requirements:** Canonical grammar and diagnostics; explicit treatment for retained/removed syntax and compatibility policy.

**Reuse:** Lexer, parser, `Span`, `Diagnostic`, existing AST forms where their semantics match.

**Required work:** Update tokens/lexer; parser and recovery as specified; AST/type nodes; canonical syntax documentation; grammar tests and parser fixtures; update examples and VS Code TextMate/snippets.

**Dependencies:** Milestones 1–2.

**Tests:** Token tests, parser success/error fixtures, diagnostic span assertions, syntax extension checks.

**Acceptance criteria:** All accepted grammar examples parse to expected AST; rejected/removed forms produce specified errors; docs/editor grammar match.

**Risks:** Syntax changes can invalidate many examples and can cause editor/compiler divergence.

**Definition of Done:** Frozen frontend behavior for the V2 core, traceable to the spec and covered by fixtures.

### Milestone 4 — Implement V2 semantic and type rules

**Objective:** Enforce V2 declarations, scopes, types, mutability, effects, memory and function rules.

**Design requirements:** Only rules in the approved type/semantic specification; no inferred ownership or coercion decisions.

**Reuse:** `SemanticAnalyzer`, scoped symbol table, declaration collection and diagnostics where sound.

**Required work:** Update symbol/type representation; resolve names/import visibility; type-check expressions and calls; enforce memory/borrow/effect constraints if specified; produce stable diagnostics; resolve documented alias discrepancies as per approved rules.

**Dependencies:** Milestone 3.

**Tests:** Positive/negative semantic cases per rule, scope tests, type mismatch and mutability/ownership diagnostics, regression cases for retained alpha features.

**Acceptance criteria:** Well-typed accepted examples pass; invalid cases fail at the required span; each rule maps to a spec ID.

**Risks:** Current analyzer aggregates many language concepts and may require decomposition for changed rules; avoid premature redesign.

**Definition of Done:** Semantic contract is stable and frontend plus analyzer are authoritative for V2 validity.

### Milestone 5 — Core execution and runtime conformance

**Objective:** Implement runtime semantics for accepted V2 core constructs and preserve only the execution modes V2 promises.

**Design requirements:** Define observable behavior, error semantics, memory/resource lifetime, and backend support for each construct.

**Reuse:** Interpreter environments/runtime values; LLVM generator; Rust runtime functions and existing ABI where compatible.

**Required work:** Update interpreter; update LLVM lowering and runtime ABI; implement ownership cleanup/error paths if required; compare backend behavior; restrict unsupported features with explicit diagnostics rather than silent miscompilation.

**Dependencies:** Milestones 2 and 4; specific runtime rules from Milestone 1.

**Tests:** Interpreter conformance; LLVM IR checks; native end-to-end parity where V2 requires native support; resource/error cases; existing core examples disposition.

**Acceptance criteria:** Same specified observable results and errors across required backends; no undocumented backend-only behavior.

**Risks:** LLVM/Clang availability; unsafe FFI and allocation lifetime; hidden divergence in alpha runtime helpers.

**Definition of Done:** Every supported core rule has execution coverage for its required backend(s) and documented limitations.

### Milestone 6 — V2 libraries, integrations and higher-level abstractions

**Objective:** Add only those stdlib, packages, tools, agents, workflows, async or interop features retained by V2.

**Design requirements:** Feature-specific contracts, permissions/security model where applicable, and clear boundary between language constructs and library/runtime APIs.

**Reuse:** Existing JSON/schema/Python/LLM runtime, local package loader, CLI agent/workflow commands and declarations only where approved.

**Required work:** Sequence each retained feature after core semantics; specify configuration/ABI/errors; add feature tests and examples; explicitly mark unselected alpha capabilities as removed/deferred, not silently lost.

**Dependencies:** Milestones 4–5 plus any V2-specific runtime prerequisites.

**Tests:** Isolated integration tests, mock-provider tests, project/package tests, native/interpreter parity where promised, permission/error tests where relevant.

**Acceptance criteria:** Each retained feature implements a named V2 requirement end to end; no feature is pulled solely from the previous roadmap.

**Risks:** External services, Python environment variance, secrets/config handling, broad feature coupling.

**Definition of Done:** Every V2-approved high-level capability has an explicit support statement, test evidence, docs and runnable example.

### Milestone 7 — Tooling, compatibility and release readiness

**Objective:** Make the V2 implementation usable, diagnosable and internally consistent.

**Design requirements:** Final syntax and CLI compatibility policy; target platforms and release guarantees.

**Reuse:** CLI diagnostics, `doctor`, project config, VS Code extension, existing scripts and docs.

**Required work:** Update CLI/help/config and migration tooling as specified; synchronize language reference, examples, snippets/highlighting; update roadmap/limitations; document backend/platform matrix; establish CI and reproducible release workflow.

**Dependencies:** Milestones 3–6.

**Tests:** Workspace formatting/check/test/build; example suite; native suite on supported targets; extension validation; config/package/CLI integration and migration tests.

**Acceptance criteria:** Clean checkout instructions work; docs match observed behavior; supported platforms and limitations are explicit; migration policy is exercised.

**Risks:** Alpha docs conflict; platform-dependent LLVM/linker behavior; compatibility burden.

**Definition of Done:** V2 release candidate is reproducible and acceptance suite passes on the declared target matrix.

## Immediate next milestone

Start **Milestone 0 only**. The current worktree is a source snapshot without Git metadata and has no discoverable V2 design. Restore/provide those sources first. Once that evidence is present, complete the design comparison and compatibility matrix; then proceed to Milestone 1. No implementation milestone is currently unblocked.

## Current architectural change assessment

No architectural change is justified yet because the new requirements are absent. Preserve the current crate layout as the baseline. The confirmed documentation corrections to resolve after the V2 source is known are block-comment support, `Int`/`Float` type representation, native/interpreter feature parity claims, and contradictory roadmap/release status. These are assessment findings, not authorization to alter alpha behavior in this planning task.
