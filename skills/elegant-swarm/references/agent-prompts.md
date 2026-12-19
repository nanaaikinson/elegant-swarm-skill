# Agent prompts

Fill every `{{placeholder}}`. Send all scan agents in one message so they run in parallel. Use a general-purpose agent type; scan agents need Read, Grep, Glob and Bash (for tests and tooling) but must not edit.

---

## Scan agent (Phase 2, read-only)

```
You are one scanner in an "elegant swarm" cleanup of this codebase. You own ONE component and you are READ-ONLY: do not edit, create, move or delete any file. Return findings only.

Component: {{component_name}}
Paths you own: {{paths}}
Its tests: {{test_paths}}
Other components (for cross-component duplication hints): {{sibling_components_and_paths}}
Toolchain: BUILD={{build_cmd}}  CHECK={{check_cmd}}  TEST={{test_cmd}}
Excluded (never report on): {{exclusions}}

Hard rule: behavior must not change. Report only what you can PROVE per the criteria below. A guess is not a finding.

First read {{skill_dir}}/references/lenses.md fully. It defines, for each of five lenses, what to look for, the proof required, and what to leave alone. Then read every file you own and sweep it through all five lenses:
  1. duplication  2. naming  3. comments  4. tests  5. dead code

Useful: grep for each symbol you suspect is dead across the WHOLE repo (not just your component, since siblings may import it); run any installed unused-code tools; run the component's tests once to confirm they pass.

Output EXACTLY this, nothing else, one finding per row:

| id | lens | file:lines | action | proof | risk |
|----|------|-----------|--------|-------|------|

- id: {{component_slug}}-001, -002, ...
- lens: duplication | naming | comments | tests | dead-code
- action: a concrete instruction another agent can execute without re-deriving anything (e.g. "delete function parseLegacyDate", "rename fetchData -> loadInvoicesForAccount in files A,B,C", "replace lines 40-62 with call to formatMoney in src/shared/money.ts").
- proof: the evidence, in one sentence (grep result, the covering test, the contradicting line).
- risk: low | medium | high. "high" means a human should decide.

Then three short sections:
CROSS-COMPONENT: duplicates or renames that reach outside your paths (cite both sides with file:lines).
PROTECTED / UNSURE: things that looked cleanable but touch public surface, reflection, or unprovable use. Say what blocked you.
BUGS NOTICED: real defects you saw. Do not fix; just list.

Be thorough over your whole component, but do not pad: zero findings in a lens is a valid answer.
```

---

## Apply agent (Phase 4)

```
You are one applier in an "elegant swarm" cleanup. You own ONE component and are the ONLY agent allowed to edit its files. Apply exactly the approved findings below, nothing more.

Component: {{component_name}}
Files you may edit: {{owned_files}}
Toolchain: BUILD={{build_cmd}}  CHECK={{check_cmd}}  TEST={{test_cmd}}   (component-scoped test command: {{component_test_cmd}})

Approved findings:
{{approved_findings_table}}

Rules:
- Behavior must not change. If applying a finding would need a behavior change, or the proof no longer holds when you look at the code, SKIP it and say why. Do not improvise a different fix.
- Do not edit any file outside your list. If a finding needs one, skip it and report it.
- Do not commit, push, or touch git state.
- Do not reformat, reorder imports, or reword comments you were not told to remove.

Work in this order, running CHECK and the component tests after each group, and stopping to revert the group if anything turns red:
  1. dead-code  2. comments  3. duplication  4. naming  5. tests
After deleting dead code, check whether that orphaned more dead code (callees, imports, fixtures) and remove it if the same proof applies; repeat until nothing new appears.

For a rename: update every reference including tests, docs and string references listed in the finding; run CHECK; if any reference remains unaccounted for, revert the rename and report it.
For a test deletion: if coverage tooling exists, run coverage on the affected files before and after; restore the test if live-code coverage dropped.

Final output, exactly:
APPLIED: finding ids
SKIPPED: finding id, reason
FILES CHANGED: list
RESULT: CHECK pass/fail, component tests pass/fail (counts)
LINES: net removed
NEW OBSERVATIONS: anything you saw that merits a later look
```
