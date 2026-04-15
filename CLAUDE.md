# CLAUDE.md

## Repository Overview

This is the `maxipascal/Test` repository on GitHub. It is currently in its initial setup phase with no application code yet — only this guidance file exists.

## Project Structure

```
.
├── .git/              # Git repository metadata
└── CLAUDE.md          # This file — guidance for AI assistants
```

As the project grows, source code and configuration files will be added here. Update this section to reflect new directories and files as they are introduced.

## Development Workflow

### Branch Strategy

- **Default branch**: There is no `main` branch yet. The initial commit lives on feature branches.
- Feature branches use the naming convention `claude/<description>` or `feature/<description>`, `fix/<description>`.
- All development work should happen on feature branches, not directly on the default branch.

### Getting Started

```bash
git clone https://github.com/maxipascal/Test.git
cd Test
```

### Commits

- Write clear, concise commit messages that explain **why** a change was made
- Keep commits focused on a single logical change
- Do not amend published commits — create new commits instead

### Pull Requests

- Create PRs from feature branches into the default branch
- Keep PRs focused and reviewable
- Include a summary and test plan in the PR description

## Conventions

### Code Style

- Follow the conventions of whichever language/framework is adopted in this project
- Prefer readability and simplicity over cleverness
- Do not add unnecessary abstractions, comments, or type annotations to unchanged code

### File Organization

- Keep the repository root clean — only top-level config files belong here
- Organize source code into well-named directories as the project grows

## For AI Assistants

- **Read before writing**: Always read existing code before proposing changes
- **Minimal changes**: Do not add unnecessary files, comments, or abstractions beyond what is requested
- **Match existing style**: Follow the patterns and conventions already established in the codebase
- **Test changes**: Verify that changes work before reporting them as complete
- **Keep this file current**: When the repository structure or workflows change, update this file to reflect the current state
- **No speculative code**: Do not add error handling, feature flags, or abstractions for hypothetical future requirements
- **Security**: Do not introduce vulnerabilities (injection, XSS, etc.) and do not commit secrets or credentials
