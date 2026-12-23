---
name: elegant-swarm
description: Swarm every component of a codebase with parallel subagents to remove duplicated logic, rename poorly named methods and variables, strip unneeded comments, delete unneeded tests and dead code, and cut AI slop, without changing behavior, delivered as small commits a human can review. Use when the user says "elegant swarm", "clean up the codebase", "clean up the AI slop", "sweep the repo", "remove dead code and duplication everywhere", "fix the bad variable names", "tidy this whole project", or wants a cleanup of a repo, a folder, or everything since a given commit. Also use for a report-only cleanup audit. For cleaning only the current uncommitted diff, use /simplify instead.
---

# Elegant Swarm

Cleanup by a swarm of subagents, one per component, each judging the code through six lenses:

1. **Duplication**: logic that exists twice and should exist once.
2. **Naming**: methods, functions, types and variables whose names mislead or say nothing.
3. **Comments**: comments that restate the code or have rotted.
4. **Tests**: tests that protect nothing.
5. **Dead code**: code nothing reaches.
6. **AI slop**: needless abstraction, options and ceremony; hidden failures are reported, not changed.

There are two goals, and the second matters as much as the first:

- A smaller, clearer codebase with **identical behavior**. Every change must be provable by the test suite, the compiler, or a search you can show. A cleanup that might change behavior is a *finding to report*, not an edit to make.
- A result **a person can review**. Replacing a mess with one enormous diff only moves the problem.

Read `references/lenses.md` before starting. It holds the exact criteria and risk levels for each lens. Read `references/agent-prompts.md` when you reach Phase 2.

## Scope and mode

Take these from the user's words; do not ask if they are clear.

| Scope | Covers |
|---|---|
| `full` (default) | the whole repo |
| `path <dir>` | one folder |
| `since <ref>` | functions, types, tests and comments added or changed since the ref: `git diff --name-only $(git merge-base <ref> HEAD)`. Older code in the same files is off limits, except where a duplicate or a rename has to reach it |

Whatever the scope, searches that prove something is unused or duplicated always cover the whole repo.

**Report-only** works with any scope: run Phases 0 to 3, give the findings, and stop. It creates no branch and edits nothing. Use it when the user asks for an audit, or asks what could be cleaned up.

## Operating rules

- **Behavior is frozen.** No bug fixes, features, dependency upgrades or formatting sweeps hidden inside this work. If you spot a bug, list it in the report and leave it alone.
- **Evidence before deletion.** Dead code, unused tests and duplicates each need a stated proof (see the lens file). "Looks unused" is not proof.
- **Public surface is protected.** Exported symbols of a library, HTTP routes, CLI flags, config keys, serialized field names, DB columns, and anything reachable by reflection, DI, decorators, string lookup or framework convention are not dead, and not renameable without updating every consumer. When in doubt, report it.
- **One agent owns one file.** Files no component owns (`package.json`, lockfiles, root config, CI) belong to you. Cross-component work is done by you, serially, after the swarm.
- **One commit, one idea.** Each commit covers one lens in one component and passes the checks.
- **Green before, green after.** Never start on a red baseline, and never finish on one.

## Phase 0: Preflight

