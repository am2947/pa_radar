# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Project Overview

**Repository:** `am2947/pa_radar`
**Status:** Fresh repository — no source code has been committed yet.

> This CLAUDE.md was generated when the repository was empty. Update this file as the project grows to reflect actual architecture, conventions, and workflows.

## Repository State

As of initial setup, this repository contains no source code, configuration files, or documentation beyond this file. When content is added, update the sections below to accurately reflect:

- The language(s) and framework(s) in use
- Directory structure and module organization
- How to install dependencies and run the project
- How to run tests and linters
- Commit and branching conventions

## Git Conventions

### Branching

- Feature branches follow the pattern `claude/<description>-<session-id>`
- Push to the correct feature branch; never push directly to `main` or `master` without review
- Always push with tracking: `git push -u origin <branch-name>`

### Commits

- Write clear, imperative commit messages (e.g., `Add user authentication module`)
- Keep commits focused on a single logical change
- Reference issues or task IDs in commit messages where applicable

## Development Workflow (Template)

Fill in the following once the project is bootstrapped:

### Prerequisites

```
# List required tools, runtimes, and versions here
# e.g., Python 3.11+, Node 20+, Docker, etc.
```

### Setup

```bash
# Clone and install dependencies
# e.g.:
# python -m venv .venv && source .venv/bin/activate
# pip install -r requirements.txt
```

### Running the Project

```bash
# Command to start the application
```

### Running Tests

```bash
# Command to run the test suite
```

### Linting / Formatting

```bash
# Commands for code style checks
```

## Code Conventions (Template)

Document language-specific conventions here as they are established:

- **Style guide:** (e.g., PEP 8, Airbnb JS, Google Java Style)
- **Formatter:** (e.g., Black, Prettier, gofmt)
- **Linter:** (e.g., Ruff, ESLint, Clippy)
- **Type checking:** (e.g., mypy, TypeScript strict mode)

## Environment Variables

List required environment variables here as they are introduced:

```
# Example:
# DATABASE_URL=...
# API_KEY=...
```

Store secrets in a `.env` file (never commit it). Provide a `.env.example` with placeholder values.

## Architecture Notes (Template)

As the project grows, document key architectural decisions here:

- High-level system design
- External services and integrations
- Data models and storage
- API design (REST, GraphQL, gRPC, etc.)
- Background jobs or async processing

## Key Files and Directories (Template)

Update this table once source code is present:

| Path | Purpose |
|------|---------|
| *(to be added)* | *(to be added)* |

## AI Assistant Guidelines

When working in this repository:

1. **Read before editing** — always read a file before modifying it.
2. **Stay focused** — only make changes directly required by the task; avoid scope creep.
3. **Follow established conventions** — match the style, patterns, and idioms already in the codebase.
4. **No unnecessary files** — prefer editing existing files over creating new ones.
5. **Test your changes** — run the test suite and linter before committing.
6. **Update this file** — if you discover conventions or workflows not documented here, add them.
7. **Security** — never commit secrets, credentials, or sensitive data. Validate all external inputs.
