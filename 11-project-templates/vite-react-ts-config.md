# Vite + React + TS Config: AI Extraction Guide

## Purpose
Streamlined instructions for AI agents to setup a lightweight, high-performance React frontend.

## AI Assistant Instructions (Setup)
Run `npm create vite@latest ./ -- --template react-ts`.

### Project Layout
```text
src/
├── assets/
├── components/
├── hooks/
├── services/
├── styles/ (index.css)
└── utils/
```

### Essential Configs
1. **ESLint**: Ensure `plugin:react-hooks/recommended` is enabled.
2. **Vite Config**: Setup aliases for `@` to `src`.
3. **Tailwind**: If requested, run `npx tailwindcss init -p` and configure `content`.

## Extraction Prompt Template
> "Set up a Vite-React-TS project. 1. Provide the `vite.config.ts` with aliases. 2. Provide a standardized `index.css` with CSS variables for a Dark Theme. 3. Provide a basic `App.tsx` structure."

## Validation Checklist
- [ ] Aliases configured?
- [ ] TypeScript strict mode enabled?
- [ ] CSS variables defined in `:root`?

## Token Efficiency Rule
*Output only the necessary config files and the main entry point.*
