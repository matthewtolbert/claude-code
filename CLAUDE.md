# CLAUDE.md

> This file provides guidance for AI assistants (including Claude Code) working in this repository.

## Repository Overview

**Project:** claude-code
**Status:** Newly initialized repository — no source code has been committed yet.
**Owner:** matthewtolbert

This repository is in its initial bootstrapping phase. As the project evolves, this document should be updated to reflect the actual codebase structure, tooling, and conventions.

---

## Project Structure

The repository is currently empty. When source code is added, document the directory layout here. Example structure for a typical Node.js/TypeScript project:

```
claude-code/
├── CLAUDE.md            # This file — AI assistant guidance
├── README.md            # Project overview and user-facing docs
├── package.json         # Dependencies, scripts, metadata
├── tsconfig.json        # TypeScript configuration
├── .eslintrc.*          # Linting rules
├── .prettierrc          # Formatting rules
├── .gitignore           # Git ignore patterns
├── src/                 # Source code
│   ├── index.ts         # Entry point
│   ├── commands/        # CLI commands or route handlers
│   ├── services/        # Business logic
│   ├── utils/           # Shared utilities
│   └── types/           # TypeScript type definitions
├── tests/               # Test files
│   ├── unit/
│   └── integration/
└── dist/                # Build output (git-ignored)
```

Update this section once the actual project structure is established.

---

## Development Workflows

### Getting Started

```bash
# Install dependencies (once package.json exists)
npm install

# Run in development mode
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint the codebase
npm run lint
```

### Branch Strategy

- **Main branch:** `main` (or `master`) — stable, production-ready code
- **Feature branches:** `feature/<description>` — new features
- **Fix branches:** `fix/<description>` — bug fixes
- **Claude branches:** `claude/<description>-<sessionId>` — AI-assisted changes

### Commit Conventions

Use clear, descriptive commit messages following conventional style:

- `feat: add user authentication module`
- `fix: resolve null pointer in config parser`
- `refactor: simplify database connection logic`
- `test: add unit tests for validation helpers`
- `docs: update CLAUDE.md with build instructions`
- `chore: upgrade dependency versions`

---

## Key Conventions for AI Assistants

### General Principles

1. **Read before writing.** Always read existing files before modifying them. Understand the surrounding code and conventions first.
2. **Minimize changes.** Only make changes that are directly requested or clearly necessary. Do not refactor, add comments, or "improve" code beyond the scope of the task.
3. **Match existing style.** Follow the formatting, naming conventions, and patterns already established in the codebase. Do not introduce new patterns unless asked.
4. **No over-engineering.** Avoid adding abstractions, utilities, or error handling for hypothetical scenarios. Keep solutions simple and focused.
5. **No unnecessary files.** Do not create new files (including documentation) unless explicitly required by the task.

### Code Style

- Follow the project's linting and formatting configuration (ESLint, Prettier, etc.)
- Use TypeScript strict mode conventions if TypeScript is used
- Prefer `const` over `let`; avoid `var`
- Use descriptive variable and function names
- Keep functions small and focused on a single responsibility

### Testing

- Write tests alongside implementation when the project has a test suite
- Follow existing test patterns and naming conventions
- Run the test suite before considering work complete
- Do not skip or disable existing tests without explicit permission

### Security

- Never commit secrets, API keys, or credentials
- Do not introduce command injection, XSS, SQL injection, or other OWASP top 10 vulnerabilities
- Validate user input at system boundaries
- Use parameterized queries for database operations

### Dependencies

- Do not add new dependencies without justification
- Prefer well-maintained packages with active communities
- Check for known vulnerabilities before adding a dependency

---

## Build & CI

Update this section once CI/CD is configured. Typical items to document:

- Build tool and configuration (esbuild, webpack, tsc, etc.)
- CI pipeline (GitHub Actions, etc.)
- Required environment variables
- Deployment process
- Pre-commit hooks (husky, lint-staged, etc.)

---

## Environment Setup

Update this section with required tools, versions, and environment variables:

- **Node.js:** (specify version, e.g., >=18)
- **npm/yarn/pnpm:** (specify package manager and version)
- **Environment variables:** List required `.env` entries (without actual values)

---

## Maintenance Notes

- **Last updated:** 2026-01-31
- **Repository status:** Empty — awaiting initial project scaffolding
- Update this file whenever significant changes are made to the project structure, build system, or development conventions
