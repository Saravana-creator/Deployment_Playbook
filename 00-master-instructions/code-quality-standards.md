# Code Quality Standards: The Professional Bar

## Purpose
To establish a unified coding standard that ensures readability, maintainability, and scalability across all languages and frameworks used in the project.

## Core Principles
1. **Readability is a Feature**: Write code for humans first, machines second.
2. **Single Responsibility**: Every function, component, and class should do one thing well.
3. **Immutability**: Prefer immutable data patterns (e.g., `const`, spread operators) to reduce side effects.
4. **Explicit over Implicit**: Avoid "clever" shorthand that obscures intent.

## Recommended Practices

### 1. Naming Conventions
- **Variables/Functions**: `camelCase` (e.g., `getUserData`).
- **Classes/Components**: `PascalCase` (e.g., `UserProfile`).
- **Constants**: `SCREAMING_SNAKE_CASE` (e.g., `MAX_RETRY_COUNT`).
- **Files**: Kebab-case (e.g., `user-profile.component.tsx`).

### 2. Architectural Patterns
- **Separation of Concerns**: UI, Business Logic, and Data Access must be decoupled.
- **Service Pattern**: Move complex logic from controllers/components into specialized Service classes/hooks.
- **Dependency Injection**: Pass dependencies into functions/classes rather than hard-coding them.

### 3. Documentation & Comments
- **JSDoc/TSDoc**: Mandatory for all public APIs and complex functions.
- **"Why" not "What"**: Comments should explain the rationale behind complex logic, not describe what the code is doing.

## Step-by-Step Quality Workflow
1. **Linting**: Run `eslint` or equivalent before finalizing.
2. **Type Checking**: Ensure zero `any` types and valid interfaces.
3. **Complexity Check**: If a function has more than 3 levels of nesting, refactor it.
4. **Error Handling**: Every async operation must have a robust try-catch block with logging.

## Common Mistakes
- **Nested Ternaries**: Hard to read and debug.
- **Generic Error Messages**: Using `something went wrong` instead of descriptive errors.
- **Direct State Mutation**: Mutating `state` instead of using `setState` or equivalent.

## Debugging Checklist
- [ ] Is the code DRY (Don't Repeat Yourself)?
- [ ] Are there any side effects in pure functions?
- [ ] Is the code properly modularized?

## Production Standards
- **Standard Library First**: Don't use a library if a built-in method works efficiently.
- **Performance**: Optimize expensive loops and avoid unnecessary re-renders.
- **Accessibility**: (Frontend) Ensure ARIA labels and semantic HTML.

## AI Assistant Instructions
- Automatically format code snippets according to these standards.
- If the existing code is below these standards, propose a refactor as part of the task.
- Enforce strict typing in all TypeScript/Python/Go generations.

## Real-World Examples
- **Bad**: `const d = new Date(); // get current date`
- **Good**: `const currentDate = new Date();`

## Best Practices Checklist
- [ ] Function length < 30 lines?
- [ ] Variables meaningfully named?
- [ ] Error boundary implemented?

## Final Validation Checklist
- [ ] Does the code follow the project's specific style guide?
- [ ] Is the documentation up to date?
