# Folder Structure Rules: Designing for Scale

## Purpose
To provide a non-negotiable architectural layout for different project types, ensuring that as the codebase grows, it remains navigable and logically grouped.

## Core Principles
1. **Separation of Concerns**: Separate UI, logic, assets, and configuration.
2. **Predictability**: An engineer should know exactly where to find a file without searching.
3. **Flatness where possible**: Avoid nesting deeper than 4 levels.
4. **Modularization**: Group related files together (e.g., a component, its styles, and its tests).

## Recommended Structures

### 1. Modern Frontend (React/Vite/Next.js)
```
src/
├── assets/          # Static files (images, icons)
├── components/      # Shared reusable components
│   └── common/      # Buttons, Inputs, Modals
├── hooks/           # Custom React hooks
├── layouts/         # Page wrappers (AdminLayout, AuthLayout)
├── pages/           # Route-level components
├── services/        # API calls and external integrations
├── store/           # Global state management (Redux, Zustand)
├── styles/          # Global CSS, Themes
├── utils/           # Helper functions
└── types/           # TypeScript interfaces/types
```

### 2. Modern Backend (Node/Express/Clean Arch)
```
src/
├── config/          # DB connection, environment config
├── controllers/     # Request/Response handling
├── middlewares/     # Auth, Logging, Validation
├── models/          # Database schemas
├── routes/          # Endpoint definitions
├── services/        # Business logic
├── utils/           # Reusable helpers
└── app.js           # Express entry point
```

## Step-by-Step Implementation
1. **Initialize**: Create the `src` directory.
2. **Scaffold**: Generate the top-level directories based on the project type.
3. **Move**: Relocate existing loose files into their respective folders.
4. **Refactor**: Update imports to reflect the new structure.

## Common Mistakes
- **Giant `components` folder**: 100+ files in one folder with no subdirectories.
- **Business Logic in UI**: Putting API calls directly in `.jsx` files.
- **Deep Nesting**: `src/components/common/buttons/primary/rounded/Button.tsx`.

## AI Assistant Instructions
- Enforce these structures when creating new files.
- If a user provides a messy structure, suggest a "Restructure Task" immediately.
- Never use a "misc" or "stuff" folder. Find a logical home for every file.

## Real-World Failure Cases
- **Failure**: A project with 50 files in the root directory.
- **Diagnosis**: No folder structure was established at initialization.
- **Fix**: Apply the "Standard Frontend" layout and migrate files batch-by-batch.

## Best Practices Checklist
- [ ] Is there a clear `src` directory?
- [ ] Are assets separated from source code?
- [ ] Are test files colocated or in a dedicated `__tests__` folder?

## Final Validation Checklist
- [ ] Does the layout support horizontal scaling (adding more features)?
- [ ] Are names descriptive and kebab-cased?
