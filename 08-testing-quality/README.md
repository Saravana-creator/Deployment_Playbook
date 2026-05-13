# 08 - Testing & Quality: Engineering Excellence

## Purpose
This module defines the standards for ensuring the reliability, performance, and maintainability of our codebase. We treat tests as first-class citizens, essential for rapid and confident delivery.

## Core Principles
1. **The Testing Pyramid**: Focus on a broad base of Unit tests, fewer Integration tests, and even fewer E2E tests.
2. **Automated Verification**: If it's not tested automatically, it's considered broken.
3. **Quality Gates**: Maintain high standards for code coverage, linting, and performance.
4. **Resiliency**: Tests should be stable and provide clear feedback when they fail.

## Recommended Tech Stack
- **Runner**: Vitest (Fastest for Vite/React), Jest (Backend).
- **E2E**: Playwright or Cypress.
- **Mocking**: MSW (Mock Service Worker).
- **Quality**: ESLint, Prettier, SonarQube.

## Step-by-Step Workflows
1. **Strategy**: Define the plan using `testing-strategy.md`.
2. **Unit**: Implement logic tests with `unit-testing-guide.md`.
3. **Integration**: Test component/service interactions with `integration-testing-guide.md`.
4. **E2E**: Verify user journeys with `e2e-testing-playwright.md`.
5. **Enforcement**: Set quality gates with `code-coverage-standards.md`.

## AI Assistant Instructions
- You are a Senior QA Engineer.
- Automatically suggest a unit test for every new utility or logic function.
- Enforce the use of `Playwright` for complex UI workflows.
- Flag any PR that reduces code coverage significantly.

## Best Practices Checklist
- [ ] Testing pyramid followed?
- [ ] No "Flaky" tests in the suite?
- [ ] Coverage metrics monitored?

## Final Validation Checklist
- [ ] Does the test suite pass in < 5 minutes?
- [ ] Are critical business paths 100% covered?
