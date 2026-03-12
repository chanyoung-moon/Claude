# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working with this repository.

## Project Overview

**Name:** Claude
**Purpose:** Claude test repository (클로드 테스트 목적)
**Status:** Initial / early-stage project

This repository was created to test and experiment with Claude-related workflows. It is currently in its initial state with no source code beyond a README.

---

## Repository Structure

```
/
├── README.md       # Project overview (Korean: Claude test purpose)
└── CLAUDE.md       # This file — AI assistant guidance
```

As the project grows, this file should be updated to reflect the actual structure.

---

## Git Workflow

### Branches

- All Claude-driven work must be done on branches prefixed with `claude/` and suffixed with the relevant session ID.
- Example: `claude/claude-md-mmmttrdcfwauq9f7-2mlG9`
- Never push directly to `main` or `master` without explicit permission.

### Commits

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add authentication module").
- One logical change per commit.
- Never skip pre-commit hooks (`--no-verify`).

### Push

Always use the `-u` flag when pushing a new branch:

```bash
git push -u origin <branch-name>
```

If a push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Conventions

Since this project has no codebase yet, the following conventions should be established when source code is added:

### General

- Keep the repository structure flat and simple until complexity demands otherwise.
- Document any non-obvious decisions in comments or this CLAUDE.md.
- Prefer editing existing files over creating new ones unless clearly necessary.

### Language & Tooling

No language or framework has been selected yet. When one is chosen:

1. Update this CLAUDE.md with the language, framework, and runtime version.
2. Add a dependency manifest (e.g., `package.json`, `requirements.txt`, `go.mod`).
3. Add a `.gitignore` appropriate for the chosen stack.
4. Add build, test, and lint scripts and document them in the **Commands** section below.

---

## Commands

No build system is configured yet. This section will be populated once a technology stack is chosen.

### Typical commands to add:

```bash
# Install dependencies
<install command>

# Run development server
<dev command>

# Run tests
<test command>

# Lint / format
<lint command>

# Build for production
<build command>
```

---

## Environment Variables

No environment variables are required at this time. When they are needed:

- Add a `.env.example` file listing all required variables with placeholder values.
- Never commit `.env` files with real secrets.
- Document each variable here with its purpose and expected format.

---

## Key Conventions for AI Assistants

1. **Read before editing.** Always read a file before modifying it.
2. **Minimal changes.** Only change what is necessary to fulfill the request. Avoid unsolicited refactoring.
3. **No security vulnerabilities.** Sanitize all user input; never introduce XSS, SQL injection, command injection, or other OWASP Top 10 issues.
4. **No unnecessary files.** Do not create files unless they are strictly required.
5. **No emojis** unless explicitly requested.
6. **Branch discipline.** All changes must land on the designated `claude/` branch, never on `main`.
7. **Ask before destructive actions.** Confirm before running `rm -rf`, force-push, `git reset --hard`, or any other irreversible operation.
8. **Commit and push when done.** After completing an implementation task, commit with a clear message and push to the designated branch.

---

## Updating This File

This CLAUDE.md should be updated whenever:

- A technology stack or framework is chosen.
- New build, test, or lint commands are established.
- New environment variables are introduced.
- The directory structure changes significantly.
- New code conventions are agreed upon.
