# gh-fork-cherrypicking Eval

## Working Case
- Repository: `obra/superpowers`
- Intent: find broadly useful, portable changes to cherry-pick into a Codex-oriented fork, with extra weight on Codex compatibility and general workflow improvements
- Transport used: `gh api`

## Candidate Forks
- Fork: `doubleweir/superpowers`
  - Why surfaced: recent activity with commit messages that looked process-oriented and potentially reusable, including hook fixes and runtime sync maintenance
  - Evidence used: recent commit subjects on `main`, then `compare/obra:main...doubleweir:main`
  - Recommendation: reject for cherry-pick-first use; the fork is `ahead_by: 5` but the diff spans many custom hooks, new skills, extensive docs, test harness rewrites, and plugin/runtime behavior changes that are too broad and fork-specific for opportunistic cherry-picking

- Fork: `rainwen/superpowers`
  - Why surfaced: recent divergent commit on top of otherwise mirrored history
  - Evidence used: recent commit subjects on `main`, then `compare/obra:main...rainwen:main`
  - Recommendation: reject; although the fork is only `ahead_by: 1`, the change adds local analysis and Chinese skill documents plus a `.gitignore` tweak, which does not match the inferred portability goal

- Fork: `daudaudinang/littlepowers`
  - Why surfaced: recent divergent commit and renamed repository
  - Evidence used: recent commit subject on `main`, then `compare/obra:main...daudaudinang:main`
  - Recommendation: reject; the single divergent commit is a project rename and metadata rewrite, which is explicitly fork-local

- Fork: mirror forks such as `niksilver/superpowers` and `fisherkuan/superpowers`
  - Why surfaced: recent pushes
  - Evidence used: recent commit subjects on `main`
  - Recommendation: ignore; recent commit history matches upstream with no divergent commits in the sampled window

- Fork: `doubleweir/superpowers`
  - Why surfaced: broader extension-style scan found genuinely new skill directories beyond upstream
  - Evidence used: compare against `obra:main`, repository `skills/` tree listing, and top-level reads of added skill files
  - Recommendation: inspect manually as a source of ideas, not for direct cherry-pick; it adds new skills such as `autotest`, `devicetest`, `mocktest`, `figma-live-design-sync`, `figma-url-readiness`, and `gitsp`, but several are explicitly project-local (`ChatBobi`, hard-coded local paths, version-scope workflows)

- Fork: `undrthemt/superpowers-multi`
  - Why surfaced: divergent commit subjects suggested provider-agnostic review dispatch and multi-provider workflow changes
  - Evidence used: compare against `obra:main`, `skills/` tree listing, and spot reads of modified skill files
  - Recommendation: inspect selectively for architecture ideas; it does not add new skill directories, but it rewrites existing skills around configurable external review providers and `superpowers-multi` naming, so it is more a forked workflow architecture than a portable extension pack

- Fork: translation/customization forks such as `if-nil/superpowers-cn`
  - Why surfaced: divergent commits touching many `skills/*/SKILL.md` files
  - Evidence used: compare against `obra:main`
  - Recommendation: reject for extension harvesting; the divergence is translation/localization, not new skills

## Failure Modes Checked
- Intent-first ranking: passed; forks were filtered against "portable Codex/general improvements" rather than stars or raw recency
- Commit-message-only rejection: passed; `doubleweir/superpowers` looked promising from commit subjects alone, but compare evidence showed the change set was too broad and fork-specific
- Extension-pack distinction: passed; forks with "skills" in the repository name were usually mirrors, while the meaningful extension signal came from actual added skill directories or deep skill rewrites
- No-browser compliance: passed; inspection used only `gh api`
- Opt-in automation compliance: passed; no cherry-pick or local fetch was attempted because the user did not ask for guided application
