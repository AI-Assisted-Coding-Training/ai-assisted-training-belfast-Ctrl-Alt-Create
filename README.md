# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

While another player is choosing, the host can use **Copy power-up** and paste the reminder into team chat. It sends nothing automatically. Each non-voter gets a private reminder after 60 seconds, with an arcade chime unless muted.

After reveal, **Perfect sync** means all submitted estimates match; **Split deck** invites discussion when they differ. The result shows participation and requires at least two estimates.

The arcade mascot dances and cheers on matching estimates, or playfully faints on a split. A gap of three or more deck steps (such as 2 to 8) adds slow motion and stars. The caption stays visible without speech support. Sound off silences the cheer, and reduced motion uses still poses.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Project structure

| Path | Contents |
|---|---|
| `index.html` | Self-contained room creation, joining, private Fibonacci voting, live participant list, host-controlled vote reveal, new-round reset, private 60-second vote reminder, and game-style theme with optional in-browser sound effects. Open in a browser to preview locally. |
| `.github/workflows/pages.yml` | GitHub Pages deployment workflow |
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

Every push to `main` publishes only `index.html` to [GitHub Pages](https://ai-assisted-coding-training.github.io/ai-assisted-training-belfast-Ctrl-Alt-Create/). No build step is needed.

Set **Settings → Pages → Source** to **GitHub Actions**. To redeploy manually, select **Actions → Deploy to GitHub Pages → Run workflow** and choose `main`. Other branches cannot deploy through this workflow.

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
- Work one Story per branch and pull request. Ask the agent to run the `pull-request-workflow` skill to go from branch to merged PR.
