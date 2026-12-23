# The six lenses

Each lens has: what to look for, the proof required before acting, what to leave alone, and what to do.

**Risk levels**, used by every lens:

- **low**: a tool or the scope itself proves it. A comment that restates code; an unused import the compiler flags; a local variable rename inside one function.
- **medium**: the proof rests on a repo-wide search or on tests. An unused internal function; a merged duplicate with tests on each caller; a method renamed across files.
- **high**: part of the proof is missing, or behavior might change. Possible reflection, possible outside consumers, duplicates with different edge cases. High-risk findings are reported for a human, never applied.

---

## 1. Duplicated logic

**Look for**
- Two or more functions/blocks implementing the same rule, parse, validation, mapping, retry, formatting or query, even if variable names differ.
- Copy-pasted blocks that differ only in a literal or a type.
- The same constant, regex, URL, or magic number defined in several places.
- Hand-rolled versions of something the language, stdlib, or an already-installed dependency provides.
- A new helper that repeats one the repo already has. This is common in AI-written code, because the author never looked for the existing one.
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

## 2. Poor names

**Look for: methods, functions and types**
- Names that lie: `getUser` that also creates one, `validate` that mutates, `isReady` that performs I/O.
- Vague verbs with no object: `process`, `handle`, `doIt`, `run`, `execute`, `manage`, `helper`, `util`.
- Names that describe *how* instead of *what*: `loopThroughUsersAndFilter`.

**Look for: variables, parameters, constants and fields**
- Names that lie about the contents: `userList` holding a map, `count` holding an array, `price` holding a price id, a plural for a single item.
- Placeholders that outlive a few lines: `data`, `result`, `res`, `item`, `obj`, `temp`, `val`, `info`, `stuff`.
- Numbered or suffixed copies: `data2`, `userNew`, `finalResult`, `resultFinal`. Name what differs between them.
- One variable reused for different meanings as the function goes on. Splitting it is allowed only when every read clearly belongs to one meaning.
- A missing unit where a mistake is plausible: `timeout` for `timeoutMs`, `size` for `sizeBytes`, `amount` for `amountCents`. Confirm the unit from its use, never by guessing.
- Misleading booleans: `flag`, `status`, `check`, negations like `notDisabled`. Prefer a name that reads as a yes/no question.
- Constants named after their value: `SIXTY` for `MAX_RETRY_SECONDS`.
- Shadowing that makes the reader ask which one is meant.

**Look for: both**
- Inconsistent vocabulary for one concept (`fetch`/`get`/`load`/`retrieve` for the same kind of operation; `user`/`account`/`member` for one entity).
- Abbreviations that cost the reader (`usrMgr`, `calcAmt`) when the codebase otherwise spells words out.
- Typos in identifiers.

**Variable renames that silently change behavior**

Some variable names are also data. Check these before calling a rename safe:
- **Object shorthand and destructuring**: renaming `data` in `{ data }` renames the key. Write `{ data: invoices }` to keep it.
- **Named arguments**: in Python, Kotlin, Swift, C#, Ruby and similar, a parameter name is part of the call. Update every caller, or leave it if callers are outside the repo.
- **Fields and properties**: they may be serialized, mapped to a column, bound in a template or read by reflection. Treat them as protected until shown otherwise.
- **Names read as text**: `locals()`, `eval`, template contexts, string interpolation by name, dependency injection by parameter name, test fixtures matched by parameter name.
- **Capture and shadowing**: the new name must not collide with another name in an enclosing or nested scope.

**Proof required**
- State the defect in the old name in one sentence, and propose a replacement you can justify in one sentence.
- List every reference to the symbol (definition, callers, tests, docs, string references, config, serialized forms). The rename is only valid if all are updated in the same change.
- Check it is not part of the protected surface: exported API, route, event name, CLI flag, DB column, JSON field, reflection or DI key, framework convention (`componentDidMount`, `test_*`, `handle_<event>`, `onX`).

**Leave alone**
- Names dictated by a framework, protocol, interface or external contract.
- Names that are merely not what you would have chosen.
- Short or generic names with tiny scope (`i`, `x`, `err`, `ctx`, a `result` returned two lines later) that follow the language's idiom. The wider the scope, the more a name has to say.
- Domain shorthand the codebase uses consistently.

**Action**
- Variables: fix the ones that would mislead a reader or force them to look elsewhere. Do not rename every imperfect local; each rename is a line someone must review.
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
- For a duplicate or implementation-coupled test, prove the covering test really catches the bug. With the candidate removed, break the behavior it checked (flip a condition, change a returned value), confirm a remaining test fails, then undo the break. If nothing fails, restore the test. The apply agent does this, since scanners cannot edit.
- Coverage is a second check, not proof: a line can stay covered after its last assertion is gone. If coverage of live code drops, restore the test.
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
- Delete the code and the tests that only cover it in the same step. Leaving those tests behind turns the build red.
- Then look again: removing code often orphans its callees. Repeat until nothing new appears, holding each new deletion to the same proof.
- Unused dependencies live in shared manifests, so report them as cross-component tasks.

---

## 6. AI slop

Code that works but carries weight nobody asked for. Judge the code, not who wrote it: never flag something because it "looks AI-written".

**Can be applied when proven behavior-neutral**
- Pass-through wrappers that only forward to another function. Inline them.
- Interfaces, factories, base classes or config objects with one implementation and one user, that no test or framework relies on.
- Options and parameters every caller leaves at the default, or always sets to the same value.
- Checks the type system already rules out, in a language that enforces types at runtime or compiles them soundly. TypeScript types and Python hints are not proof at a boundary: API responses, parsed JSON, `any`, casts.
- Needless ceremony: a variable assigned and returned at once, `else` after `return`, a class with one method and no state.

**Report only, because fixing it changes behavior**
- Swallowed errors: an empty `catch`, or log-and-continue where the caller needs to know.
- Fallbacks that hide failure: returning `[]`, `null` or a default when something broke.
- Retries, caches, timeouts or compatibility paths with no visible requirement.
- Defensive checks whose impossibility you cannot prove.
- Placeholder code presented as finished: stubs, hardcoded sample data, a `TODO` in a live path.

**Proof required**
- Name the simpler form and show that every caller gets the same result, errors included.
- For an abstraction, list its implementations and users from a repo-wide search.

**Leave alone**
- Validation at trust boundaries: user input, network, files, other services.
- Seams used for testing, plugins or dependency injection.
- Patterns the codebase uses consistently. One module out of step is worse than a slightly heavy convention.

**Action**
- Apply the neutral ones; list the rest under "Needs human decision" with the file, what it hides, and the suggested fix.
