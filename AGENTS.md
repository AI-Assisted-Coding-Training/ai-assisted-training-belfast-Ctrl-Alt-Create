## Project context

- This repository is the frontend for Planning Poker, a real-time agile estimation app.
- The backend is a separate WebSocket service. Do not change, mock, or assume backend behaviour beyond what is documented.

## Sources of truth

- Product behaviour: the GitHub backlog (epics, stories, acceptance criteria). Do not add features that are not in the backlog.
- Backend integration: [docs/api-contract.md](docs/api-contract.md). Follow its message shapes, validation rules and error handling exactly.

## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
- Do not add external dependencies or CDN scripts.

## Behaviour rules

- Never display vote values before the host reveals them.
- Treat server `state` messages as full snapshots: replace local state, do not merge.
- Use `hostId` from the latest `state` to decide host-only controls; the server remains the authority.
- Show server `error` messages to the user rather than failing silently.

## Quality

- Use semantic HTML and make all controls usable by keyboard.
- Layouts must work on both mobile and desktop.
- Verify changed user flows manually in a browser before considering work done.

## Working style

- Keep changes focused on the current story.
- Update the README or docs when setup, behaviour or structure changes.
