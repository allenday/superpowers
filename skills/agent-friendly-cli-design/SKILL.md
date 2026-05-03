---
name: agent-friendly-cli-design
description: Use when designing or extending command-line tools that agents must use reliably, especially when the CLI needs stable machine-readable output, explicit command contracts, and predictable next-step guidance
---

# Agent Friendly CLI Design

## Overview

Design CLIs that produce stable machine-readable work product for agents, not just human-readable output. Every design must end with a concrete CLI artifact: command tree, command contract, error behavior, output-size policy, and representative command examples.

## When to Use

Use this skill when:
- creating a new CLI
- adding commands to an existing CLI
- redesigning command output for agent use
- deciding how commands should expose errors, parsed input, or next actions

Do not use this skill when:
- the task is just implementing an already-approved CLI design
- the task is only about packaging or release distribution
- the command surface is already fixed and only small code changes are needed

## Required Output

Every use of this skill must produce:
- CLI purpose and intended users
- command tree
- machine-readable command contract
- error contract
- output-size policy
- discovery/help strategy
- 2 to 4 representative command examples

See @reference.md for example contracts.

## Command Contract Rules

- Machine-readable output by default.
- Human legibility is allowed, but prose-only output is a design failure.
- A parsed command view is required.
- Keep the parsed view shallow by default.
- Deep parse trees are optional and only justified for genuinely complex grammars.

At minimum, the contract should include:
- `ok`
- `command.raw`
- `command.parsed`
- `result` or `error`
- `next_actions`

## Parsed Command View

The parsed command view should stay close to parser truth, not business interpretation.

Prefer:
- `path`
- bound args or options
- flags

This helps debug:
- quoting issues
- argless flag mistakes
- accidental option binding

## Resolution Metadata

As the CLI grows, consider adding `command.resolved` metadata such as:
- executable path
- version
- cwd
- config source

The skill should recommend this when PATH or config ambiguity becomes likely.

## Output-Size Policy

Every CLI design must say how it handles:
- long lists
- logs
- nested detail output
- truncated results

Prefer terse defaults with explicit escalation paths.

## Error Design

Errors should be machine-readable and repair-oriented.

Include:
- stable error code
- clear message
- fix guidance when possible
- next actions when useful

## Discovery Strategy

The design must explain how users and agents discover:
- available commands
- command arguments
- likely next steps

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| "Support JSON" with no stable envelope | Define a concrete command contract |
| Treating parsed input as optional | Include `command.raw` and `command.parsed` |
| Forcing deep parser internals | Keep parsed view shallow unless needed |
| Dumping unlimited output | Define truncation and escalation behavior |
| Returning prose on failure | Use a structured error contract |
| Hiding execution ambiguity | Add `command.resolved` metadata when complexity grows |
