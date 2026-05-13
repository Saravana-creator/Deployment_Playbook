# 11 - Project Templates: Rapid Scaffolding

## Purpose
This module provides standardized, "AI-ready" templates for various project types. Each template is designed for maximum token efficiency and easy extraction by AI agents.

## Core Principles
1. **Zero Configuration**: Templates include pre-configured ESLint, Prettier, and environment variable structures.
2. **Minimal Boilerplate**: Focus only on the essential files needed to start development.
3. **Optimized for AI**: Structure is documented such that an AI can generate the entire folder tree in a single response.

## AI Assistant Instructions (Template Extraction)
When a user requests a new project using a template:
1. **Identify the Stack**: Ask or determine the required technology (e.g., MERN, Next.js).
2. **Retrieve the Map**: Refer to the respective template file in this directory.
3. **Initialize the Structure**: Generate the `mkdir` and `touch` commands or the full file content in a batch.
4. **Configure Environment**: Immediately provide the `.env.example` content.

## Available Templates
1. **[MERN Stack Boilerplate](file:///d:/Development_Playbook/AI-Coding-Playbook/11-project-templates/mern-stack-boilerplate.md)**: Full-stack MongoDB, Express, React, Node.
2. **[Next.js Starter Template](file:///d:/Development_Playbook/AI-Coding-Playbook/11-project-templates/nextjs-starter-template.md)**: Modern App Router with Tailwind and TypeScript.
3. **[Vite + React + TS Config](file:///d:/Development_Playbook/AI-Coding-Playbook/11-project-templates/vite-react-ts-config.md)**: Lightweight frontend setup.
4. **[Express Backend Template](file:///d:/Development_Playbook/AI-Coding-Playbook/11-project-templates/express-backend-template.md)**: Clean Architecture (Controller-Service-Repo).

## Checklist for AI Template Deployment
- [ ] Folder structure matches `01-project-setup/folder-structure-rules.md`?
- [ ] Dependencies listed in `package.json` are up to date?
- [ ] Git initialized and `.gitignore` present?

## Token Efficiency Rule
*Do not explain the template files. Simply output the directory structure and the core file contents.*
