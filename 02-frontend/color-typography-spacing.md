# Color, Typography & Spacing: The Design System

## Purpose
To define the fundamental visual tokens that create a cohesive, professional, and "premium" brand identity across the entire application.

## Core Principles
1. **Curated Palettes**: Use harmonious colors based on HSL for better control over lightness and saturation.
2. **Typographic Scale**: Use a mathematical scale (e.g., Major Third) for font sizes to ensure hierarchy.
3. **Consistent Spacing**: Use a fixed grid (8px) for all margins, paddings, and gaps.
4. **Contrast for Accessibility**: Ensure all text-background combinations meet WCAG 2.1 AA standards.

## Recommended Design Tokens

### 1. Professional Color Palette (Example: Modern Dark)
- **Primary**: `hsl(250, 80%, 60%)` (Vibrant Purple)
- **Background**: `hsl(220, 15%, 10%)` (Deep Navy/Black)
- **Surface**: `hsl(220, 15%, 15%)` (Slightly lighter than background)
- **Text (High Contrast)**: `hsl(0, 0%, 95%)`
- **Text (Secondary)**: `hsl(220, 10%, 60%)`
- **Success**: `hsl(150, 80%, 40%)`
- **Error**: `hsl(0, 80%, 55%)`

### 2. Typography Rules
- **Sans-Serif (Modern)**: Inter, Outfit, or Roboto.
- **Scale**:
    - `h1`: 3rem (48px)
    - `h2`: 2.25rem (36px)
    - `h3`: 1.5rem (24px)
    - `body`: 1rem (16px)
    - `small`: 0.875rem (14px)
- **Line Height**: 1.5 for body text, 1.2 for headings.

### 3. Spacing Grid (8px Base)
- `xs`: 4px
- `sm`: 8px
- `md`: 16px
- `lg`: 24px
- `xl`: 32px
- `2xl`: 48px

## Recommended Practices
- **CSS Variables**: Always define tokens as variables for easy theme switching.
- **Logical Grouping**: Group related tokens (e.g., `--color-brand`, `--color-text`).
- **Use HSL**: Prefer `hsl()` over `hex` for easy transparency tweaks: `hsla(var(--primary-h), var(--primary-s), var(--primary-l), 0.2)`.

## Common Mistakes
- **Ad-hoc Colors**: Using `red`, `blue`, or random hex codes in components.
- **Tight Spacing**: Not enough "room to breathe" between elements.
- **Font-weight Overload**: Using 5+ different font weights on one page.

## AI Assistant Instructions
- Automatically suggest a refined color palette if the user provides generic colors.
- Use CSS variables for all spacing and colors in generated styles.
- Ensure typography follows a clear hierarchy (H1, H2, H3).

## Real-World Failure Cases
- **Failure**: A "Buy Now" button that is barely visible against a dark background.
- **Diagnosis**: Lack of contrast verification.
- **Fix**: Use a high-vibrancy accent color (e.g., Amber or Electric Blue) for primary actions.

## Best Practices Checklist
- [ ] Are all tokens defined as CSS Variables?
- [ ] Is there a clear distinction between Primary, Secondary, and Accent colors?
- [ ] Is the font-family modern and professional?

## Final Validation Checklist
- [ ] Does the color scheme feel "Premium"?
- [ ] Is the spacing consistent across all components?
- [ ] Are contrast ratios checked and valid?
