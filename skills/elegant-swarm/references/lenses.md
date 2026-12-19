# The five lenses

Each lens has: what to look for, the proof required before acting, what to leave alone, and what to do.

---

## 1. Duplicated logic

**Look for**
- Two or more functions/blocks implementing the same rule, parse, validation, mapping, retry, formatting or query, even if variable names differ.
- Copy-pasted blocks that differ only in a literal or a type.
- The same constant, regex, URL, or magic number defined in several places.
- Hand-rolled versions of something the language, stdlib, or an already-installed dependency provides.
- Parallel `if/else` or `switch` ladders that map the same input to the same outputs in different files.

**Proof required**
- Cite every copy as `file:lines`, and state in one sentence the single piece of knowledge they share ("both compute the billing-period start").
- Show they change for the *same reason*. If two blocks would plausibly diverge (different domains that happen to look alike), they are not duplicates.
- Confirm the shared version preserves each caller's edge-case behavior (null handling, ordering, error types, rounding). If it does not, parameterize or leave alone.

**Leave alone**
- Test setup that is repetitive for readability.
- Code duplicated across deployable units that must not share a dependency (separate services, generated clients).
- Two or three similar lines. Wait for the third real use before abstracting.
- Anything where the "shared" version needs a boolean flag that switches half its body.

**Action**
- Within a component: extract and repoint, keeping the extracted function's name honest.
- Across components: report as a cross-component task with the proposed home. Do not edit.

---

## 2. Poorly named methods (and functions, types, variables that carry meaning)

**Look for**
- Names that lie: `getUser` that also creates one, `validate` that mutates, `isReady` that performs I/O, `list` that returns a map.
- Vague verbs with no object: `process`, `handle`, `doIt`, `run`, `execute`, `manage`, `helper`, `util`, `data`, `info`, `tmp`, `stuff`.
- Names that describe *how* instead of *what*: `loopThroughUsersAndFilter`.
- Inconsistent vocabulary for one concept (`fetch`/`get`/`load`/`retrieve` for the same kind of operation; `user`/`account`/`member` for one entity).
- Misleading booleans (`flag`, `status`, negations like `notDisabled`).
- Abbreviations that cost the reader (`usrMgr`, `calcAmt`) when the codebase otherwise spells words out.
- Typos in identifiers.

**Proof required**
- State the defect in the old name in one sentence, and propose a replacement you can justify in one sentence.
- List every reference to the symbol (definition, callers, tests, docs, string references, config, serialized forms). The rename is only valid if all are updated in the same change.
- Check it is not part of the protected surface: exported API, route, event name, CLI flag, DB column, JSON field, reflection or DI key, framework convention (`componentDidMount`, `test_*`, `handle_<event>`, `onX`).

**Leave alone**
- Names dictated by a framework, protocol, interface or external contract.
- Names that are merely not what you would have chosen.
- Short names with tiny scope (`i`, `x`, `err`, `ctx`) that follow the language's idiom.

**Action**
- Rename with the language server/refactoring tool if available, else with a verified, word-bounded search and replace, then compile/typecheck. If a rename leaves any reference you cannot account for, revert it and report.

---

## 3. Comments that are not needed

**Remove**
- Comments that restate the next line (`// increment counter`, `# loop over users`).
- Commented-out code (version control remembers it).
- Stale comments that contradict the code, after you have checked which one is right. If the code is right, delete the comment; if you cannot tell, report it.
- Banner/divider comments, empty section headers, and author/date/changelog trails that git already holds.
- Docstrings that only repeat the signature (`@param name the name`).
- TODO/FIXME with no owner, ticket or actionable content, and ones whose work is demonstrably done.
- Closing-brace comments (`} // end if`).

