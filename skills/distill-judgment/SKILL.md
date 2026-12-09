---
name: distill-judgment
description: Turn a user correction or recurring review finding into the strongest enforceable check possible (codebase shape, lint/hook, test, or as a last resort a concise rule in AGENTS.md). Use when the user corrects a decision pattern and wants future sessions to prevent it.
---

# distill-judgment

convert a recurring correction into the lowest-layer deterministic check that can enforce it; use prose in `AGENTS.md` only for judgment calls no tool can decide.

## procedure

1. classify the correction:
   - **how-level** (one-off fix to a single step): fix the code only; do not add a rule.
   - **what-level** (choice for the current feature): update the relevant spec or test.
   - **why-level** (recurring pattern, constraint, or taste): walk the escalation ladder below and stop at the **first** layer that can enforce it.

2. escalation ladder (determinism before prose):
   - **layer 1 — codebase shape**: make the wrong pattern unrepresentable or uncopyable via types, API/directory boundaries, or deleting the legacy/anti-pattern from the repo.
   - **layer 2 — static analysis or hook**: add a type check, custom lint rule (with an error message pointing to the root cause), import-boundary rule, or `PreToolUse` hook.
   - **layer 3 — verification or test**: add an integration test, property-based test, golden/contract test, or runtime invariant that fails automatically on regression.
   - **layer 4 — prose (`AGENTS.md`, `rules/`, or `skills/`)**: last resort, only when judgment is genuinely required and no deterministic check applies.

3. if landing in prose (layer 4):
   - extract the underlying constraint and its *because* so downstream decisions generalize cleanly.
   - refine or replace an existing overlapping line instead of appending duplicates; keep each rule to 1-2 factual sentences.
   - never record conversation history, incident stories, or task logs in `AGENTS.md`.
   - if the rule or skill is high-stakes, note a small eval case to verify it actually improves agent outcomes.
   - place at the narrowest scope: repo-specific -> project `AGENTS.md`, domain/language -> `phkit/rules/<domain>.md`, universal -> global `AGENTS.md`.
