# Component Visual Hierarchy: AI UI Guide

## Purpose
Directives for AI agents to structure components such that the most important information is visually dominant.

## AI Assistant Instructions (Hierarchy Logic)
When building a layout or component, apply these weighting rules:

### 1. The Call-to-Action (CTA)
- Use the `--primary` color.
- Increase padding (`0.75rem 1.5rem`).
- Use bold typography.

### 2. Secondary Actions
- Use the `--border` or `--secondary` background.
- Use a ghost or outline style.
- Keep the font weight at `medium`.

### 3. Content Grouping (Cards)
- Use a subtle border (`1px solid var(--border)`).
- Add a soft shadow (`0 4px 6px -1px rgb(0 0 0 / 0.1)`).
- Use `1.5rem` (24px) padding for internal breathing room.

## Extraction Prompt Template
> "Generate a [Component Name] with a clear visual hierarchy. 1. Make the CTA pop using the primary accent. 2. Group metadata in a muted secondary block. 3. Use the card standard for the container."

## Validation Checklist
- [ ] Is the primary action immediately obvious?
- [ ] Is there enough whitespace (breathing room)?
- [ ] Are headings clearly distinguished from body text?

## Token Efficiency Rule
*Do not write long JSX blocks for simple components. Focus on the CSS/Tailwind classes that establish the hierarchy.*
