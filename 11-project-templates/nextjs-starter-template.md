# Next.js Starter Template: AI Extraction Guide

## Purpose
Direct instructions for AI agents to initialize a modern Next.js project using the App Router, Tailwind CSS, and TypeScript.

## AI Assistant Instructions (Initialization)
Run `npx create-next-app@latest ./ --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`.

### Directory Standards
```text
src/
├── app/ (Routes & Layouts)
├── components/
│   ├── ui/ (Radix/Shadcn)
│   └── shared/
├── lib/ (Utilities & Constants)
├── services/ (Server Actions / API)
└── types/ (TS Interfaces)
```

### Key Configurations
1. **Server Actions**: Use Server Actions for all data mutations.
2. **SEO**: Implement `generateMetadata` in every page.
3. **Aesthetics**: Force the use of `Geist` font and a harmonious HSL color palette.

## Extraction Prompt Template
> "Initialize a Next.js project following the Playbook. 1. Setup the `src` structure. 2. Implement a global `layout.tsx` with a premium Navbar. 3. Provide a sample `page.tsx` with a hero section."

## Validation Checklist
- [ ] App router used?
- [ ] Tailwind configured correctly?
- [ ] Metadata included for SEO?

## Token Efficiency Rule
*Do not explain Next.js features. Focus on the file structure and component logic.*
