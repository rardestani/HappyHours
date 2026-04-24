# Constitution Files Summary

This summary explains how to write the top-level project context files that guide coding agents.

## What these files are

Files such as `CLAUDE.md`, `AGENTS.md`, or `GEMINI.md` serve the same general purpose:
- They provide durable project context to the agent
- They explain how the project should be built
- They reduce drift between sessions

Different tools may prefer different filenames, but the idea is the same.

## What should go inside

These files should capture the project constitution: the stable, high-level context the agent should know before working on features.

Recommended sections:

### 1. Mission
Include:
- Why the product exists
- Who it is for
- Main goals
- Scope and non-goals
- Important product constraints

Example:
- "This app helps small teams track tasks without the complexity of enterprise project tools."
- "Target users are teams of 3-20 people."
- "The MVP focuses on task creation, assignment, and status tracking."

### 2. Tech Stack
Include:
- Frontend and backend technologies
- Database choice
- Key architecture decisions
- Constraints and standards
- Important tradeoffs

Example:
- "Frontend uses React with TypeScript."
- "Backend uses Node.js and Express."
- "Database is SQLite for fast setup and simple deployment."
- "Prefer maintainability over premature optimization."

### 3. Roadmap
Include:
- Planned feature phases
- Implementation order
- Small milestones
- Notes on what should come next

Example:
- "Phase 1: project setup and homepage."
- "Phase 2: task CRUD."
- "Phase 3: authentication."

## Writing tips

- Focus on the `what` and `why`, not low-level code details
- Be explicit about constraints the agent should not invent
- Keep the file durable and reusable across sessions
- Update it when product direction or engineering standards change
- Store it in Git so changes are tracked over time

## Practical note

Some teams keep all constitution content in one top-level file such as `AGENTS.md`.
Other teams split it into files such as:
- `specs/mission.md`
- `specs/tech-stack.md`
- `specs/roadmap.md`

Both are valid. The important thing is that the project-level decisions are written down and versioned.
