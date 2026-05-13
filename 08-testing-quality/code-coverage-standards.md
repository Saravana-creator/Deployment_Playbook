# Code Coverage Standards: Measuring Quality

## Purpose
To provide a quantitative measure of how much of our codebase is exercised by automated tests, ensuring that critical logic is never left untested.

## Core Principles
1. **Meaningful Coverage**: 80% coverage on complex logic is better than 100% coverage on boilerplate.
2. **Quality Gates**: Prevent merging code that reduces the overall coverage percentage.
3. **Transparency**: Coverage reports should be visible in every PR.
4. **Not a Target, a Tool**: Use coverage to find "untested paths," not just to hit a number.

## Recommended Coverage Tiers

### 1. Critical Logic (Services / Utils)
- **Target**: 90% - 100%.
- Includes: Calculations, Permission checks, Data transformations.

### 2. Controllers / Routers
- **Target**: 70% - 80%.
- Focus: Successful request handling and error branching.

### 3. UI Components
- **Target**: 60% - 70%.
- Focus: Conditional rendering and user event handlers.

## Recommended Tools
- **Vitest/Jest Coverage**: Use the built-in `--coverage` flag (uses `v8` or `istanbul`).
- **Codecov / SonarQube**: For visualizing coverage trends in PRs.

## Recommended Practices
- **Exclude Boilerplate**: Exclude configuration files, types, and third-party libraries from coverage reports.
- **Branch Coverage**: Aim for high branch coverage (if/else paths), not just line coverage.
- **Fail the Build**: Configure your CI pipeline to fail if coverage drops below the threshold.

## Common Mistakes
- **Gaming the System**: Writing "garbage tests" just to increase the percentage.
- **Ignoring Low Coverage**: Allowing critical files to have 0% coverage because the "average" is high.
- **Testing the Framework**: Testing that `useState` works (Waste of time).

## AI Assistant Instructions
- Automatically suggest adding a `coverage` script to `package.json`.
- When reviewing a PR, look for large blocks of untested logic.
- Provide a `vitest.config.ts` or `jest.config.js` template with coverage thresholds.

## Real-World Failure Cases
- **Failure**: A "Refund Logic" function has 50% coverage. A new developer adds a condition that accidentally doubles the refund amount, and because that path was untested, the bug is merged.
- **Fix**: Set a strict 95% coverage threshold for the "Billing" and "Payments" directories.

## Best Practices Checklist
- [ ] Thresholds enforced in CI?
- [ ] Branch coverage prioritized?
- [ ] Boilerplate excluded from reports?

## Final Validation Checklist
- [ ] Is the coverage report accurate and up to date?
- [ ] Are all critical business rules tested?
