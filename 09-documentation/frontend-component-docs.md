# Frontend Component Documentation: The UI Library

## Purpose
To ensure that all UI components are documented with clear usage instructions, prop definitions, and visual examples, making the design system easy to adopt and maintain.

## Core Principles
1. **Self-Documenting Code**: Use clear prop names and TypeScript interfaces.
2. **Visual Examples**: Use **Storybook** to show components in different states (Loading, Error, Disabled).
3. **Usage Guidelines**: Explain *when* to use a component, not just *how*.

## Recommended Tools

### 1. Storybook (Recommended)
- Create a `.stories.tsx` file for every reusable component.
- Document all "Variants" (Primary, Secondary, Outline).

### 2. JSDoc / TSDoc
- Use comments to explain the purpose of complex components and their props.
```typescript
/**
 * A premium button component with support for multiple variants and loading states.
 * @param variant - The visual style of the button
 * @param isLoading - Whether the button should show a spinner
 */
export const Button = ({ variant, isLoading, ...props }: ButtonProps) => { ... }
```

## Recommended Practices
- **Document "Edge Cases"**: Show what happens when a button text is 50 characters long.
- **Accessibility Snippets**: Include a "How to test accessibility" section for complex components.
- **Props Table**: Always provide a table listing all props, their types, defaults, and descriptions.

## Common Mistakes
- **No Documentation**: Leaving other developers to "guess" how a component works by reading the source code.
- **Incomplete Stories**: Only showing the "Happy Path" in Storybook.
- **Stale Docs**: Documenting props that have been removed or renamed.

## AI Assistant Instructions
- Automatically provide a Storybook template for any new reusable UI component.
- Use TSDoc comments for all exported component props.
- Suggest "Accessibility Audits" (using Storybook a11y addon) for new components.

## Real-World Failure Cases
- **Failure**: A developer builds a new "Card" component because they didn't know an existing one existed, leading to design inconsistency and code bloat.
- **Fix**: Maintain a centralized Storybook library and document it in the main project README.

## Best Practices Checklist
- [ ] Storybook stories created?
- [ ] Props fully typed and documented?
- [ ] Accessibility status documented?

## Final Validation Checklist
- [ ] Are all component variants visible in Storybook?
- [ ] Is the documentation readable and accurate?
