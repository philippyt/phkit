---
name: harden-repo
description: Audit a repository's guardrails and verification loop for reliable agent work ("harden this repo", "garden this codebase"). Inspects dead patterns, deterministic boundaries, static analysis, and runtime verification gaps before scaling automation.
---

# harden-repo

audit a codebase against the verification ladder (determinism before prose) and return concrete, prioritized improvements.

## audit order

read the repo structure, build/lint/type config, CI, and test suite first. do not recommend tools the stack cannot support or heavy methods (formal proofs, fuzzers) unless the state complexity warrants them.

### 1. codebase gardening (weeds agents will copy)
- locate dead code, unused exports, deprecated APIs, and comment-justified workarounds.
- check for high-nuance footguns that agents repeatedly misuse and could be banned or wrapped behind a narrow internal API.

### 2. deterministic boundaries (static analysis and hooks)
- check whether strict type checking, linting, and formatting are configured and enforced in CI.
- identify architectural boundaries (e.g. client/server, domain/infra, layer imports) that rely on convention instead of import-boundary or lint rules.
- identify git or workflow rules currently in `AGENTS.md` prose that would be safer as `PreToolUse` hooks or CI checks.

### 3. verification strength (tests and runtime)
- check test speed and signal: are critical paths covered by integration/end-to-end or property-based tests, or only brittle mocks?
- check whether an agent can run and inspect the app directly (reusable CLI/test driver, clear commands in `AGENTS.md`, feature map for UI/API surfaces).
- check whether non-deterministic components (prompts, tool descriptions, routing) have a small labeled eval set.

### 4. prose hygiene (`AGENTS.md` / rules)
- flag rules in `AGENTS.md` that duplicate what a linter/typechecker can enforce, or that have gone stale relative to the actual code.

## output

return a concise, prioritized action list grouped into:
1. **quick wins (do now)**: dead-code removal, strict flags, missing lint/type/import rules, runnable verification commands.
2. **verification upgrades (next)**: integration/property tests, runtime driver or feature map, evals for LLM/tool surfaces.
3. **prose cleanup**: lines to delete from `AGENTS.md` once enforced deterministically.

do not edit files until the user picks which items to implement, unless they explicitly asked to apply quick wins immediately.
