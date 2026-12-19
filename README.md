# elegant-swarm

[![skills.sh](https://skills.sh/b/nanaaikinson/elegant-swarm-skill)](https://skills.sh/nanaaikinson/elegant-swarm-skill)

An agent skill that swarms every component of a codebase with parallel subagents to clean it up without changing behavior:

- **Duplicated logic**: one piece of knowledge, one home.
- **Poorly named methods**: renamed, with every reference updated.
- **Unneeded comments**: restating comments, commented-out code and stale notes removed; *why* comments kept.
- **Unneeded tests**: duplicates, tautologies and tests of dead code removed; the only test covering a behavior never is.
- **Dead code**: removed only with proof (repo-wide search, tooling, no reflection or public-API reach).

## Install

```bash
npx skills add nanaaikinson/elegant-swarm-skill
```

Then ask your agent to run an "elegant swarm" on your repo.

## How it works

1. **Preflight**: branch, detect build/check/test commands, require a green baseline.
2. **Map**: split the repo into components.
3. **Scan**: one read-only subagent per component, in parallel, reporting findings with proof.
4. **Consolidate**: resolve cross-component duplication, rename ripples and test/dead-code interlocks.
5. **Apply**: one agent per component edits only its own files, then cross-component work is done serially.
6. **Verify and report**: full suite against baseline, with anything risky left for a human.

Details live in [`skills/elegant-swarm/SKILL.md`](skills/elegant-swarm/SKILL.md) and its [`references/`](skills/elegant-swarm/references).

## License

MIT
