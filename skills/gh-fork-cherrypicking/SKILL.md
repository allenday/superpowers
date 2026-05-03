---
name: gh-fork-cherrypicking
description: Use when evaluating a GitHub repository's fork network for useful commits, patches, or features to cherry-pick, especially when ranking candidate forks depends on user intent and the work should prefer gh or GitHub API over browser inspection
---

# gh-fork-cherrypicking

## Overview

Explore a repository's fork network by intent, not popularity. Use the cheapest evidence first, validate candidate work before recommending it, and keep cherry-pick automation opt-in.

## When to Use

Use this skill when:
- the user wants to inspect a repository's forks for useful changes
- the user wants to cherry-pick work from a fork network
- ranking depends on what kinds of changes the user is looking for
- `gh` or GitHub API inspection is preferred over browser or UI exploration

Do not use this skill when:
- the user already knows the exact commit to cherry-pick
- the repository is not on GitHub
- the task is ordinary upstream sync or merge work rather than fork-network discovery

## Workflow

### 1. Capture intent first

Do not define "interesting forks" yourself. Ask or infer the user's selection intent first.

Examples:
- general upstreamable improvements
- Codex compatibility
- test harness changes
- docs or workflow improvements

### 2. Prefer cheap evidence

Use this command order:
1. `gh`
2. direct GitHub API
3. local git fetch or clone only if compare output is insufficient

See @reference.md for exact commands.

### 3. Raise candidates cheaply

Enumerate forks, then use cheap signals to raise candidates:
- fork activity and recency
- likely divergence
- recent commit subjects and bodies on likely active branches

Commit messages are first-pass candidate signals only. They are not sufficient evidence for recommendation.

### 4. Validate before recommending

For promising forks, use compare or diff evidence to answer:
- does this actually diverge from upstream?
- does it match the user's intent?
- is it portable or obviously fork-local?
- is it small enough to cherry-pick safely?

Do not recommend a cherry-pick candidate until it has compare or diff evidence behind it.

### 5. Escalate only when needed

If API compare data is insufficient, escalate to local git inspection. Prefer adding a temporary remote or fetching a specific ref before cloning a full repository.

### 6. Keep automation opt-in

Default to analysis mode:
- ranked fork candidates
- candidate commits or ranges
- evidence summary
- exact next commands

Use guided mode only if the user wants deeper automation. Never cherry-pick by default.

## Portability Filter

Prefer:
- general tooling improvements
- test infrastructure
- reusable docs or workflow improvements
- compatibility work that applies beyond one fork

Be skeptical of:
- branding
- local configuration
- team-specific workflow
- broad unrelated divergence

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| Ranking forks by stars or recency only | Use the user's intent as the ranking lens |
| Treating commit messages as proof | Use them only to raise candidates, then validate |
| Cloning too early | Exhaust forks and compare evidence first |
| Falling back to browser inspection | Stay in `gh`, API, and local git |
| Auto-cherry-picking | Require explicit user intent |

## Final Output

Return:
- the inferred or confirmed intent
- ranked candidate forks
- candidate commits or branches
- evidence for each recommendation
- exact next commands
- provenance details if recommending or applying a cherry-pick
