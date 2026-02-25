# CLAUDE.md

## Project Overview

**testClaude** — A new repository owned by `duazza`. This project is in its initial stage with foundational setup only.

- **Repository**: duazza/testClaude
- **Primary branch**: `master`

## Repository Structure

```
.
├── CLAUDE.md       # AI assistant instructions and project conventions
└── README.md       # Project overview
```

## Development Setup

### Prerequisites

No dependencies have been configured yet. Update this section as the project evolves (e.g., language runtime, package manager, build tools).

### Getting Started

```sh
git clone <repo-url>
cd testClaude
```

## Common Commands

<!-- Update this section as build/test/lint tooling is added -->

| Task   | Command |
|--------|---------|
| Build  | _TBD_   |
| Test   | _TBD_   |
| Lint   | _TBD_   |
| Format | _TBD_   |

## Code Style & Conventions

- Keep commits small and focused with clear, descriptive messages.
- Prefer editing existing files over creating new ones to avoid file bloat.
- Do not commit files containing secrets (`.env`, credentials, API keys).
- Write simple, readable code — avoid over-engineering and premature abstractions.

## Git Workflow

- The default branch is `master`.
- Feature branches should use descriptive names (e.g., `feature/add-auth`, `fix/login-bug`).
- Push with `git push -u origin <branch-name>`.
- Write commit messages that explain **why**, not just **what**.

## AI Assistant Guidelines

- Read files before modifying them.
- Do not add comments, docstrings, or type annotations to unchanged code.
- Avoid introducing unnecessary dependencies or abstractions.
- Run all available tests and linting before considering work complete.
- When a build/test/lint pipeline is added, always verify changes pass before committing.
