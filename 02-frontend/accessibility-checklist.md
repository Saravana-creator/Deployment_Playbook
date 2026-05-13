# Accessibility Checklist: Inclusive Engineering

## Purpose
To ensure that all digital products are usable by people of all abilities, including those using screen readers, keyboard-only navigation, or with visual/auditory impairments.

## Core Principles
1. **Perceivable**: Users must be able to see or hear the information.
2. **Operable**: Users must be able to interact with the interface (keyboard, voice).
3. **Understandable**: Content and interaction must be clear.
4. **Robust**: Content must work across different assistive technologies.

## The Checklist

### 1. Semantic HTML (The Foundation)
- [ ] Use `<header>`, `<main>`, `<footer>`, `<nav>`, `<section>`.
- [ ] Use `<h1>` through `<h6>` in chronological order.
- [ ] Use `<button>` for actions and `<a>` for navigation.

### 2. Keyboard Navigation
- [ ] Every interactive element is focusable via `TAB`.
- [ ] Focus states are clearly visible (never use `outline: none`).
- [ ] Modal dialogs trap focus and can be closed with `ESC`.

### 3. Visual & Content
- [ ] All images have descriptive `alt` tags (or `alt=""` for decorative).
- [ ] Color contrast is at least 4.5:1 for normal text (WCAG AA).
- [ ] Form inputs have associated `<label>` tags.
- [ ] Never use color alone to convey meaning (e.g., use an icon + color for errors).

### 4. Screen Reader Support (ARIA)
- [ ] `aria-label` used for buttons with icons only.
- [ ] `role="alert"` for dynamic error messages.
- [ ] `aria-expanded` used for accordions and dropdowns.

## Recommended Practices
- **Use "Skip to Content" links**: For heavy navigation sites.
- **Test with Real Screen Readers**: Use VoiceOver (macOS) or NVDA (Windows).
- **Automated Scanning**: Use `axe-core` or Lighthouse during development.

## Common Mistakes
- **Div-Buttons**: Using `<div onClick={...}>` instead of a `<button>`.
- **Hiding Outline**: Removing the focus ring without providing a better alternative.
- **Empty Links**: `<a></a>` used for styling icons.

## AI Assistant Instructions
- Automatically include `alt` tags for generated images.
- Ensure all forms use proper `<label>` associations.
- Default to semantic HTML elements instead of nested `<div>`s.

## Real-World Failure Cases
- **Failure**: A blind user cannot checkout because the "Submit Payment" button is a `<div>` that is not reachable by the `TAB` key.
- **Fix**: Replace the `<div>` with a `<button>` and ensure it has a clear label.

## Best Practices Checklist
- [ ] Contrast ratios checked?
- [ ] Alt text present for all images?
- [ ] Keyboard focus is visible?

## Final Validation Checklist
- [ ] Can the entire app be used with ONLY a keyboard?
- [ ] Does Lighthouse return an A11y score > 90?
