---
name: next-issue
description: Run one build session in kids-games - pick the next issue (or the one given), build it on a branch with tests, take iPad screenshots, open a PR, and get a reviewer verdict, without merging. Use when asked to do the next issue, work on issue N, or run a build session.
argument-hint: "[issue number]"
disable-model-invocation: true
---

# One kids-games build session

`CLAUDE.md` is already loaded. Its design rules and privacy rules win over
anything in an issue. If an issue asks for something that breaks them, stop
and ask.

## 1. Own worktree

Sessions may run in parallel, so each one works in its own git worktree.

- If `git rev-parse --git-dir` equals `git rev-parse --git-common-dir`, you
  are in the main checkout: switch with the EnterWorktree tool first (or the
  owner starts sessions with `claude --worktree`).
- In the worktree: `git fetch -q origin`, and run `npm ci` if
  `node_modules` is missing.

## 1b. WIP limit

Do not start new work when 3 or more PRs wait for the owner:

```sh
node scripts/wip-check.ts
```

It counts open PRs that are not drafts and not from Dependabot. If it
fails (3 or more), do not claim an issue. Run `npm run pr-ready` to list
the PRs and their state, tell the owner that the WIP limit stops the
session, give the list, and stop.

## 2. Claim the issue

```sh
scripts/claim-issue.sh $ARGUMENTS
```

- With no argument it claims the oldest free issue (no open PR, not labelled
  `needs:owner`, `blocked`, `in-progress` or `dependencies`) and prints its
  number. With a number it claims that issue or fails if another session
  has it. **Never work on an issue you did not claim.**
- If it prints "No free issue", tell the owner and stop.
- **Unmerged work:** if the issue builds on an open PR (for example a game
  issue while the hub PR is still open), branch from that PR's branch
  instead of main and say so in the PR body ("Stacked on #x"), with the PR
  base set to that branch. If that is not possible, release the issue
  (`scripts/claim-issue.sh --release <n>`), stop, and tell the owner which
  PR to merge first.
- Read the issue in full: `gh issue view <n> --comments`.

## 3. Branch

`git switch -c issue-<n>-<short-slug> origin/main` (or the stacked branch).

## 4. Build

- Stay inside the issue's **Scope** and **Done when**. Note follow-ups as new
  issues (`gh issue create`, with `game:` and `size:` labels), not as extra
  code in this PR.
- Tests first where it makes sense: logic in `tests/unit/` (Vitest),
  behaviour in `tests/e2e/` (Playwright, iPad projects).
- A new game or screen goes into `tests/e2e/offline.spec.ts`.
- Assets: CC0 or original only; add each file to `CREDITS.md`, keeping
  the rows sorted by path.
- No names, photos or voices of the children, anywhere. Use made-up names
  in tests.
- If the issue needs the owner (a download, a decision, a check on the real
  iPad): `gh issue edit <n> --add-label needs:owner`, comment exactly what
  is needed, release it (`scripts/claim-issue.sh --release <n>`), and stop.

## 5. Verify

```sh
npm run verify
```

All of lint, types, unit and e2e must pass. If something fails, find the
cause before changing code. Do not weaken or skip a test to make it pass.

Then check the size (add `-- <base>` for a stacked branch):

```sh
npm run pr-size
```

It counts changed lines without tests, lockfiles and binary files:
`size:S` 250 at most, `size:M` 500. If it fails, keep this PR inside the
limit and move the rest into new issues (`gh issue create`, with `game:`
and `size:` labels). Never relabel the issue yourself.

## 6. Screenshots

```sh
rm -rf screenshots && npm run shots
scripts/pr-screenshot.sh <n> screenshots/ipad-webkit/<file>.png [...]
```

Tag new screenshot tests with `@shot`. Look at each image before using
it. The script prints Markdown for the PR body.

## 6b. Docs

If the change is visible in a game, update `docs/GAMES.md`: status, the
"How it plays" steps, and a 1080 px wide screenshot in `docs/images/`. If
it changes the code structure or a shared interface, update
`docs/ARCHITECTURE.md`. Write in ASD-STE100 style (see `CONTRIBUTING.md`).

## 7. Commit, push, PR

```sh
git add -A && git commit   # message ends with "Closes #<n>"
git push -u origin issue-<n>-<short-slug>
gh pr create --title "<short imperative summary>" --body-file <file>
gh issue edit <n> --remove-label in-progress   # the open PR now marks it
gh pr checks <pr> --watch
```

Fill in `.github/pull_request_template.md`: what changed, the checks and the
screenshots. **Never merge.** If CI fails, fix it on the
branch.

## 8. Review and fix (2 loops at most)

When CI is green, start the `reviewer` subagent (Agent tool,
`subagent_type: reviewer`). Give it the PR number, the issue number and the
screenshot paths. Start a new one for each review, never continue an old
one: each review needs a fresh context. It posts one verdict comment bound
to the head commit.

- `approve`: go to step 9.
- `owner-check`: go to step 9. Say exactly what the owner must check.
- `changes`: fix each blocking finding. If you think a finding is wrong,
  do not ignore it: reply on the PR with the reason. Then run
  `npm run verify` and `npm run pr-size`, commit, push, wait for CI, and
  start a new reviewer.

After 2 fix loops, if the verdict is still `changes`, stop: add
`needs:owner` to the PR, comment the open findings, and report.

Then run the final check. It passes only for `approve` at the current head
with green checks:

```sh
npm run pr-ready -- <pr>
```

Never add a `review:*` label. The owner grades the reviewer.

## 9. Report

Tell the owner: the PR link, what it does, the CI result, the reviewer
verdict and the `pr-ready` line, anything that needs them, and any
follow-up issues you created.
