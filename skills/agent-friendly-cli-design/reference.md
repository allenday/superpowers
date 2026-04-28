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
