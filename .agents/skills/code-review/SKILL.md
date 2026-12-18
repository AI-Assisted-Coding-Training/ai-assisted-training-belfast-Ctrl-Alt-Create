---
name: code-review
description: Run an automated code review of a Story branch using a read-only Opus subagent before the changes are merged into the default branch. Use after implementing a Story, when the implement skill reaches its review step, or when the user asks to review a Story branch before merging.
---

# Automated Code Review

Review a Story branch's changes with an independent Opus subagent, then triage and resolve its findings before the work moves to a pull request or is merged.

## Core Rules

1. **The reviewer is read-only.** The subagent must not edit files, commit, push, or interact with GitHub. Only the calling agent applies fixes.
2. **Always use Opus.** Launch the reviewer as a code-review subagent with the model set to `claude-opus-5.5`. If that model is unavailable, stop and tell the user; do not silently fall back to another model.
3. **Review only the Story's changes.** Compare the Story branch with the default branch. Do not review or fix unrelated code.
4. **Report high-confidence problems only.** Bugs, acceptance-criteria gaps, and repository-rule violations matter; style preferences and speculative suggestions do not.
5. **Never merge as part of this skill.** Merging remains in `pull-request-workflow` behind its own approval.

## Step 1 — Gather Review Context

Collect the following before launching the reviewer:

- Story issue number, title, URL, and acceptance criteria
- Story branch name, default branch name, and the list of changed files (`git diff --stat <default>...HEAD`)
- The paths of `AGENTS.md` and `docs/api-contract.md`
- Tests and manual checks already run, with their results

If the branch has no changes compared with the default branch, stop and tell the user there is nothing to review.

## Step 2 — Launch the Opus Reviewer

Start one code-review subagent with model `claude-opus-5.5`. Give it a self-contained prompt that includes all context from Step 1 and instructs it to:

1. Read the full diff (`git diff <default>...HEAD`) and the surrounding code it needs to understand the changes.
2. Check each acceptance criterion and state whether the changes satisfy it.
3. Check the changes against `AGENTS.md`, especially:
   - Single HTML file with plain HTML, CSS, and vanilla JavaScript; no frameworks, build tools, external dependencies, or CDN scripts
   - Vote values are never displayed before the host reveals them
   - Server `state` messages replace local state as full snapshots
   - Host-only controls use `hostId` from the latest `state`
   - Server `error` messages are shown to the user
   - Semantic HTML, keyboard-usable controls, and layouts that work on mobile and desktop
4. Check every backend interaction against `docs/api-contract.md`: message shapes, validation rules, and error handling.
5. Look for logic errors, unhandled failure paths, race conditions, and security issues such as unsafe HTML injection.
6. Stay read-only, and return a structured report:
   - **Acceptance criteria:** each criterion marked met, partially met, or not met, with evidence
   - **Findings:** each with severity (`blocker`, `major`, or `minor`), file and location, a description of the problem, and a suggested fix
   - **Verdict:** `approve` when there are no blocker or major findings; otherwise `changes requested`

Wait for the reviewer to finish. Do not run a second reviewer for the same review round.

## Step 3 — Triage and Fix

1. Verify each finding against the code before acting; discard findings that are incorrect, and note why.
2. Fix confirmed `blocker` and `major` findings that are within the Story's scope. If a fix would change agreed behaviour or go beyond the acceptance criteria, ask the user instead of deciding.
3. Fix `minor` findings only when the fix is small and clearly within scope; otherwise list them for the user.
4. Re-run the relevant tests and manual browser checks for any flow that changed.
5. Commit fixes on the Story branch with clear messages that reference the issue.

## Step 4 — Re-review When Needed

If Step 3 fixed any `blocker` or `major` finding, run one more Opus review round (Step 2) on the updated branch. If the second round still reports `blocker` or `major` findings, stop and present them to the user for a decision rather than looping again.

## Step 5 — Report

Give the user a concise summary:

- Final verdict and number of review rounds
- Acceptance criteria status
- Findings fixed, findings dismissed (with reasons), and any remaining minor findings

Return this summary to the calling workflow so it can be included in the PR handoff and PR description.
