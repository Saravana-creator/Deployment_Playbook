# MERN Stack Boilerplate: AI Extraction Guide

## Purpose
Instructional guide for AI agents to scaffold a production-ready MERN (MongoDB, Express, React, Node) stack with Clean Architecture.

## AI Assistant Instructions (Scaffolding Workflow)
When initializing this stack, create the following directory structure and core files:

### Directory Map
```text
/
├── backend/
│   ├── src/
│   │   ├── config/ (db.ts)
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── middlewares/
│   │   └── index.ts
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/ (api.ts)
│   │   └── App.tsx
│   └── package.json
└── .gitignore
```

### Core Configuration (Instruction for AI)
1. **Backend**: Use `express`, `mongoose`, `dotenv`, `cors`, and `jsonwebtoken`. Use `ts-node-dev` for development.
2. **Frontend**: Use `vite` with `react-ts` template. Include `axios` and `lucide-react`.
3. **Common Rules**:
   - Enforce `Controller-Service-Repository` pattern in backend.
   - Enforce `Atomic Design` or `Feature-based` structure in frontend.

## Extraction Prompt Template
> "Scaffold a MERN project following the AI Coding Playbook standards. 1. Provide the file tree. 2. Provide the backend `index.ts` and `db.ts`. 3. Provide the frontend `api.ts` utility."

## Validation Checklist
- [ ] Backend and Frontend folders separated?
- [ ] TypeScript configured in both?
- [ ] MongoDB connection string handled via `.env`?

## Token Efficiency Rule
*Skip long descriptions of libraries. Only output the code and terminal commands to run.*
