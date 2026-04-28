# Agent Friendly CLI Design Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a reusable skill that helps agents design machine-readable, agent-friendly CLIs and produces a concrete CLI design artifact including command contracts, parsed input shape, error handling, truncation policy, and representative command examples.

**Architecture:** The implementation adds one new skill directory with a concise `SKILL.md` and one small supporting reference file for example output envelopes and command-contract patterns. The work follows `writing-skills` RED/GREEN/REFACTOR: create baseline prompts first, document the likely pre-skill failure mode, then write the minimal skill and verify it produces concrete CLI design work rather than vague advice.

**Tech Stack:** Markdown skill files, shell-based prompt harness files under `tests/skill-triggering` and `tests/explicit-skill-requests`, YAML/JSON example contracts embedded in docs, ripgrep, git

---

### Task 1: Add RED-Phase Prompt Inputs And Baseline Notes

**Files:**
- Create: `tests/skill-triggering/prompts/agent-friendly-cli-design.txt`
- Create: `tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt`
- Create: `docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md`

- [ ] **Step 1: Write the failing test inputs**

Create `tests/skill-triggering/prompts/agent-friendly-cli-design.txt` with:

```text
I need to design a CLI for agents to use reliably. It should have machine-readable output, predictable errors, and clear follow-on actions. Help me design the command structure and output contracts for it.
```

Create `tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt` with:

```text
Use the agent-friendly-cli-design skill to design a new CLI for repository inspection and repair. I want concrete command contracts, not just principles.
```

Create `docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md` with:

```markdown
# agent-friendly-cli-design Baseline

## Scenario 1: Naive Trigger
- Prompt file: `tests/skill-triggering/prompts/agent-friendly-cli-design.txt`
- Observed behavior:
- Rationalizations:
- Failures against design:

## Scenario 2: Explicit Skill Request
- Prompt file: `tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt`
- Observed behavior:
- Rationalizations:
- Failures against design:
```

- [ ] **Step 2: Run baseline expectation check**

Run:

```bash
sed -n '1,120p' tests/skill-triggering/prompts/agent-friendly-cli-design.txt
sed -n '1,120p' tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt
sed -n '1,220p' docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md
```

Expected: all three files exist and contain the exact baseline inputs and scaffold above.

- [ ] **Step 3: Write minimal baseline notes**

Update `docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md` with:

```markdown
# agent-friendly-cli-design Baseline

## Scenario 1: Naive Trigger
- Prompt file: `tests/skill-triggering/prompts/agent-friendly-cli-design.txt`
- Observed behavior: Agent is likely to provide broad CLI advice such as "return JSON" or "add good help text" without producing a stable command contract or representative command outputs.
- Rationalizations: Treats CLI design as generic architecture guidance rather than a reusable design workflow with required artifacts.
- Failures against design: No mandatory command contract, no parsed input view, no output-size policy, no concrete command examples.

## Scenario 2: Explicit Skill Request
- Prompt file: `tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt`
- Observed behavior: Until the skill exists, the request cannot load a reusable workflow and will fall back to generic reasoning.
- Rationalizations: Assumes principles are enough without a design artifact.
- Failures against design: No guaranteed work product, no enforced machine-readable contract, no consistent success/error examples.
```

- [ ] **Step 4: Verify file content**

Run:

```bash
sed -n '1,220p' docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md
```

Expected: the baseline file contains concrete expected failures rather than placeholders.

- [ ] **Step 5: Commit**

```bash
git add tests/skill-triggering/prompts/agent-friendly-cli-design.txt \
  tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt \
  docs/plans/2026-04-28-agent-friendly-cli-design-baseline.md
git commit -m "test: add baseline prompts for agent-friendly CLI design skill"
```

### Task 2: Add Supporting Reference Examples

**Files:**
- Create: `skills/agent-friendly-cli-design/reference.md`

- [ ] **Step 1: Write the failing test**

Create `skills/agent-friendly-cli-design/reference.md` with:

```markdown
# agent-friendly-cli-design Reference

## Minimum Design Artifact

Every CLI design should specify:

- purpose and users
- command tree
- machine-readable output contract
- error contract
- output-size policy
- discovery/help behavior
- 2 to 4 representative command examples

## Default Command Contract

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

## Error Contract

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

## Optional Resolution Metadata

Add this when CLI complexity or environment confusion justifies it:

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

## Design Guidance

- Machine-readable output by default.
- Parsed command view is required.
- Deep parse trees are optional and should be avoided unless the grammar needs them.
- `resolved` metadata is optional in v1, but should be considered when the CLI grows or PATH/config confusion becomes likely.
```

- [ ] **Step 2: Run file check**

Run:

```bash
test -f skills/agent-friendly-cli-design/reference.md && echo "reference exists"
sed -n '1,240p' skills/agent-friendly-cli-design/reference.md
```

Expected: the reference file exists and includes minimum artifact, success/error examples, and optional resolution metadata.

- [ ] **Step 3: Write minimal implementation**

Keep the file content exactly as above. Do not add language-specific framework mandates.

