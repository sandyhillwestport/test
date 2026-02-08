# CLAUDE.md

This file provides guidance for AI assistants (such as Claude) working in this repository.

## Repository Overview

- **Repository**: sandyhillwestport/test
- **Status**: Newly initialized project

## Development Workflow

### Git Conventions

- Use descriptive commit messages that explain *why* a change was made, not just *what* changed
- Keep commits focused — one logical change per commit
- Branch naming: use `feature/`, `fix/`, `docs/` prefixes as appropriate

### Getting Started

This repository is in its initial state. When code is added:

1. Check for a `README.md` for project-specific setup instructions
2. Look for build configuration files (`package.json`, `pyproject.toml`, `Cargo.toml`, `Makefile`, etc.) to determine the tech stack
3. Run any available linters and tests before committing

## Conventions for AI Assistants

- **Read before editing**: Always read a file before modifying it
- **Minimize changes**: Only change what is directly needed for the task at hand
- **Respect existing patterns**: Follow the coding style, naming conventions, and architecture already present in the codebase
- **Run checks**: Execute linters, formatters, and tests after making changes to verify correctness
- **No unnecessary files**: Do not create documentation or configuration files unless explicitly requested
- **Security**: Never commit secrets, credentials, or `.env` files
