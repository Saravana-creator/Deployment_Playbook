# Testing Strategy: The Quality Blueprint

## Purpose
To provide a clear methodology for prioritizing testing efforts, ensuring that we catch the most critical bugs with the least amount of maintenance overhead.

## The Testing Pyramid

### 1. Unit Tests (70%)
- **Target**: Pure functions, small utilities, isolated components.
- **Speed**: Very fast (ms).
- **Goal**: Verify logic correctness in isolation.

### 2. Integration Tests (20%)
- **Target**: Service interactions, API endpoints, Component groups.
- **Speed**: Medium (seconds).
- **Goal**: Verify that different parts of the system work together correctly.

### 3. E2E (End-to-End) Tests (10%)
- **Target**: Critical user journeys (Login, Checkout).
- **Speed**: Slow (minutes).
- **Goal**: Verify that the entire system works from the user's perspective.

## Risk-Based Testing
Focus your testing efforts where the risk is highest:
- **High Risk**: Payments, Auth, Data Privacy.
- **Medium Risk**: Search, Filters, Profile updates.
- **Low Risk**: About page, Static footer.

## Recommended Practices
- **Test the "What", not the "How"**: Avoid testing implementation details (e.g., private variables). Test the public output/behavior.
- **Maintainable Tests**: If a simple UI change breaks 50 tests, your tests are too fragile.
- **Fast Feedback Loop**: Run unit tests on every save. Run the full suite before every push.

## Common Mistakes
- **The Inverted Pyramid (Ice Cream Cone)**: Having 100 slow E2E tests and zero fast unit tests.
- **100% Coverage Obsession**: Testing trivial things (like getters/setters) instead of complex logic.
- **Flaky Tests**: Allowing tests that fail intermittently to stay in the suite (they destroy trust).

## AI Assistant Instructions
- When asked to "test this," suggest the appropriate level (Unit, Integration, or E2E).
- Automatically check for the "Happy Path," "Edge Cases," and "Error States" in test suggestions.
- Warn against writing E2E tests for simple logic that can be covered by a Unit test.

## Real-World Failure Cases
- **Failure**: A company has 200 E2E tests that take 45 minutes to run. Because they are so slow and flaky, developers stop running them, and a critical bug slips into production.
- **Fix**: Move the logic-heavy tests to Unit/Integration levels and only keep the "Golden Flows" in E2E.

## Best Practices Checklist
- [ ] Testing pyramid followed?
- [ ] Critical paths covered by E2E?
- [ ] Flaky tests quarantined/fixed?

## Final Validation Checklist
- [ ] Is the test suite fast enough for daily development?
- [ ] Do the tests accurately reflect the business requirements?
