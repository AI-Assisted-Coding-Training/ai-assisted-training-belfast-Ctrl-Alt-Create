---
name: implement
description: Fetch a backlog Story, prepare a plan for the user's review, implement the approved work, run an automated Opus code review, and hand off to the pull-request workflow. Use when the user asks to implement a Story or invokes /implement.
---

# Implement a Backlog Story

Take one backlog Story from issue review through implementation and automated code review, then hand off to the `pull-request-workflow` skill for verification and PR preparation.

## Core Rules

1. Implement only one Story per branch. Treat its GitHub issue and acceptance criteria as the source of truth; do not add unrequested features.
2. Never implement before presenting a plan and receiving the user's explicit approval. If the user requests changes to the plan, revise it and ask again.
3. Respect `AGENTS.md` and the backend API contract. Do not assume or change backend behavior.
4. Keep changes scoped to the Story. Do not discard, overwrite, or include unrelated user changes.
5. Do not push, open, edit, or merge a PR in this skill. Hand off to `pull-request-workflow` after implementation, initial verification, and automated code review. That skill owns PR-specific verification and all GitHub write approvals.
6. Never hand off while the automated code review has unresolved `blocker` or `major` findings, unless the user explicitly decides to proceed.

## Step 1 — Fetch the Story

1. Ask for the Story issue number if the user has not provided one.
2. Check that `gh` is installed and authenticated. If not, give friendly setup instructions and wait.
3. Fetch the issue with `gh issue view <number> --json number,title,body,url,state`, using the repository's configured GitHub repository.
4. Summarize the Story title and acceptance criteria. If the issue is closed or has no clear acceptance criteria, stop and resolve that with the user before planning. Suggest the `backlog-assistant` skill if the Story needs refinement.

## Step 2 — Inspect the Repository

1. Read the relevant repository guidance and the code related to the acceptance criteria. Follow the repository's documented architecture and integration contracts.
2. Check the current branch and worktree before proposing code changes. If there are existing changes, do not switch branches or modify them; ask the user how to proceed.
3. Identify the default branch and the expected `story/<number>-<short-kebab-slug>` branch name. If the current branch is not the default branch, stop and ask how to proceed. Do not create or switch branches yet.

## Step 3 — Plan and Get Review

Prepare a concise plan covering:

- The user-visible outcomes from the acceptance criteria
- The relevant areas of the application and the intended change
- Focused tests and required manual browser checks
- Any ambiguity, risk, or dependency that needs a decision

Show the Story title, issue number, acceptance criteria, and plan to the user. Ask them to review it and explicitly approve before proceeding. If requirements or behavior are unclear, ask the user rather than inventing details.

## Step 4 — Create the Story Branch

Only after the user approves the plan:

1. Confirm the worktree is still clean.
2. Switch to the default branch and update it with a fast-forward-only pull.
3. Create `story/<number>-<short-kebab-slug>`. If the branch already exists or any operation cannot safely continue, stop and ask the user instead of overwriting or reusing uncertain work.

## Step 5 — Implement and Verify

1. Implement the approved plan, keeping the changes limited to the Story's acceptance criteria.
2. Run the smallest relevant existing tests or checks. Report failures clearly and resolve failures caused by the changes.
3. Verify each acceptance criterion. Changed user flows must be manually tested in a browser; if browser testing is unavailable, ask the user to perform and confirm it before handoff.
4. Commit the Story changes on the Story branch so the review can compare it with the default branch.
5. Do not push or open a PR here.

## Step 6 — Run the Automated Code Review

Run the `code-review` skill on the Story branch. It launches a read-only Opus subagent to review the changes against the acceptance criteria, `AGENTS.md`, and the backend API contract, then triages and fixes confirmed findings.

- Provide the Story details, branch names, and the tests and checks already run.
- If the review leaves unresolved `blocker` or `major` findings, stop and ask the user how to proceed.
- Keep the review summary for the handoff.

## Step 7 — Hand Off to the PR Workflow

After implementation, initial checks, and the code review, hand off to the `pull-request-workflow` skill in **PR-only continuation** mode. Include:

- Story issue number, URL, title, and acceptance criteria
- The Story branch and default target branch
- A concise summary of the implementation and changed areas
- Tests/checks run and their results
- Which manual browser checks are complete or still need user confirmation
- The code review verdict, findings fixed, and any remaining minor findings

Do not ask the user to repeat ticket selection or implementation. The PR workflow must continue with its PR-only steps and retain its approval gate before pushing or opening a PR.
