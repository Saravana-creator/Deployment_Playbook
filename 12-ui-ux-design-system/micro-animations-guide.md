# Micro-Animations Guide: AI Interaction Logic

## Purpose
Directives for AI agents to implement subtle, high-quality interactions that make a UI feel "alive" and responsive.

## AI Assistant Instructions (Animation Rules)
Never leave an interactive element without a transition.

### 1. Hover States
- **Scale**: Subtle increase (`scale(1.02)`) on hover.
- **Color**: Shift background or border color using `transition: all 0.3s ease`.
- **Shadow**: Increase elevation on hover (`box-shadow`).

### 2. Layout Transitions
- **Framer Motion**: Use `initial={{ opacity: 0, y: 10 }}` and `animate={{ opacity: 1, y: 0 }}` for entry animations.
- **CSS**: Use `transition: transform 0.2s cubic-bezier(0.4, 0, 0.2, 1)`.

### 3. Feedback Loops
- **Click**: Immediate scale down (`scale(0.95)`) on `active` state.
- **Loading**: Pulse animation (`opacity: 0.5 <-> 1`) for skeleton states.

## Extraction Prompt Template
> "Enhance this UI with micro-animations. 1. Add a `1.02` scale hover to cards. 2. Implement a `cubic-bezier` transition for the sidebar. 3. Add an entry fade-in for the main content."

## Validation Checklist
- [ ] Are animations subtle ( < 300ms)?
- [ ] Is `cubic-bezier` used for natural motion?
- [ ] Do all buttons have an `active` (click) state?

## Token Efficiency Rule
*Do not write complex animation libraries unless requested. Use standard CSS transitions by default.*
