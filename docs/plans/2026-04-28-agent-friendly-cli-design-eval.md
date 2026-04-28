# agent-friendly-cli-design Eval

## Scenario
- CLI domain: repository inspection and repair CLI
- User goal: design a machine-readable CLI that lets agents inspect repository state, diagnose common issues, and run repair flows without relying on prose output

## Produced Artifact
- Purpose/users: a CLI for agents and operators to inspect a repository, check health, and trigger bounded repair actions
- Command tree:
  - `repo inspect`
  - `repo inspect files`
  - `repo inspect config`
  - `repo repair`
  - `repo repair index`
  - `repo help`
- Contract quality: strong; the design produced a stable machine-readable envelope with `ok`, `command.raw`, `command.parsed`, `result` or `error`, and `next_actions`
- Error contract: explicit error code, human-readable message, repair guidance in `fix`, and suggested next commands
- Output-size policy: terse by default, with truncated lists/logs and explicit follow-on commands for deeper inspection
- Example commands:
  - success example for `repo inspect`
  - error example for malformed `repo inspect --details "my repo"` input
  - recommendation that `command.resolved` metadata be added once PATH/config ambiguity becomes a real operational issue

## Failure Modes Checked
- Concrete output instead of vague advice: passed; the skill direction yielded a command tree and concrete response envelope rather than generic recommendations
- Parsed input included: passed; the contract requires a shallow parsed-command view with `path`, args, and flags
- Machine-readable bias: passed; the design clearly prefers machine-readable structured output as the default interface
- Optional resolution metadata handled appropriately: passed; `command.resolved` is documented as a useful second-stage addition rather than mandatory v1 boilerplate
