# Accessibility Testing: Inclusive Design

## Purpose
To ensure that the application is usable by everyone, including people with visual, auditory, motor, or cognitive disabilities, following the WCAG 2.1 (Web Content Accessibility Guidelines) standards.

## Core Principles
1. **Perceivable**: Information and UI components must be presentable to users in ways they can perceive.
2. **Operable**: UI components and navigation must be operable (e.g., keyboard-only access).
3. **Understandable**: Information and operation must be understandable.
4. **Robust**: Content must be robust enough to be interpreted by a wide variety of user agents, including screen readers.

## Recommended Tools

### 1. Automated Testing (axe-core)
- Use `@axe-core/playwright` or `jest-axe` to catch 40-50% of issues automatically.
```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('page should have no accessibility violations', async ({ page }) => {
  await page.goto('https://myapp.com');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

### 2. Manual Testing
- **Keyboard Navigation**: Can you use the whole site without a mouse? (Use `Tab` and `Enter`).
- **Screen Readers**: Use VoiceOver (Mac) or NVDA (Windows).
- **Contrast Check**: Use the Browser DevTools contrast picker.

## Key Areas to Check
- **Alt Text**: Every image must have descriptive `alt` text.
- **Form Labels**: Every input must have a linked `<label>`.
- **Focus Indicators**: Ensure the "Blue box" (or custom focus style) is visible when tabbing.
- **ARIA Attributes**: Use sparingly, but correctly (e.g., `aria-expanded`, `aria-label`).

## Recommended Practices
- **Use Semantic HTML**: Use `<button>` for buttons, `<a>` for links. Don't use `div` with `onClick`.
- **Color Contrast**: Aim for a contrast ratio of at least 4.5:1 for normal text.
- **Heading Hierarchy**: Use `<h1>` to `<h6>` in logical order.

## Common Mistakes
- **Icon-only Buttons**: Buttons with just an icon and no `aria-label`.
- **Skipping Heading Levels**: Going from `<h1>` directly to `<h3>`.
- **Relying solely on Color**: Using only red text to indicate an error (doesn't help color-blind users).

## AI Assistant Instructions
- Automatically suggest `aria-label` for icon-only components.
- Check for `alt` attributes in all `img` tags.
- Recommend using `semantic HTML` over `div` soups.

## Real-World Failure Cases
- **Failure**: A user with motor impairment cannot use the checkout because the "Pay" button is only reachable via a mouse hover.
- **Fix**: Ensure all interactive elements are focusable and clickable via the keyboard.

## Best Practices Checklist
- [ ] Automated axe scan passes?
- [ ] Keyboard navigation verified?
- [ ] Color contrast is WCAG compliant?

## Final Validation Checklist
- [ ] Is the site usable with a screen reader?
- [ ] Are all focus states clearly visible?