**Keep**
- *Why* comments: a non-obvious reason, a trade-off, a workaround for a named bug, a performance or correctness invariant, a link to a spec or issue.
- Public API docs that tell a caller something the signature cannot (units, ranges, thread-safety, errors, side effects, examples).
- Legal headers and license notices.
- Linter, formatter and type-checker directives (`eslint-disable`, `# noqa`, `// nolint`, `@ts-expect-error`, `#pragma`), build tags, doc-generation markers, and anything a tool parses.
- TODO/FIXME that carry a ticket id or a concrete, still-valid instruction.
- Comments in tests that explain the scenario's intent.

**Proof required**
- For each deletion, one phrase: "restates code", "dead code", "contradicted by line N", "history".

**Action**
- Delete. When a comment exists only because a name is bad, fix the name (lens 2) and then delete the comment.
- Never reflow or reword surviving comments; that is churn.

---

## 4. Tests that are not needed

A test earns its place if deleting it would let a plausible bug through. Remove only the ones that fail that bar.

**Candidates**
- **Exact duplicates**: same arrangement, same assertion as another test (or a parameterized case covered twice).
- **Tautologies**: asserting a mock returns what it was told to return; asserting a constant equals itself; assertions that cannot fail.
- **No assertions**: tests that only run code and check nothing (unless "does not throw" is the real, stated contract).
- **Tests of dead code**: they go with the code.
- **Implementation-coupled tests**: they assert private call order or internal state, and break on every refactor without ever catching a regression, while a behavioral test already covers the same path.
- **Permanently skipped/disabled** tests with no owner or reason, where the skip has outlived its cause.
- **Tests of third-party/library behavior** the project does not own.
- **Snapshot tests** whose snapshot is a huge blob no one reviews and which a smaller behavioral assertion supersedes.

**Proof required**
- Name the *other* test or mechanism that covers the same behavior (for duplicates and implementation-coupled tests), or show that the code under test no longer exists, or show the assertion is vacuous.
- If coverage tooling exists: remove the test, re-run coverage for the affected files, and confirm line and branch coverage of live code did not drop. If it dropped, restore the test.
- The only test covering a behavior is never removed, however ugly. Report it for rewriting instead.

**Leave alone**
- Regression tests that reference a bug id or incident.
- Contract/integration/e2e tests, even when slow, unless they exactly duplicate another.
- Characterization tests guarding legacy behavior.

**Action**
- Delete the test (and now-unused fixtures/helpers/mocks it alone used). Prefer merging near-duplicates into one parameterized test over deleting both.

---

## 5. Dead code

**Look for**
- Unused functions, methods, classes, constants, types, enum members, parameters, imports, variables, and files.
- Unreachable branches (after `return`/`throw`, conditions that are constant, `if (false)`, flags that are always one value).
- Feature flags and config toggles that are permanently on or off, with the losing branch still present.
- Exported symbols no importer uses, in an application (not a library).
- Dependencies declared in the manifest and imported nowhere.
- Shims for runtimes or versions the project no longer supports.
- Empty or pass-through wrappers, and one-implementation interfaces/abstractions that exist for no consumer.
- Orphaned assets, fixtures, scripts, and docs only referenced by deleted things.

**Proof required** (all of these, as the language allows)
1. A repo-wide search for the symbol's name, case variants and string forms (route names, config keys, event names, template references) finds only its definition (and tests of it).
2. Language tooling agrees: compiler/linter unused warnings, `knip`/`ts-prune`, `vulture`, `deadcode`, `cargo udeps`, `go vet`/`staticcheck`, or equivalent, when installed.
3. It is not exported to outside consumers (library public API, plugin entry points, CLI, serverless handlers, scheduled-job registrations).
4. It is not reached by reflection, DI containers, decorators/annotations, serialization, dynamic `import()`/`require`, `getattr`, naming conventions a framework scans, or build/deploy scripts.
5. After deletion, the build, typecheck and tests pass.

**Leave alone**
- Anything failing one of the five checks. Report it as "suspected dead, needs human decision" with what blocked proof.
- Public API of a library, even if this repo does not call it.
- Code behind a flag whose value is controlled outside the repo.

**Action**
- Delete, then repeat once: removing code often orphans its callees. Stop at a fixed point.
