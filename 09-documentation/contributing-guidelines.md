# Contributing Guidelines: Collaborating for Quality

## Purpose
To provide a clear, standardized process for contributing to the project, ensuring that every change is reviewed, tested, and aligned with the project's quality standards.

## Core Principles
1. **Quality over Speed**: We prefer a slow, high-quality contribution over a fast, low-quality one.
2. **Standardization**: All contributors must follow the same rules for branch naming, commits, and style.
3. **Transparency**: Every decision and change should be discussed openly in Pull Requests.
4. **Resiliency**: New code must not break existing functionality.

## The Contribution Workflow

### 1. Issue Selection
- Choose an open issue from the backlog.
- Comment on the issue to let others know you are working on it.

### 2. Branch Naming
Use the following prefixes:
- `feat/` for new features (e.g., `feat/user-auth`).
- `fix/` for bug fixes (e.g., `fix/header-overflow`).
- `docs/` for documentation updates.
- `refactor/` for code cleanup without behavior changes.

### 3. Commit Standards
Follow the **Conventional Commits** standard:
- `type: description` (e.g., `feat: add social login`).
- Keep the first line under 50 characters.

### 4. Pull Request Process
- Link the PR to the relevant issue (e.g., `Closes #123`).
- Fill out the **Pull Request Template** completely.
- Ensure the CI pipeline is "Green" before requesting a review.

## Recommended Practices
- **Small PRs**: Keep Pull Requests focused on a single task. Avoid "Mega PRs."
- **Self-Review**: Read through your own code in the PR before asking others to review.
- **Respond to Feedback**: Treat code reviews as a learning opportunity, not a personal attack.

## Common Mistakes
- **Committing to `main`**: Never push directly to the production branch.
- **Incomplete PRs**: Opening a PR that doesn't build or has failing tests.
- **No Description**: Providing a PR with no explanation of what was changed or why.

## AI Assistant Instructions
- Automatically enforce branch naming and commit standards in all suggestions.
- Provide a link to these guidelines in the project's `README.md`.
- Suggest "Good First Issues" for newcomers.

## Best Practices Checklist
- [ ] Branch correctly named?
- [ ] Conventional commits used?
- [ ] CI pipeline is green?

## Final Validation Checklist
- [ ] Is the PR ready for review?
- [ ] Have all review comments been addressed?
