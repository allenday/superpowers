---
title: Agent Friendly CLI Design Skill Design
date: 2026-04-28
status: approved
---

# Agent Friendly CLI Design Skill Design

**Goal:** Design a reusable skill that helps agents produce concrete, machine-readable CLI designs with stable command contracts, structured output, and explicit guidance for agent consumption.

## Problem

Many CLI design discussions collapse into vague advice:

- "make it scriptable"
- "support JSON"
- "have good help text"

That is not enough for agents building or extending real CLIs. A useful skill must produce a concrete design artifact:

- command tree
- command contract
- output structure
- error behavior
- output-size policy
- representative command examples

The skill should help users produce work product, not just pedagogy.

## Scope

This is a **design skill**, not an implementation framework skill.

It should:

- design or review agent-friendly CLI structure
- produce concrete command contracts
- guide design decisions around machine-readable output
- support follow-on implementation work

It should not:

- mandate a specific runtime or framework
- scaffold a full codebase by default
- require one packaging system
- force one language

## Core Position

The skill should lean hard into **machine-readable output**.

Human legibility is welcome, but only as a side effect of a stable machine-readable contract. Prose-first output is a design failure for an agent-facing CLI.

This does **not** require JSON only. YAML may be acceptable when:

- the structure is stable
- the command contract is explicit
- the format remains machine-readable

## Recommended Skill Shape

Recommended skill name:

- `agent-friendly-cli-design`

Recommended description pattern:

- "Use when designing or extending command-line tools that agents must use reliably, especially when the CLI needs stable machine-readable output, explicit command contracts, and predictable next-step guidance."

## Work Product

Each use of the skill must produce a concrete design artifact.

Minimum artifact:

- CLI purpose and intended users
- command tree
- command output contract
- error contract
- output-size and truncation policy
- discovery/help behavior
- 2 to 4 representative command examples

Each representative command example should include:

- invocation
- structured output
- likely next actions
- failure output

## Command Contract

The skill should be opinionated that every designed CLI command needs a stable machine-readable contract.

At minimum, the contract should include:

- command raw input
- parsed command view
- success or error payload
- next actions

Recommended shape:

```yaml
ok: true
command:
  raw: repo inspect --details "my repo"
  parsed:
    path: [repo, inspect]
    args:
      - key: --details
        value: my repo
    flags: []
result:
  repo: my repo
  status: clean
next_actions:
  - command: repo inspect --summary
    description: Show a compact repository summary
```

Error form:

```yaml
ok: false
command:
  raw: repo inspect --details "my repo"
  parsed:
    path: [repo, inspect]
    args:
      - key: --details
        value: my repo
    flags: []
error:
  code: unexpected_argument_binding
  message: Option --details does not take a value
fix: Run repo inspect "my repo" --details or repo help inspect
next_actions:
  - command: repo help inspect
    description: Show supported arguments and flags
```

## Parsed Command View

The skill should require a parsed-command view, but keep it shallow by default.

Default guidance:

- include `path`
- include bound args/options in a flat structure
- include flags
- avoid a deep parse tree unless the CLI grammar truly needs it

Why:

- catches quoting issues
- surfaces argless flag mistakes
- helps explain parser behavior in failures
- preserves legibility

## Runtime Resolution Metadata

The skill should document a second tier of runtime metadata that may become important as the CLI grows:

- resolved executable path
- version
- cwd
- config source

Example:

```yaml
command:
  raw: repo inspect --details "my repo"
  parsed:
    path: [repo, inspect]
    args:
      - key: --details
        value: my repo
    flags: []
  resolved:
    executable: /Users/example/.local/bin/repo
    version: 1.4.2
    cwd: /Users/example/src/project
    config: /Users/example/.config/repo/config.yaml
```

This metadata should not be mandatory in every first version of a CLI. Instead, the skill should:

- teach that it exists
- recommend it when the CLI grows in complexity
- suggest it when PATH confusion, wrapper layers, config ambiguity, or multi-install bugs become likely

The skill should explicitly be allowed to say:

- "You may want to add resolved executable and config metadata now."

That makes it a useful design-iteration aid, not just a first-pass checklist.

## Next Actions

The skill should strongly encourage contextual `next_actions`, but avoid forcing fake HATEOAS purity when it does not fit.

`next_actions` are valuable when:

- the command naturally leads to follow-up inspection
- the CLI has multiple common paths after success or failure
- agents benefit from explicit suggestions

The skill should encourage them by default for agent-facing CLIs.

## Output-Size Policy

The skill must require an explicit output-volume strategy:

- terse by default
- truncate large outputs
- provide a pointer to the full output when appropriate
- never dump uncontrolled log floods by default

The skill should force the user to decide how the CLI handles:

- logs
- long lists
- streaming data
- nested detail output

## Discovery Strategy

The skill should require a decision about discoverability:

- how users discover commands
- whether root output describes the command tree
- whether help output is structured
- whether subcommands advertise likely next steps

This does not need to force one exact root-command pattern, but it should prevent CLIs from having no structured discovery story at all.

## Universality

The skill should be implementation-agnostic.

It should not mandate:

- Bun
- npm
- Effect CLI
- Python
- Click/Typer/argparse

Python-friendly examples are acceptable because they are broadly legible and portable, but examples must not harden into a framework requirement.

## Anti-Goals

The skill should avoid:

- "JSON is the only acceptable format forever"
- one framework as "non-negotiable"
- examples tied to one personal tool ecosystem
- turning command contracts into full parser internals by default

## Recommended Next Step

Write an implementation plan for:

1. creating the new skill directory and `SKILL.md`
2. deciding whether a supporting reference file is needed for example envelopes
3. defining trigger language for discovery
4. creating baseline scenarios for vague CLI requests and implementation-oriented CLI requests
5. verifying the skill produces a concrete CLI design artifact rather than generic advice
