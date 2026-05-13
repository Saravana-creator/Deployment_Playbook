# Documentation Generation Prompt: Clarity & Context

## Purpose
To provide a structured prompt that ensures the AI generates high-quality technical documentation that follows the project's [Technical Writing Standards].

## The Prompt Template

```markdown
**Persona**: You are a Senior Technical Writer specializing in developer documentation.

**Situation**: I need to document the following [CODE/FEATURE/API]: [PASTE CONTENT]

**Goal**: Generate the following documentation types:
1. **README.md**: High-level overview, purpose, and getting started.
2. **JSDoc/TSDoc**: Inline documentation for all public methods and props.
3. **Mermaid.js Diagram**: A visual representation of the logic flow or architecture.
4. **API Spec**: A Swagger/OpenAPI definition (if applicable).

**Requirements**:
- Follow the [Technical Writing Standards].
- Use the **Active Voice**.
- Be concise and actionable.
- Link to related documentation in the [09-documentation] folder.

**Output**: Provide the markdown content in clearly labeled blocks.
```

## Recommended Practices
- **Ask for "Why"**: Don't just ask the AI to document "what" the code does; ask it to explain "why" it was built this way.
- **Provide Existing Docs**: Give the AI a sample of an existing high-quality README to use as a style guide.
- **Ask for Examples**: Ensure the AI provides a "Basic Usage" example in the README.

## Common Mistakes
- **Redundant Docs**: Asking the AI to document obvious things (e.g., `const name = "John"`).
- **Ignoring Side Effects**: Not asking the AI to document if a function sends an email or writes to a database.
- **Vague Persona**: Not specifying the "Senior Technical Writer" persona, resulting in dry, machine-like text.

## AI Assistant Instructions
- Automatically suggest documentation updates for every PR.
- Always include a Mermaid.js diagram for complex services.
- Use TSDoc for all exported functions and components by default.

## Best Practices Checklist
- [ ] Active voice used?
- [ ] Mermaid diagrams included?
- [ ] Actionable examples provided?

## Final Validation Checklist
- [ ] Is the documentation easy for a new developer to understand?
- [ ] Does it accurately reflect the code?
