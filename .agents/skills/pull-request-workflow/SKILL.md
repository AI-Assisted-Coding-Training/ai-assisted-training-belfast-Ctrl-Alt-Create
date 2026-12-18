---
name: pull-request-workflow
description: Take a backlog Story from branch to merged pull request — create a story branch, keep changes scoped to the acceptance criteria, verify in a browser, update docs, and open a PR that closes the issue using the gh CLI. Use whenever the user wants to start work on a story, raise, open, prepare, or check a pull request, or asks what the PR workflow is.
---

# Pull Request Workflow

Guide a single backlog Story from a fresh branch to a reviewed, merged pull request on GitHub. The site is deployed to GitHub Pages from the default branch.

## Core Rules

1. **One Story per branch and per PR.** Keep changes focused on that Story's acceptance criteria. Do not add features that are not in the backlog.
2. **Respect the architecture in `AGENTS.md`.** One HTML file with all HTML, CSS and JavaScript. No frameworks, build tools, bundlers, preprocessors, external dependencies or CDN scripts.
3. **Follow `docs/api-contract.md` exactly** for any backend interaction. Never change, mock or assume backend behaviour beyond the contract.
4. **Never push, open, edit or merge a PR without approval.** Read operations (fetching issues, checking status, viewing diffs) run automatically. Before any GitHub write or `git push`, show a plain-English summary of what will happen (branch, target branch, PR title, linked issue) and ask the user to type **`approve`**. Stop and wait.
5. **Never merge on the user's behalf** unless they explicitly ask for it after review has passed.
6. **Never commit secrets** or local-only files (for example `.backlog/` ticket files).

## Workflow Modes

- **Full Story workflow** is the default when the user asks to take a Story through a pull request.
- **PR-only continuation** is for handoffs from the `implement` skill after the Story has already been fetched, planned, and implemented. It must not repeat implementation.

---

## Step 1 — Preflight

1. Check `gh` is installed and signed in (`gh --version`, `gh auth status`). If not, give friendly setup steps (install from `https://cli.github.com/`, then `gh auth login`) and wait.
2. In the full workflow, find the default branch with `git remote show origin` (look for `HEAD branch`), falling back to `main`, and check the working tree is clean (`git status --porcelain`). If it is not clean, ask the user whether to commit, stash, or stop.
3. In PR-only continuation, use the handoff's target branch and verify the current branch and worktree. Expected Story changes may be present or uncommitted; do not switch branches, pull, or discard them. Stop if unrelated changes are mixed in, the branch does not match the handoff, or the implementation is incomplete.

## Step 2 — Pick the Story

1. In the full workflow, ask for the Story issue number if the user has not given one.
2. Read the issue with `gh issue view <n>` and summarise the title and acceptance criteria back to the user. In PR-only continuation, verify that the issue matches the handoff; do not ask the user to select the Story again.
3. If the Story has no acceptance criteria or is unclear, suggest refining it with the `backlog-assistant` skill before starting or continuing.

## Step 3 — Create the branch

1. In the full workflow, update the default branch with `git switch <default>` and `git pull --ff-only`.
2. Create the branch: `git switch -c story/<n>-<short-kebab-slug>` (for example `story/12-reveal-votes`).
3. In PR-only continuation, skip branch creation and verify that the checked-out branch is the Story branch named in the handoff.

## Step 4 — Implement

1. In the full workflow, make changes only in the single HTML file (and docs where needed), scoped to the acceptance criteria.
2. Apply the behaviour rules in `AGENTS.md` — never show votes before reveal, treat `state` messages as full snapshots, use `hostId` for host-only controls, show server `error` messages.
3. In PR-only continuation, do not implement or modify application code. Review the existing changes for scope and completeness; if implementation work remains, return to the `implement` skill rather than doing it here.
4. Commit the Story changes in small, meaningful steps with clear messages that reference the issue (for example `Add reveal button for host (#12)`). Do not include unrelated changes.

## Step 5 — Verify before opening the PR

Walk through this checklist with the user and do not continue until each item is confirmed:

- [ ] Every acceptance criterion is met.
- [ ] Changed user flows were tested manually in a browser.
- [ ] Layout works on mobile and desktop widths.
- [ ] All new controls are usable by keyboard and use semantic HTML.
- [ ] No vote values are visible before the host reveals them.
- [ ] Server `error` messages are shown to the user.
- [ ] README or docs are updated if setup, behaviour or structure changed.
- [ ] No frameworks, external dependencies or CDN scripts were added.

## Step 6 — Push and open the PR (approval required)

1. Show the summary from Core Rule 4 and wait for **`approve`**.
2. Push: `git push -u origin <branch>`.
3. Open the PR against the default branch with `gh pr create`, using this body:

```markdown
## Summary
<one or two sentences on what changed and why>

Closes #<n>

## Acceptance criteria
- [x] <criterion 1>
- [x] <criterion 2>

## How to test
1. <steps to verify in a browser>

## Checklist
- [x] Tested manually in a browser (desktop and mobile)
- [x] Keyboard accessible
- [x] Docs updated (or not needed)
```

4. Share the PR link with the user.

## Step 7 — Review and merge

1. Ask a teammate to review. Check status with `gh pr view` and `gh pr checks`.
2. Address review comments with new commits on the same branch, re-running the Step 5 checklist for affected flows. Push again only after approval.
3. Before merging, make sure the `code-review` skill has reviewed the latest changes. If commits were added after the last automated review, run it again and resolve any `blocker` or `major` findings first.
4. Once approved, the user merges (squash merge is recommended to keep one commit per Story). Only run `gh pr merge` if the user explicitly asks, and after **`approve`**.
5. After merge: `git switch <default>`, `git pull --ff-only`, and delete the local branch (`git branch -d <branch>`). The change deploys to GitHub Pages.
