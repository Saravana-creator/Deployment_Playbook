# Design Token Standard: AI Aesthetic Guide

## Purpose
Instructional tokens for AI agents to apply a consistent, premium visual identity to any project.

## AI Assistant Instructions (Token Application)
Always inject these tokens into the `:root` or `tailwind.config.js`.

### 1. Premium Color Palette (HSL)
```css
:root {
  --background: 222 47% 11%;
  --foreground: 213 31% 91%;
  --primary: 210 100% 66%;
  --secondary: 215 25% 27%;
  --accent: 263 70% 50%;
  --muted: 215 20% 65%;
  --border: 215 27% 16%;
}
```

### 2. Typography Rules
- **Headings**: `Outfit` or `Inter`. Font weight 700. Tight letter spacing (`-0.02em`).
- **Body**: `Inter`. Font weight 400. Line height 1.6.

### 3. Spacing & Radius
- **Radius**: `0.75rem` (Large) for cards, `0.5rem` (Medium) for buttons.
- **Spacing**: Use a 4px grid (e.g., `1rem`, `1.5rem`, `2rem`).

## Extraction Prompt Template
> "Apply the Design Token Standard to this component. 1. Use the HSL palette. 2. Implement `-0.02em` tracking on headings. 3. Use `0.75rem` border radius for the container."

## Validation Checklist
- [ ] Are colors derived from the HSL tokens?
- [ ] Is the spacing consistent?
- [ ] Does the UI feel 'spaced' and 'clean'?

## Token Efficiency Rule
*Skip explanations of color theory. Provide the CSS variables and move to implementation.*
