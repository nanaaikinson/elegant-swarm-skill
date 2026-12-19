---
name: elegant-swarm
description: Swarm every component of a codebase with parallel subagents to find and remove duplicated logic, rename poorly named methods, strip unneeded comments, delete unneeded tests, and delete dead code, without changing behavior. Use when the user says "elegant swarm", "clean up the codebase", "sweep the repo", "remove dead code and duplication everywhere", "tidy this whole project", or wants a codebase-wide cleanup rather than a diff-scoped one. For cleaning only the current diff, use /simplify instead.
---

# Elegant Swarm

Codebase-wide cleanup by a swarm of subagents, one per component, each judging the code through five lenses:

1. **Duplication**: logic that exists twice and should exist once.
2. **Naming**: methods, functions and types whose names mislead or say nothing.
3. **Comments**: comments that restate the code or have rotted.
4. **Tests**: tests that protect nothing.
5. **Dead code**: code nothing reaches.

The goal is a smaller, clearer codebase with **identical behavior**. Every change must be provable by the existing test suite, the compiler, or a grep you can show. A cleanup that might change behavior is a *finding to report*, not an edit to make.

Read `references/lenses.md` before starting. It holds the exact keep/remove criteria for each lens. Read `references/agent-prompts.md` when you reach Phase 2.

## Operating rules

- **Behavior is frozen.** No bug fixes, features, dependency upgrades or formatting sweeps hidden inside this work. If you spot a bug, list it in the report and leave it alone.
- **Evidence before deletion.** Dead code, unused tests and duplicates each need a stated proof (see the lens file). "Looks unused" is not proof.
- **Public surface is protected.** Exported symbols of a library, HTTP routes, CLI flags, config keys, serialized field names, DB columns, and anything reachable by reflection, DI, decorators, string lookup or framework convention are not dead and not renameable without updating every consumer. When in doubt, report it.
- **One agent owns one file.** Two agents never edit the same file. Cross-component work is done by you, serially, after the swarm.
- **Green before, green after.** Never start on a red baseline, and never finish on one.

## Phase 0: Preflight

1. Confirm the target. Default is the repo root; honor a path the user gave.
2. Check version control. If it is a git repo, require a clean working tree (or ask the user to stash/commit) and create a branch `elegant-swarm/<date>`. If it is not a git repo, say so and ask before proceeding; there is no undo.
3. Detect the toolchain: language(s), build, lint/typecheck, and test commands. Look at `package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI config, `CLAUDE.md`/`AGENTS.md`/`CONTRIBUTING`. Write the commands down as `BUILD`, `CHECK`, `TEST`.
4. Run them. Record the baseline: pass/fail counts, and coverage if a coverage command exists. If the baseline is red, stop and tell the user; do not clean on top of failures.

## Phase 1: Map the components

A *component* is a unit of code with its own purpose and mostly its own files: a workspace package, a service, a top-level source directory, a module/crate, a feature folder. Pick the granularity that yields roughly 4 to 15 components; split anything over ~60 source files, merge anything under ~3.

Produce a table: `component | paths | source files | test files | languages`. Every source and test file must belong to exactly one component. Put shared utilities/`common`/`lib` in their own component, since they are where duplicates get consolidated. Exclude generated code, vendored dependencies, lockfiles, build output and migrations; name the exclusions in the report.

Pair each test file with its component by path or import, and give the component that owns the code ownership of its tests too.

## Phase 2: Scan (read-only swarm)

Spawn **one subagent per component, all in a single message so they run in parallel**. Use the scan prompt from `references/agent-prompts.md`, filled in with the component's paths, the toolchain commands, and the sibling component list.

Scan agents are **read-only**. They return structured findings in the format defined in the prompt: `id | lens | file:lines | action | proof | risk`. They may run tests and grep but must not edit.

If there are more than ~12 components, spawn in waves of 12.

## Phase 3: Consolidate

Merge the findings yourself. This is the step the swarm cannot do for itself:

1. **Cross-component duplication.** Compare each agent's duplicate reports and look for the same logic in different components. Decide the single home (usually the shared component), and record it as a *cross-component task* for you, not for an agent.
2. **Rename ripple.** A rename touches every caller. Expand each rename finding into the full list of files that change; if that list crosses a component boundary, make it a cross-component task.
3. **Test/dead-code interlock.** Dead code's tests are also removable; tests for code you are keeping stay. Reconcile so no agent deletes code whose test another agent is keeping, or vice versa.
4. **Reject weak findings.** Drop anything without proof, anything in the protected public surface, anything speculative. Move risky-but-plausible items to the "needs human decision" list.

Output a plan: approved edits per component, cross-component tasks, and the needs-decision list. Show the user a one-paragraph summary of the plan (counts per lens, anything surprising) before applying. If the user already said to proceed without asking, continue.

## Phase 4: Apply

1. **Swarm apply.** Spawn one apply agent per component (parallel, single message) using the apply prompt. Each edits only its component's files, only the approved findings, and runs `CHECK` and the component's tests when done. Agents commit nothing; they return the list of files changed and the test result.
2. **Cross-component tasks.** After the swarm returns, do these yourself, one at a time: extract the shared helper, repoint callers, rename across boundaries. Run `CHECK` and `TEST` after each.
3. **Order of risk inside a component** (agents follow this): dead code, then comments, then duplicates, then renames, then tests. Run the tests between groups so a failure points at one group.

## Phase 5: Verify

1. Run `BUILD`, `CHECK`, `TEST` for the whole repo. Compare to the baseline: same tests passing, none newly failing. Tests removed must account for the drop in the count and nothing else.
2. If coverage was recorded, re-run it. Coverage of *live code* must not fall. A drop caused only by deleted dead code is fine; say so.
3. If anything is red, bisect by group (git makes this cheap: commit per group on the branch, `git bisect` or revert the last group). Revert the offending change and move it to the needs-decision list. Never "fix forward" with a behavior change.
4. Spot-check: pick three of the riskiest edits (a deleted symbol, a merged duplicate, a rename) and re-verify them by hand.

## Phase 6: Report

Commit per lens on the branch if in git (messages like `chore: remove dead code in <component>`). Then give the user a short report:

- Net lines removed, files touched, tests removed vs. before.
- Per lens: count and the two or three most notable changes.
- **Needs human decision**: findings you did not apply, each with the reason.
- **Bugs noticed but left alone.**
- Baseline vs. final: build, check, tests, coverage.

Do not open a PR or push unless asked.

## Failure modes to avoid

- Deleting something that is only used via reflection, a string key, a template, a config file, or another repo.
- "Deduplicating" two blocks that look alike but change for different reasons. Duplication of *knowledge* is the target, not coincidental similarity. Three similar lines beat a premature abstraction.
- Renaming to taste. A rename needs a concrete defect in the old name (it lies, it is a vague verb like `process`/`handle`/`doStuff`, it hides a side effect, it is inconsistent with its siblings), and the new name must be one you can defend in a sentence.
- Deleting a test because it is "ugly". Only delete tests that fail the criteria in the lens file.
- Letting agents touch shared files. If two findings need the same file, one agent gets both or you take them.
