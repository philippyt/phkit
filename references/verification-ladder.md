# verification ladder

techniques for pushing agent reliability from unenforceable prose down into deterministic checks. start from the top layers and only add heavier layers when the failure modes justify the cost.

## 1. codebase shape (make the right thing the easy thing)

- strict type systems, making illegal states unrepresentable, refinement/branded types
- deep modules with clear, narrow boundaries; directory-level separation of incompatible concerns (e.g. server vs. client, main vs. renderer)
- AST codemods for repo-wide migrations instead of fragile find-and-replace
- delete dead code, deprecated APIs, and legacy workarounds so agents do not copy stale patterns

## 2. static analysis (catch errors before anything runs)

- strict type checking (`ty`/`pyright`, `tsc --noEmit`, `rustc`)
- linters and formatters (`ruff`, `biome`/`eslint`, `cargo clippy -- -D warnings`)
- custom lint rules with actionable error messages that direct agents to fix the root cause instead of patching around it
- architecture and import-boundary checks (dependency graph rules banning forbidden cross-layer imports)
- dead-code and unused-export detection (`vulture`/`ruff`, `knip`, `cargo clippy`)

## 3. testing (verify behavior on examples and properties)

- prioritize integration and end-to-end tests over brittle unit tests on internals
- golden / snapshot / expect tests for deterministic outputs and serialized formats
- property-based testing and fuzzing (`hypothesis` in Python, `fast-check` in TS, `proptest` in Rust)
- differential testing (comparing two implementations), contract tests, and model-based testing
- mutation testing to verify whether tests actually catch injected bugs

## 4. formal methods (prove invariants across all inputs)

use selectively for complex stateful protocols, concurrency, or critical algorithms:
- model checking with TLA+ (multi-step/distributed user flows, state machines)
- proof assistants such as Lean or Coq (critical algorithms, layout/virtualization invariants)
- SMT solvers (Z3) and design-by-contract checks

## 5. runtime verification (check what actually runs)

- give agents direct ways to run and inspect the real system (reusable project CLIs, Chrome DevTools Protocol / Playwright, API smoke drivers)
- maintain a concise feature map (user-facing vocabulary -> entrypoints/routes) so agents do not guess where features live
- runtime assertions and invariants, structured tracing/observability, record-and-replay, deterministic simulation testing
- feature flags and canary releases for production changes

## 6. feedback loop (make checks fast and usable by agents)

- hermetic, reproducible builds and sandboxed test environments
- fast local test/lint loops and CI gates
- targeted evals for non-deterministic behavior (prompts, tool routing, skills)

## 7. agent judgment (last resort)

- `AGENTS.md`, `rules/`, `skills/`, and code review strictly for decisions no deterministic tool above can enforce
- treat high-impact rules and skills like code: keep them minimal and verify with evals that they improve outcomes
