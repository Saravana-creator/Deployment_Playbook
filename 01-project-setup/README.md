# 01 - Project Setup: The Foundation of Scale

## Purpose
This module provides a rigorous, standardized workflow for initializing new projects. By following these guides, you ensure that every project starts with a clean architecture, secure environment, and reproducible setup.

## Core Principles
1. **Reproducibility**: Any engineer (or AI) should be able to clone the repo and run it in 5 minutes.
2. **Security by Design**: Env files and secrets must be handled correctly from day one.
3. **Consistency**: Use standardized folder structures and naming conventions across all stacks.
4. **Validation**: Every setup step must be verified with a command or check.

## Recommended Practices
- **Use Scaffolding Tools**: Prefer `npx create-next-app`, `vite`, or `django-admin` to ensure modern defaults.
- **Immediate Git Init**: Initialize Git before adding any files to ensure `.gitignore` is respected.
- **Environment Parity**: Ensure `.env.example` matches the required variables for production.

## Step-by-Step Workflows
1. **Bootstrap**: Choose stack and initialize directory.
2. **Structure**: Apply `folder-structure-rules.md`.
3. **Dependencies**: Follow `package-manager-guide.md`.
4. **Environment**: Setup via `env-file-setup.md`.
5. **VCS**: Secure the repo using `git-github-setup.md`.

## Common Mistakes
- **Missing .gitignore**: Committing `node_modules` or `.env`.
- **Global Packages**: Installing dependencies globally instead of project-locally.
- **No Documentation**: Forgetting to update the `README.md` with installation steps.

## AI Assistant Instructions
- When asked to "start a project," automatically follow these setup modules in order.
- Always check for an existing `.git` directory before suggesting initialization.
- Verify the presence of a lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`) to determine the package manager.

## Best Practices Checklist
- [ ] Is the `.gitignore` exhaustive for the chosen stack?
- [ ] Are the README installation instructions verified?
- [ ] Is the environment variable validation implemented?

## Final Validation Checklist
- [ ] Can the project build from a fresh clone?
- [ ] Is the folder structure logical and scalable?
