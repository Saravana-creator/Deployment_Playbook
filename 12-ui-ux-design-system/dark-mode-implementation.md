# Dark Mode Implementation: AI Theme Guide

## Purpose
Workflow for AI agents to implement a robust, system-aware dark mode that feels "Premium" and easy on the eyes.

## AI Assistant Instructions (Implementation)
Default to a "Deep Navy" or "Slate" dark theme, not pure black (`#000`).

### 1. The HSL Strategy
Use CSS variables mapped to the `.dark` class or `data-theme="dark"`.

```css
.dark {
  --background: 222 47% 11%;
  --card: 222 47% 14%;
  --border: 217 33% 18%;
  --accent: 210 100% 66%;
}
```

### 2. Implementation Logic
- **Detection**: Check `window.matchMedia('(prefers-color-scheme: dark)')`.
- **Persistence**: Store the user preference in `localStorage`.
- **Contrast**: Ensure text remains readable (WCAG 2.1 Level AA).

## Extraction Prompt Template
> "Implement a premium dark mode toggle for this project. 1. Provide the CSS variables. 2. Provide the `ThemeContext` or `useDarkMode` hook. 3. Ensure the toggle has a smooth transition animation."

## Validation Checklist
- [ ] Is the background a non-pure black?
- [ ] Does the theme persist after reload?
- [ ] Are images/logos adjusted for dark mode?

## Token Efficiency Rule
*Provide the minimal hook logic and the CSS tokens. Skip the UI design of the toggle unless asked.*
