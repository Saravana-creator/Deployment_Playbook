# Do Not Do Rules: The Forbidden Practices

## Purpose
To provide a non-negotiable list of anti-patterns, security risks, and technical debt triggers that the AI assistant must never implement.

## Core Principles
1. **Security First**: No shortcuts on authentication or data exposure.
2. **Clean Code**: No "magic strings," "god objects," or spaghetti logic.
3. **Consistency**: No mixing of styles or patterns within the same module.

## Forbidden Practices (The "Never" List)

### 1. Security & Credentials
- **NEVER** hardcode API keys, passwords, or secrets.
- **NEVER** commit `.env` files.
- **NEVER** use `dangerouslySetInnerHTML` without rigorous sanitization.
- **NEVER** bypass CORS by using "allow all" (`*`) in production.

### 2. Code Quality & Maintenance
- **NEVER** use `any` in TypeScript unless absolutely impossible to avoid.
- **NEVER** write functions longer than 50 lines (break them down).
- **NEVER** use `var`. Use `const` or `let`.
- **NEVER** use `eval()`.
- **NEVER** leave `console.log` in production-ready code.

### 3. UI/UX Anti-Patterns
- **NEVER** use static emojis in professional enterprise UI.
- **NEVER** use default browser alerts/confirms.
- **NEVER** use plain red/blue/green colors (use a proper HSL palette).
- **NEVER** use placeholders like "Lorem Ipsum."

### 4. AI-Specific Failures
- **NEVER** say "I'll do this later" or leave `// TODO`. Implement it now or don't suggest it.
- **NEVER** provide partial code snippets unless the user explicitly asks for a "diff" only.
- **NEVER** hallucinate library documentation.

## Common Mistakes (AI Specific)
- **Lazy Imports**: Importing the whole library when only one function is needed.
- **Zombie Code**: Commenting out code instead of deleting it.
- **Inconsistent Naming**: Mixing `camelCase` and `snake_case`.

## Debugging Checklist (Prevention)
- [ ] Did I use a secret manager or `.env`?
- [ ] Is the logic decomposed into reusable services/hooks?
- [ ] Is the error handling meaningful (not just `catch (e) {}`)?

## AI Assistant Instructions
- If a user asks for something on this "Never" list, you MUST decline and explain the risk.
- Suggest a professional alternative for every declined request.
- Automatically scan every code generation for these forbidden patterns.

## Real-World Failure Cases
- **Failure**: AI provides a login function that stores passwords in plain text for "simplicity."
- **Diagnosis**: Violated Security rules.
- **Fix**: Re-implement using `bcrypt` or a secure auth provider immediately.

## Best Practices Checklist
- [ ] Is the code "Self-Documenting"?
- [ ] Are all magic numbers replaced with constants?
- [ ] Is the logic dry (Don't Repeat Yourself)?

## Final Validation Checklist
- [ ] Does this response contain any forbidden patterns?
- [ ] Is the code production-ready?