1. Confirm the scope and mode.
2. Check version control. For an apply run in a git repo, require a clean working tree (or ask the user to stash or commit), note the starting commit as `BASE`, and create the branch `elegant-swarm/<date>/integration`. If it is not a git repo, say there is no undo and offer report-only; apply only if the user accepts that.
3. Detect the toolchain: languages, dependency setup, build, lint/typecheck and test commands. Look at `package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI config, `CLAUDE.md`/`AGENTS.md`/`CONTRIBUTING`. Write the commands down as `SETUP`, `BUILD`, `CHECK`, `TEST`.
4. Run them. Record the baseline: pass/fail counts, and coverage if a coverage command exists. If the baseline is red, stop an apply run and tell the user; a report-only run may continue with that noted. Re-run any failing test once: if it passes the second time it is flaky, so record it and don't count it as evidence either way.
5. Run repo-wide tools once, here, and share the output with the scanners: an unused-code tool and a clone detector (`jscpd` or similar). Use what is installed; ask before downloading anything.

## Phase 1: Map the components

A *component* is a unit of code with its own purpose and mostly its own files: a workspace package, a service, a top-level source directory, a module/crate, a feature folder. Split anything over ~60 source files; merge anything under ~3. Small repos usually give 4 to 15 components.

If a `full` run gives more than 15, rank components by how often their files changed recently (`git log --since`) and by size, propose the top 15 as the first pass, and name what is left for later.

Produce a table: `component | paths | source files | test files | languages | tested?`. Every source and test file in scope belongs to exactly one component. Put shared utilities (`common`, `lib`) in their own component, since they are where duplicates get consolidated. Give each test file to the component that owns the code it tests. Exclude generated code, vendored dependencies, lockfiles, build output and migrations; name the exclusions in the report.

**Mark thinly tested components**: no tests, or tests that miss most of the code. A green run proves little there, so only these edits are allowed: comments, dead code proven by compiler or linter, and local variable renames the compiler or typechecker verifies. Report everything else.

## Phase 2: Scan (read-only swarm)

Spawn **one subagent per component, all in a single message so they run in parallel**, in waves of 12 if there are more. Use the scan prompt from `references/agent-prompts.md`, filled in completely.

Scan agents never edit. They return findings (`id | lens | file:lines | action | proof | risk`) and a short **inventory** of what their component's functions do. The inventory matters: when two components each hold one copy of the same logic, neither scanner can see a duplicate, but two matching inventory lines show it.

## Phase 3: Consolidate

Merge the findings yourself. This is the step the swarm cannot do for itself:

1. **Cross-component duplication.** Compare the inventories and the clone detector output for the same logic in different components. Read both copies before believing a match. Decide the single home (usually the shared component), and record it as a *cross-component task* for you.
2. **Rename ripple.** Expand each rename into the full list of files that change. If that list crosses a component boundary, make it a cross-component task. Local variable renames never ripple; parameters and fields can.
3. **Test/dead-code interlock.** Attach dead code's tests to the finding that deletes the code, so both go in one commit.
4. **Overlaps.** If several findings touch the same lines, keep the one that removes the most: don't rename a variable in a function you are deleting or merging away.
5. **Reject weak findings.** Drop anything without proof or speculative. Move high-risk items, protected surface and behavior-changing slop to "Needs human decision".

Output the plan: approved edits per component, cross-component tasks, needs-decision list, and an estimate of commits and changed lines. Show the user a short summary with counts per lens and anything surprising.

**Then stop and wait for approval**, unless the user already said to proceed without asking. In report-only mode, this is the end: give the findings, ranked by how much they would help.

## Phase 4: Apply

**Isolate the agents.** Parallel agents in one working tree see each other's half-finished edits, and revert good work because of them. Give each its own worktree, placed outside the repo:

```bash
git worktree add -b elegant-swarm/<date>/<component> <dir outside the repo>/<component> elegant-swarm/<date>/integration
```

Run `SETUP` in each worktree, since installed dependencies and untracked files such as `.env` do not come along. Then confirm `CHECK` and the component's tests pass there before any edit. If a worktree can't be made to work, or the tests share a database or port, run the apply agents **one at a time** on the integration branch instead.

1. **Swarm apply.** Spawn one apply agent per component using the apply prompt. Each edits only its own files, and commits each group once it is green.
2. **Order inside a component**: dead code with its tests, comments, slop, duplicates, renames, then remaining tests.
3. **Collect.** Cherry-pick each component's commits onto the integration branch, one component at a time, running `CHECK` after each. Ownership rules mean there should be no conflicts; a conflict means an agent left its files, so inspect it rather than forcing it.
4. **Cross-component tasks.** Do these yourself on the integration branch, one at a time and one commit each: extract the shared helper, repoint callers, rename across boundaries, remove unused dependencies. Run `CHECK` and `TEST` before each commit.
5. **Tidy up.** Once their commits are collected, remove the worktrees and component branches you created, and no others.

**Commit size.** Aim for at most ~300 changed lines. Split larger ones by file or symbol. Whole-file deletions and one rename repeated across many files may go over; say so in the message. Keep renames in commits of their own, never mixed with logic changes.

**Commit message.** Use the repo's convention, or `refactor(<component>): remove dead code`. The body gives the proof in a line or two.

Not in a git repo: no worktrees or commits. Run agents one at a time, and have each keep a copy of the files outside the project before every group so it can restore them.

## Phase 5: Verify

1. Run `BUILD`, `CHECK`, `TEST` for the whole repo. Compare to the baseline: same tests passing, none newly failing. Tests removed must account for the drop in the count and nothing else.
2. If coverage was recorded, re-run it. Coverage of *live code* must not fall. A drop caused only by deleted dead code is fine; say so.
3. If anything is red, find the commit with `git bisect` between `BASE` and the branch tip. Revert it and move the finding to the needs-decision list. Never "fix forward" with a behavior change.
4. Spot-check the riskiest three edits by hand, such as a deleted symbol, a merged duplicate and a rename.

## Phase 6: Report

Give the user a short report that works as a **review guide**:

- **Result**: net lines removed, files touched, tests removed, and baseline vs. final build, check, tests and coverage.
- **Read closely**: commits that needed judgment (merged duplicates, inlined abstractions, removed tests, medium-risk deletions), each with what to check and the proof.
- **Skim**: mechanical commits (comments, compiler-proven dead code, local renames), grouped with counts.
- **Needs human decision**: findings you did not apply, each with the reason. Put hidden failures first.
- **Bugs noticed but left alone.**
- **Not covered**: exclusions, thinly tested components, and components left for a later pass.

If the branch is over ~1,000 changed lines, suggest how to split it into separate pull requests, for example mechanical commits first, then one per component. Do not open a PR or push unless asked.

## Failure modes to avoid

- Deleting something that is only used via reflection, a string key, a template, a config file, or another repo.
- "Deduplicating" two blocks that look alike but change for different reasons. Duplication of *knowledge* is the target, not coincidental similarity. Three similar lines beat a premature abstraction.
- Renaming to taste. A rename needs a concrete defect in the old name, and a new name you can defend in a sentence. This matters most for variables, where taste can fill a diff with noise.
- Renaming a variable whose name is also data: an object key, a named argument, a serialized field.
- "Simplifying" an error path. Removing a `catch` or a fallback changes behavior, however ugly it is.
- Deleting a test because it is ugly. Only delete tests that fail the criteria in the lens file.
- Handing over a branch too big to review. If it can't be reviewed, it isn't finished.
