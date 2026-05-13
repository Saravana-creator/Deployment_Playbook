# Code Refactor Prompt: Clean Code Evolution

## Purpose
To provide a structured prompt that allows the AI to improve the quality of existing code (DRY, SOLID, Performance) without changing its external behavior.

## The Prompt Template

```markdown
**Persona**: You are a Lead Software Architect specializing in Clean Code and SOLID principles.

**Situation**: I have a piece of code that [DESCRIBE THE PROBLEM, e.g., is becoming too large and hard to maintain].

**Relevant Code**: [PASTE THE CODE BLOCK]

**Goals**:
1. **Reduce Complexity**: Break large functions into smaller, single-responsibility units.
2. **Improve Readability**: Use more descriptive naming and improve the logic flow.
3. **DRY (Don't Repeat Yourself)**: Identify and extract duplicated logic.
4. **Performance**: Optimize any obvious bottlenecks (e.g., unnecessary loops).

**Constraints**:
- **Behavior Preservation**: Do not change the external API or the functional behavior of the code.
- **Project Style**: Adhere to our [TypeScript/ESLint] rules.

**Task**:
1. Analyze the current code for "Code Smells."
2. Provide the refactored code.
3. Explain exactly what changed and why it is an improvement.
```

## Recommended Practices
- **Test First**: Ensure you have a passing unit test suite *before* asking for a refactor.
- **Provide "Before" and "After"**: Ask the AI to show exactly which parts were improved.
- **Focus on One Goal**: If the code is both messy and slow, refactor for "Readability" first, then for "Performance."

## Common Mistakes
- **Refactoring too much at once**: Trying to refactor a 1000-line file in one prompt.
- **Changing Behavior**: Accidentally adding a new feature or fixing a bug during a refactor.
- **Ignoring Tests**: Not running the test suite after the refactor to verify it still passes.

## AI Assistant Instructions
- Automatically identify "Code Smells" (e.g., Deeply nested if-statements, long functions) and suggest refactors.
- Always provide a "Rationale" for every architectural change.

## Best Practices Checklist
- [ ] Logic behavior preserved?
- [ ] Code smells identified?
- [ ] Naming improved?

## Final Validation Checklist
- [ ] Does the refactored code pass all existing tests?
- [ ] is the code significantly easier to read?
