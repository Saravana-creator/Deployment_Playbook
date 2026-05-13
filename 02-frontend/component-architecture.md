# Component Architecture: Building for Scalability

## Purpose
To establish a structured approach to component design that maximizes reusability, minimizes coupling, and ensures the codebase remains navigable as it scales to hundreds of components.

## Core Principles
1. **Separation of Logic & View**: Use "Container/Presenter" or "Hook/Component" patterns.
2. **Single Responsibility**: One component should handle one UI concept.
3. **Prop Stability**: Keep props predictable and well-typed.
4. **Composition**: Build complex features by composing smaller, atomic components.

## Recommended Pattern: Atomic Design + Features

### 1. Atoms (Base Elements)
Smallest building blocks. No business logic.
- Buttons, Inputs, Typography, Icons.
- Location: `src/components/ui/`

### 2. Molecules / Common (Groups of Atoms)
Combinations of atoms that form a functional unit.
- SearchBar (Input + Button), FormField (Label + Input + Error).
- Location: `src/components/common/`

### 3. Features (Domain Specific)
Components that carry business logic and are specific to a feature.
- `src/features/auth/components/LoginForm.tsx`
- `src/features/cart/components/CartDrawer.tsx`

### 4. Layouts
Wrappers that define the structural shell of a page.
- AdminLayout, DashboardLayout, AuthLayout.
- Location: `src/layouts/`

## Recommended Practices
- **Colocation**: Keep tests, styles, and sub-components in the same folder as the parent component.
- **Strict Exports**: Use `index.ts` files to export only what is needed, keeping internal helpers private.
- **Default Props**: Use destructuring with default values for optional props.

## Step-by-Step Workflow
1. **Identify**: Is this component generic (UI) or specific (Feature)?
2. **Decompose**: Can this be broken down into smaller atoms?
3. **Logic**: Extract complex state/effects into a custom hook.
4. **Draft**: Create the component using a standardized template.

## Common Mistakes
- **The "God" Component**: A single component that handles 10 different UI states and 5 API calls.
- **Deep Prop Drilling**: Passing data through components that don't use it.
- **Inconsistent Naming**: `UserCard.tsx` vs `card-user.js`.

## AI Assistant Instructions
- Enforce the "Atoms" and "Features" folder structure.
- When generating a feature, automatically suggest a dedicated folder for its components, hooks, and services.
- Detect if a component is becoming too large and suggest breaking it into smaller pieces.

## Real-World Failure Cases
- **Failure**: Updating a Button component breaks the entire app because the button was used in 50 places with different custom overrides.
- **Fix**: Use a standardized "Variant" system (Primary, Secondary, Outline) instead of passing raw CSS/style props.

## Best Practices Checklist
- [ ] Logic extracted to custom hooks?
- [ ] UI components are "Pure" (stateless where possible)?
- [ ] Folder structure follows the "Feature" pattern?

## Final Validation Checklist
- [ ] Can this component be moved to another project without major changes?
- [ ] Is the API (props) intuitive?
