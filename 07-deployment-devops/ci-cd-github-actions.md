# CI/CD with GitHub Actions: Automated Pipelines

## Purpose
To provide a robust, automated workflow that tests, lints, and deploys code on every push, ensuring that the main branch is always stable and production-ready.

## Core Principles
1. **Fail Early**: Run linting and unit tests first. If they fail, stop the pipeline.
2. **Reproducible Environment**: Use a consistent runner environment (e.g., `ubuntu-latest`).
3. **Secret Management**: Never hardcode keys; use **GitHub Secrets**.
4. **Environment Protection**: Require approval before deploying to production.

## Recommended Workflow (Standard Node.js)
Create `.github/workflows/main.yml`:
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Use Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm run lint
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Vercel/Railway
        run: # Deployment command here
```

## Recommended Practices
- **Cache Node Modules**: Use the `cache` option in `setup-node` to speed up builds.
- **Matrix Builds**: Test against multiple Node.js versions or OS types if building a library.
- **Artifacts**: Save build artifacts (e.g., coverage reports) to inspect later.

## Common Mistakes
- **No Test Step**: Deploying code that "built successfully" but is logically broken.
- **Exposing Secrets**: Using `echo $SECRET` in a script (it will be masked, but it's bad practice).
- **Infinite Loops**: A workflow that commits back to the same branch, triggering itself again.

## AI Assistant Instructions
- Automatically suggest a GitHub Actions workflow for every new repository.
- Include "Lint" and "Test" jobs by default.
- Warn against using the `latest` tag for actions (use a specific version like `@v3`).

## Real-World Failure Cases
- **Failure**: A developer pushes a bug that breaks the login page. Because there was no automated testing in the CI/CD pipeline, the bug went straight to production.
- **Fix**: Implement a "Critical Path" test suite that runs on every PR.

## Best Practices Checklist
- [ ] Tests and Linting run before deployment?
- [ ] GitHub Secrets used for all keys?
- [ ] Node modules cached for speed?

## Final Validation Checklist
- [ ] Does the pipeline turn "Green" on a successful push?
- [ ] Does it fail correctly when a test is broken?
