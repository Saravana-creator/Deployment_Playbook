# Technical Writing Standards: Clarity & Precision

## Purpose
To ensure that all documentation in the project is written in a consistent, professional, and accessible manner, making it easier for developers to learn and use the system.

## Core Principles
1. **Be Concise**: Use the fewest words possible to explain a concept. Avoid filler.
2. **Active Voice**: Use "The system sends an email" instead of "An email is sent by the system."
3. **Be Specific**: Use exact names for functions, variables, and paths.
4. **Assume Competence, not Context**: Assume the reader is a developer, but don't assume they know the history of your specific project.

## Formatting Rules

### 1. Markdown Usage
- **Headers**: Use `#` for the main title, `##` for sections, and `###` for sub-sections.
- **Code Blocks**: Always specify the language for syntax highlighting (e.g., ```typescript).
- **Bold/Italic**: Use **Bold** for emphasis and *Italic* for technical terms or variables.

### 2. Lists & Tables
- Use **Bullet Points** for unordered lists.
- Use **Numbered Lists** for step-by-step instructions.
- Use **Tables** for comparing features or listing configuration variables.

## Recommended Practices
- **Use Visuals**: A Mermaid.js diagram is often better than three paragraphs of text.
- **Provide Examples**: Always show a "Before and After" or a "Success and Failure" code snippet.
- **Link Internally**: Link to related documentation files using relative paths (e.g., `[Auth Rules](../05-auth/rules.md)`).

## Common Mistakes
- **Walls of Text**: Giant paragraphs without headers or lists.
- **Vague Instructions**: Saying "Fix the config" instead of "Update the `DATABASE_URL` in `.env`."
- **Broken Links**: Moving files without updating the links in the documentation.

## AI Assistant Instructions
- Automatically format all generated documentation according to these standards.
- Use "Senior Technical Writer" persona.
- Suggest "Bullet Points" and "Code Blocks" whenever a list or command is provided.

## Best Practices Checklist
- [ ] Active voice used?
- [ ] Language specified in code blocks?
- [ ] Mermaid diagrams used for logic flow?

## Final Validation Checklist
- [ ] Is the documentation easy to scan?
- [ ] Are all technical terms correctly formatted?
