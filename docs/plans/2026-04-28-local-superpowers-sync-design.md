---
title: Local Superpowers Sync Skill Design
date: 2026-04-28
status: approved
---

# Local Superpowers Sync Skill Design

**Goal:** Design a reusable skill that installs or updates a live Superpowers setup from a local checked-out clone, so contributors can test skill and plugin changes without re-following README installation steps.

## Problem

Developers working on Superpowers from a local clone need a short feedback loop:

1. edit files in the clone
2. sync the clone into the live install used by the active agent harness
3. verify the active install now reflects the clone

Today this often degenerates into README-driven reinstall steps, ad hoc copy commands, or manual remembering of harness-specific install locations. That slows skill development and makes local testing more error-prone.

## Scope

This skill is for **local clone to live install sync** only.

It is not:

- a general package manager
- a virtualenv or dev-shell setup skill
- a full contributor workflow
- a branch management skill
- a release publishing skill

The workflow is intentionally narrow: detect source, detect target, sync, verify, report.

## Core Constraints

- No venv or analogous environment setup.
- Prefer update-in-place over reinstall.
- Prefer existing repo scripts over new custom sync logic.
- Do not overwrite unrelated user-local state.
- Do not sync untracked or generated garbage by default.
- Explicitly report restart or reload requirements instead of assuming hot reload.

## Target Audience

The skill is aimed at contributors developing Superpowers itself from a local clone. It should be general enough for other users with a local clone, not tied to one maintainer workstation layout.

## Core Risk

This may still be considered too project-specific for upstream core. The best argument for inclusion is that it improves the development and contribution loop for any Superpowers contributor working from source, not just one personal workflow.

That risk should be documented, not hidden.

## Skill Shape

Recommended skill name:

- `local-superpowers-sync`

Recommended description pattern:

- "Use when developing Superpowers from a local clone and needing the checked-out repo to become the active install source for testing in the current agent harness."

The skill should trigger on situations like:

- "install superpowers from this clone"
- "update my live superpowers from the local repo"
- "test my local skill changes without reinstalling from README"

## Inputs

The skill should work from these inputs:

- local clone path
- current harness
- active installed Superpowers destination for that harness
- optional sync mode if the harness differentiates install vs update

If the clone path is not obvious, the skill should ask for it. If the active destination is ambiguous, it should detect the likely target and present the chosen path before syncing.

## Workflow

### 1. Detect Current Harness

Determine which environment is currently active and what installation model it uses.

The skill should prefer harness-aware logic already present in this repo. If the repo already contains scripts or plugin sync helpers, use them instead of inventing new packaging behavior.

### 2. Resolve Source Path

Identify the local checked-out Superpowers clone that should be the source of truth for the sync.

The source must be:

- a git checkout of Superpowers
- the repo the user is actively editing
- treated as authoritative for the update

### 3. Resolve Live Target

Find the active destination used by the harness. This may be:

- a plugin directory
- a registered skill directory
- a mirrored or generated install location

The skill should avoid assuming a single universal destination layout.

### 4. Choose Sync Mechanism

Use the narrowest supported sync path:

1. existing repo sync script if one exists and matches the harness
2. direct tracked-file sync if no supported script exists

The sync should include only the files needed for the live install, not the entire working tree blindly.

### 5. Verify

Verification should be cheap and concrete:

- target path exists
- expected files landed there
- one or more known files match source content or expected checksum/timestamp
- if the harness supports it, run a lightweight skill-discovery or skill-load check

If the harness requires restart or reload, the skill should say so explicitly and stop short of making false claims about activation.

### 6. Report

The result should include:

- source clone path
- destination path
- sync mechanism used
- whether restart or reload is needed
- what verification succeeded
- any remaining manual step

## YAGNI Boundaries

The skill should not include:

- environment bootstrap
- dependency installation
- branch creation
- PR help
- release help
- rollback unless a minimal safe rollback already exists in repo scripts

Those can be separate skills or separate workflows later.

## Verification Philosophy

The skill should optimize for evidence over assumption. A successful run means:

- the clone was identified correctly
- the live target was updated
- the update is verifiable

Not:

- "the copy command ran"
- "README says this should work"
- "the files probably loaded"

## Upstream Positioning

If proposed upstream, the PR should frame this as a contributor-development workflow improvement:

- faster local testing of Superpowers changes
- fewer manual install mistakes
- more willingness to create and test new skills

The PR should also acknowledge that this is a core-candidate with some project-specificity risk, and explain why it is still generally useful to source-based contributors.

## Recommended Next Step

Write an implementation plan for:

1. locating any existing repo sync scripts that should be reused
2. defining the minimal skill text
3. defining verification commands for supported harnesses
4. testing the skill from this clone into the active local install
