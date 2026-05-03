# gh-fork-cherrypicking Reference

## Preferred Command Order

1. `gh`
2. direct GitHub REST API
3. local git fetch or clone only when compare output is insufficient

## Resolve Forks

List forks with `gh`:

```bash
gh api --paginate repos/{owner}/{repo}/forks --jq '.[] | {full_name, archived, stargazers_count, default_branch, pushed_at}'
```

List forks with direct API:

```bash
curl -fsSL \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/{owner}/{repo}/forks?per_page=100&page=1"
```

## Inspect Recent Commits

List recent commits on a fork branch with `gh`:

```bash
gh api repos/{fork_owner}/{repo}/commits?sha={branch}\&per_page=20 --jq '.[] | {sha: .sha[0:12], date: .commit.author.date, message: .commit.message}'
```

List recent commits with direct API:

```bash
curl -fsSL \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/{fork_owner}/{repo}/commits?sha={branch}&per_page=20"
```

## Compare Branches Across Fork Network

Compare upstream and fork branch with `gh`:

```bash
gh api repos/{owner}/{repo}/compare/{base_owner}:{base_branch}...{head_owner}:{head_branch}
```

Compare with direct API:

```bash
curl -fsSL \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/{owner}/{repo}/compare/{base_owner}:{base_branch}...{head_owner}:{head_branch}"
```

## Escalate To Local Git Only When Needed

Add a temporary remote:

```bash
git remote add temp-fork git@github.com:{fork_owner}/{repo}.git
git fetch temp-fork {branch}
git log --oneline HEAD..temp-fork/{branch}
git diff --stat HEAD...temp-fork/{branch}
```

Remove the temporary remote after inspection:

```bash
git remote remove temp-fork
```

## Evidence Rules

- Commit messages are first-pass candidate signals only.
- Validate recommendations with compare or diff evidence before recommending cherry-pick.
- Do not use browser inspection.
- Do not cherry-pick without explicit user intent.
