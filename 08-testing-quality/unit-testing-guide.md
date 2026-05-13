# Unit Testing Guide: Logic Isolation

## Purpose
To provide a standard for writing fast, independent, and precise unit tests that verify the smallest units of logic in the application.

## Core Principles
1. **Isolated**: A unit test should never touch the network, file system, or database.
2. **Deterministic**: Given the same input, it must always produce the same output.
3. **Fast**: Hundreds of unit tests should run in a few seconds.
4. **Readable**: The test should serve as documentation for how the code is supposed to work.

## The AAA Pattern
- **Arrange**: Set up the initial state and inputs.
- **Act**: Call the function or render the component.
- **Assert**: Verify that the result matches expectations.

## Recommended Implementation (Vitest/Jest)
```typescript
describe('calculateDiscount', () => {
  it('should apply 10% discount for orders over $100', () => {
    // Arrange
    const price = 120;
    
    // Act
    const result = calculateDiscount(price);
    
    // Assert
    expect(result).toBe(108);
  });

  it('should throw an error for negative prices', () => {
    expect(() => calculateDiscount(-10)).toThrow('Invalid price');
  });
});
```

## Recommended Practices
- **Test Edge Cases**: Zeros, nulls, empty strings, extremely large numbers.
- **One Assertion per Test**: (Ideally) to make it clear why a test failed.
- **Mock Dependencies**: Use `vi.mock()` or `jest.mock()` to replace complex objects with simple mocks.

## Common Mistakes
- **Testing Constants**: `expect(PI).toBe(3.14)` (Waste of time).
- **Brittle Tests**: Testing private methods that change frequently.
- **Too Much Mocking**: Mocking so much that you're no longer testing anything real.

## AI Assistant Instructions
- Automatically generate unit tests for any exported pure function.
- Include a "Failure Case" (e.g., invalid input) for every "Success Case."
- Suggest using `describe.each` for testing multiple input/output pairs.

## Real-World Failure Cases
- **Failure**: A "Calculate Tax" function has a bug where it rounds down incorrectly for specific cent values. Because there was no unit test for those edge cases, the company loses thousands in small accounting errors.
- **Fix**: Add a unit test suite covering a wide range of boundary values for the tax calculation.

## Best Practices Checklist
- [ ] AAA pattern followed?
- [ ] Edge cases (null/empty) covered?
- [ ] No external I/O (DB/API) in tests?

## Final Validation Checklist
- [ ] Are tests fast (< 100ms per test)?
- [ ] Do test names describe the business requirement?
