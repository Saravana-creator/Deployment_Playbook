# Git & GitHub Setup: Version Control Excellence

## Purpose
To establish a professional version control workflow that ensures code integrity, facilitates collaboration, and maintains a clean, searchable history.

## Core Principles
1. **Atomic Commits**: Each commit should do one thing and one thing only.
2. **Descriptive History**: Commit messages must explain "why," not just "what."
3. **Protected Main**: Never commit directly to the `main` or `master` branch.
4. **Code Review**: Every change must go through a Pull Request (PR).

## Recommended Workflow: GitHub Flow
1. **Branch**: Create a feature branch from `main` (`feature/add-login`).
2. **Commit**: Make small, logical commits.
3. **PR**: Open a Pull Request for review.
4. **Merge**: Once approved, merge into `main` and delete the branch.

## Commit Message Standards
Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat`: A new feature.
- `fix`: A bug fix.
- `docs`: Documentation changes.
- `refactor`: Code change that neither fixes a bug nor adds a feature.
- `chore`: Updating build tasks, package manager configs, etc.

**Format**: `<type>(scope): <description>`
Example: `feat(auth): add JWT token refresh logic`

## Repository Protection Rules
- **Require PR Reviews**: Minimum of 1 approval.
- **Require Status Checks**: All tests/linting must pass.
- **Dismiss Stale Reviews**: When new commits are pushed.
- **Restrict Pushes**: Only authorized users/services.

## Step-by-Step Setup
1. **Initialize**: `git init`.
2. **Ignore**: Create an exhaustive `.gitignore`.
3. **Remote**: `git remote add origin <url>`.
4. **Structure**: Create `main` and `develop` (if using GitFlow).
5. **README**: Add a professional `README.md` before the first commit.

## Common Mistakes
- **Giant Commits**: "Updated 50 files" in one commit.
- **Commit Messages**: "Fixed stuff" or "Saving work."
- **Sensitive Data**: Committing `.env` or `node_modules`.
- **Merge Commits**: Creating "spaghetti" history (use `rebase` or `squash merge`).

## AI Assistant Instructions
- Always suggest creating a new branch for a new feature.
- Draft commit messages following the Conventional Commits standard.
- Before a final push, check if the user wants to squash their commits.

## Best Practices Checklist
- [ ] Conventional Commits followed?
- [ ] Feature branches used?
- [ ] `.gitignore` configured correctly?

## Final Validation Checklist
- [ ] Is the branch name descriptive?
- [ ] Are there no large binary files committed?
- [ ] Is the main branch protected?
