# Linting & Formatting: Consistent Codebase

## Purpose
To ensure that all code follows a unified style and avoids common pitfalls through automated linting (ESLint) and formatting (Prettier).

## Core Principles
1. **Zero Discussion**: Don't waste time debating style in PRs. Let the tools decide.
2. **Automated Enforcement**: Run linting and formatting on every commit and in the CI pipeline.
3. **No Warnings**: Fix all warnings or disable them explicitly with a justification.
4. **Consistency**: Use the same configuration across all projects in the repository.

## Recommended Tools

### 1. ESLint (Code Quality)
- Use `eslint-config-airbnb` or `eslint-config-next` as a base.
- Add plugins for **React Hooks**, **TypeScript**, and **Security**.

### 2. Prettier (Code Style)
- **Semi**: true
- **SingleQuote**: true
- **TrailingComma**: all
- **PrintWidth**: 80-100

## Recommended Practices
- **Pre-commit Hooks**: Use `husky` and `lint-staged` to run linting on only the changed files before every commit.
- **Auto-fix on Save**: Configure VS Code to "Fix all lint errors on save."
- **Consistent Import Order**: Use `eslint-plugin-simple-import-sort` to keep imports organized.

## Common Mistakes
- **Ignoring Lint Warnings**: Letting warnings pile up until the logs are unreadable.
- **Manual Formatting**: Fighting the auto-formatter instead of configuring it correctly.
- **Conflicting Rules**: Having ESLint and Prettier fight over the same rule (use `eslint-config-prettier` to fix).

## AI Assistant Instructions
- Automatically suggest adding `.eslintrc.json` and `.prettierrc` to all new projects.
- Use the provided style rules for all generated code.
- Suggest "Husky" for ensuring team-wide compliance.

## Real-World Failure Cases
- **Failure**: Two developers have different editor settings. Every time they edit the same file, the entire file shows up as "changed" in Git because of whitespace differences, making PR reviews impossible.
- **Fix**: Implement a project-wide Prettier configuration that enforces the same style for everyone.

## Best Practices Checklist
- [ ] ESLint and Prettier configured?
- [ ] Pre-commit hooks active?
- [ ] Import order standardized?

## Final Validation Checklist
- [ ] Does `npm run lint` pass with zero errors?
- [ ] Is all code correctly formatted?
