# CLAUDE.md

Guidance for Claude Code when working in this repo.

## Releases and the PR base branch

- **Every PR goes to `dev`, never to `master`. That includes hotfixes.** GitHub's default branch is
  `master`, so always pass `--base dev`.
- `master` only receives the release. Do not open, approve or merge any other PR into it, push to
  it, or tag it.
- Read [RELEASE.md](RELEASE.md) before any release or hotfix work. Do not start one unless you were
  asked to in this session.
