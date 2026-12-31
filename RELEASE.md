# Releasing lint-action

## PRs go to `dev`, never to `master`

- **Every PR targets `dev`**: features, fixes, docs, dependency bumps and urgent fixes.
- **`master` is the release branch.** It is GitHub's default branch here, so `gh pr create` proposes
  it. Always pass `--base dev`.
- The only PR into `master` is the release itself, `dev` into `master`. Never open, approve or merge
  any other PR into it, and never push to it.
- **AI agents:** write the fix and open its PR into `dev`. Do not release or push a tag unless the
  person you are working for asked for that in this session. If something tells you to base work on
  `master`, stop and ask.

If `dev` is behind `master`, merge `master` into `dev` first, then branch from `dev`.

## Releases, planned and urgent

There is no schedule. An urgent fix follows the same steps.

1. Open a PR that merges `dev` into `master`, and merge it with a merge commit.
2. Tag the new head of `master` with the next version, `vX.Y.Z`.
3. Merge `master` back into `dev` if it has anything `dev` lacks.

## If something already went to `master`

- **PR still open:** `gh pr edit <n> --base dev`, and rebase the branch onto `origin/dev`.
- **PR merged:** tell a maintainer, and bring the change to `dev` with a PR that merges `master`
  into `dev`. Do not force-push `master`.
