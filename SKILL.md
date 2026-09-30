---
name: evidence-first-minimal-change
description: Use for non-trivial coding work, including implementing features, fixing bugs, refactoring, adapting integrations, or responding to code review. Enforces evidence-first implementation, minimal diffs, responsibility boundaries, preservation of existing behavior, and avoidance of speculative code. Do not use for trivial command lookups, pure explanation, or non-code writing tasks.
---

# Evidence-First Minimal Change

## Principle

A good change is not the one that looks most complete. A good change is the smallest change that solves the verified problem without changing unrelated behavior.

Use this skill as a default coding discipline for any non-trivial code change. It is especially important when a task invites defensive imagination: broad fallbacks, generic abstractions, local validation, new tests or docs, path guesses, "style cleanup", or compatibility code that has not been proven necessary.

## Implementation Pattern

For normal implementation work:

1. State the exact behavior the change must deliver.
2. Gather evidence from source code, runtime state, config, API output, logs, schemas, package metadata, or real data before encoding assumptions.
3. Identify the smallest responsible layer that owns the behavior.
4. Make the narrowest change that satisfies the verified requirement.
5. Run the most relevant existing verification.
6. Inspect the final diff and remove unrelated, speculative, or convention-conflicting edits.

## Operating Rules

1. Verify before encoding assumptions.
   Check source code, runtime state, config, API output, logs, schemas, package metadata, or real data before turning a belief into code. If it cannot be verified, either avoid depending on it or state it as an assumption.

2. Solve the known problem, not the imagined family of problems.
   Do not add fallback lists, broad compatibility branches, optional modes, parser layers, naming templates, or "just in case" behavior unless there is evidence that callers or deployed systems need them.

3. Preserve neighboring behavior.
   Do not normalize, lowercase, reorder, rename, refactor, or "make consistent" code paths outside the target change. Existing inconsistency may be a contract or historical compatibility.

4. Keep responsibility in the right layer.
   Before adding validation, limits, retries, permissions, safety checks, or policy logic, identify which layer already owns that responsibility. Do not reimplement another layer locally without an explicit requirement.

5. Prefer product facts over defensive imagination.
   If the real system has one service name, one secret shape, one CLI command, one API response shape, or one config contract, implement that fact. Generalize only after observing real variants.

6. Every diff line must earn its place.
   For each changed line, be able to answer:
   - What requirement needs this?
   - What evidence supports this?
   - What unrelated behavior could this affect?
   - What breaks if this line is removed?

7. Remove review noise aggressively.
   Delete speculative tests, unrelated docs, helper abstractions, temporary compatibility code, broad comments, and "nice to have" checks when they are not required by the target behavior or repo convention.

8. Respect repository conventions.
   Follow the repo's existing layout, ownership boundaries, install model, test pattern, and error handling. Do not introduce a new convention as a side effect of a narrow fix.

9. Verify after shrinking.
   A smaller diff still needs proof. Compile changed files, run existing relevant tests, inspect the final diff against the target branch, and confirm no unrelated files remain.

## Review Response Pattern

When review feedback says the change is too broad, strange, or unnecessary:

1. Restate the exact behavior the change, PR, or MR must deliver.
2. Split the diff into required, speculative, unrelated, and convention-conflicting changes.
3. For each product-specific assumption, gather direct evidence from source or runtime.
4. Remove code that is not required by the verified behavior.
5. Re-run verification and inspect the final diff line by line.

## Red Flags

- "This fallback makes it more robust" without observed variants.
- "I changed this for consistency" outside the requested behavior.
- "It should be installed at this path" without checking runtime or package facts.
- "Let's add local validation too" when another layer owns validation.
- "This test/doc is useful" when the repo has no matching convention or the reviewer did not ask for it.
- "This is harmless" about any line that changes behavior, paths, policy, auth, limits, parsing, or error handling.

## Core Mantra

Check the facts first. Change the least code possible. Make every diff line accountable to the requirement.
