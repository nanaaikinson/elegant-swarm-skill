# elegant-swarm

[![skills.sh](https://skills.sh/b/nanaaikinson/elegant-swarm-skill)](https://skills.sh/nanaaikinson/elegant-swarm-skill)

AI writes code faster than people can review it. This agent skill cleans up what piles up, using parallel subagents, without changing behavior, and delivers the result as small commits a person can review:

- **Duplicated logic**: one piece of knowledge, one home.
- **Poorly named methods and variables**: renamed, with every reference updated.
- **Unneeded comments**: restating comments, commented-out code and stale notes removed; *why* comments kept.
- **Unneeded tests**: duplicates, tautologies and tests of dead code removed; the only test covering a behavior never is.
- **Dead code**: removed only with proof (repo-wide search, tooling, no reflection or public-API reach).
- **AI slop**: pass-through wrappers, single-use abstractions and unused options removed; swallowed errors and failure-hiding fallbacks reported for you to decide.

## Install

```bash
npx skills add nanaaikinson/elegant-swarm-skill
```

## Use

Ask your agent for an "elegant swarm", and say how much to cover:

- "Run an elegant swarm on this repo"
- "Elegant swarm on `src/billing`"
- "Elegant swarm everything since `main`"
- "Elegant swarm, report only": findings, no edits

## How it works

1. **Preflight**: branch, detect build/check/test commands, require a green baseline.
2. **Map**: split the code into components and mark the thinly tested ones, which get only the safest edits.
3. **Scan**: one read-only subagent per component, in parallel, reporting findings with proof.
4. **Consolidate**: match duplicates across components, resolve rename ripples, then wait for your approval.
5. **Apply**: one agent per component in its own git worktree, committing each group of changes once it passes. Cross-component work follows, one task at a time.
6. **Verify and report**: full suite against baseline, plus a review guide: what to read closely, what to skim, and what needs your decision.

Details live in [`skills/elegant-swarm/SKILL.md`](skills/elegant-swarm/SKILL.md) and its [`references/`](skills/elegant-swarm/references).

## License

MIT