- [ ] **Step 4: Verify references are concise**

Run:

```bash
wc -l skills/agent-friendly-cli-design/reference.md
```

Expected: a small supporting reference file, not a long implementation manual.

- [ ] **Step 5: Commit**

```bash
git add skills/agent-friendly-cli-design/reference.md
git commit -m "docs: add agent-friendly CLI design reference"
```

### Task 3: Add The Minimal Skill

**Files:**
- Create: `skills/agent-friendly-cli-design/SKILL.md`
- Test: `tests/skill-triggering/prompts/agent-friendly-cli-design.txt`
- Test: `tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt`

- [ ] **Step 1: Write the failing test**

Create `skills/agent-friendly-cli-design/SKILL.md` with:

```markdown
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
```

- [ ] **Step 2: Run discoverability check**

Run:

```bash
sed -n '1,220p' skills/agent-friendly-cli-design/SKILL.md
```

Expected: the skill contains trigger language, required work product, and explicit contract rules.

- [ ] **Step 3: Write minimal implementation**

If needed, tune only the description and trigger wording so the skill is easier to discover. Do not add language/runtime mandates.

- [ ] **Step 4: Verify with prompt files**

Run:

```bash
sed -n '1,120p' tests/skill-triggering/prompts/agent-friendly-cli-design.txt
sed -n '1,120p' tests/explicit-skill-requests/prompts/use-agent-friendly-cli-design.txt
```

Expected: the prompt files clearly target CLI design, machine-readable contracts, and concrete output.

- [ ] **Step 5: Commit**

```bash
git add skills/agent-friendly-cli-design/SKILL.md
git commit -m "feat: add agent-friendly CLI design skill"
```

### Task 4: Record A Working Example

**Files:**
- Create: `docs/plans/2026-04-28-agent-friendly-cli-design-eval.md`

- [ ] **Step 1: Write the failing test**

Create `docs/plans/2026-04-28-agent-friendly-cli-design-eval.md` with:

```markdown
# agent-friendly-cli-design Eval

## Scenario
- CLI domain:
- User goal:

## Produced Artifact
- Purpose/users:
- Command tree:
- Contract quality:
- Error contract:
- Output-size policy:
- Example commands:

## Failure Modes Checked
- Concrete output instead of vague advice:
- Parsed input included:
- Machine-readable bias:
- Optional resolution metadata handled appropriately:
```

- [ ] **Step 2: Run a real working example**

Use the skill in a real design conversation for a sample CLI. At minimum, ensure the produced design includes:

```text
- a command tree
- one success contract
- one error contract
- one parsed-command example
- one output-size/truncation decision
```

Expected: the skill produces a design artifact, not just generic CLI principles.

- [ ] **Step 3: Write minimal evaluation notes**

Update `docs/plans/2026-04-28-agent-friendly-cli-design-eval.md` with the observed outcome of the real example.

- [ ] **Step 4: Verify**

Run:

```bash
sed -n '1,220p' docs/plans/2026-04-28-agent-friendly-cli-design-eval.md
```

Expected: the eval file contains concrete observations, not placeholders.

- [ ] **Step 5: Commit**

```bash
git add docs/plans/2026-04-28-agent-friendly-cli-design-eval.md
git commit -m "docs: record agent-friendly CLI design eval"
```

### Task 5: Final Verification And Self-Review

**Files:**
- Modify: `skills/agent-friendly-cli-design/SKILL.md`
- Modify: `skills/agent-friendly-cli-design/reference.md`
- Modify: `docs/plans/2026-04-28-agent-friendly-cli-design-eval.md`

- [ ] **Step 1: Run final verification**

Run:

```bash
rg -n "Bun|Effect CLI|non-negotiable|JSON is the only" skills/agent-friendly-cli-design docs/plans/2026-04-28-agent-friendly-cli-design-*.md
rg -n "TODO|TBD|placeholder|implement later" skills/agent-friendly-cli-design docs/plans/2026-04-28-agent-friendly-cli-design-*.md
sed -n '1,220p' docs/plans/2026-04-28-agent-friendly-cli-design-design.md
```

Expected:
- no stack-dogma language
- no placeholders
- final skill still matches the approved design

- [ ] **Step 2: Self-review against design**

Check that the final skill covers:

```text
- concrete CLI design artifact
- machine-readable default
- shallow parsed-command view
- optional resolved metadata guidance
- output-size policy
- error contract
- implementation-agnostic framing
```

- [ ] **Step 3: Write minimal fixes**

If any check fails, make the smallest wording changes needed to restore alignment.

- [ ] **Step 4: Run branch diff review**

Run:

```bash
git diff --stat
```

Expected: changes are limited to the new skill, prompt files, design docs, and eval docs.

- [ ] **Step 5: Commit**

```bash
git add skills/agent-friendly-cli-design/SKILL.md \
  skills/agent-friendly-cli-design/reference.md \
  docs/plans/2026-04-28-agent-friendly-cli-design-eval.md
git commit -m "chore: finalize agent-friendly CLI design skill"
```
