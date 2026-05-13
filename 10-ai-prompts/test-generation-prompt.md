# Test Generation Prompt: Comprehensive Verification

## Purpose
To provide a structured prompt that ensures the AI generates high-quality, comprehensive tests that cover the "Happy Path," "Edge Cases," and "Error States" of any given code block.

## The Prompt Template

```markdown
**Persona**: You are a Senior QA Automation Engineer specializing in [Vitest/Jest/Playwright].

**Situation**: I need to ensure high test coverage for the following code: [PASTE THE CODE]

**Goal**: Generate a comprehensive test suite that covers:
1. **The Happy Path**: Standard successful execution.
2. **Edge Cases**: Null values, empty strings, extremely large numbers, etc.
3. **Error States**: How the code handles invalid input or downstream failures.
4. **Boundary Conditions**: The exact limits of the logic (e.g., if total == 100).

**Requirements**:
- Follow the **AAA Pattern** (Arrange, Act, Assert).
- Use descriptive test names.
- Mock all external dependencies (APIs, Database) using [MSW/vi.mock].

**Output**: Provide the full test file code and instructions on how to run it.
```

## Recommended Practices
- **Provide the Interface**: If the code is TypeScript, ensure the AI knows the types/interfaces involved.
- **Specific Coverage Target**: Ask the AI to "Ensure we have 100% branch coverage for this specific function."
- **Mock Data**: Ask the AI to generate a "Test Data Factory" for creating consistent mock objects.

## Common Mistakes
- **Testing Constants**: Wasting time testing simple data structures.
- **Vague Assertions**: Asking the AI to "check if it works" instead of "assert that the return value is an array of length 5."
- **Over-Mocking**: Mocking the logic you are supposed to be testing.

## AI Assistant Instructions
- Automatically suggest a unit test for every new exported function or component.
- Always include an "Error Case" in the test suite.
- Use `data-testid` in Playwright/E2E test suggestions.

## Best Practices Checklist
- [ ] AAA pattern followed?
- [ ] Edge cases covered?
- [ ] External dependencies mocked?

## Final Validation Checklist
- [ ] Do the generated tests pass?
- [ ] Do they accurately identify bugs in the code?
