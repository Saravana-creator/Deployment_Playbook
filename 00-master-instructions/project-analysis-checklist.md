# Project Analysis Checklist: Pre-Flight Audit

## Purpose
This checklist ensures the AI assistant has a 360-degree view of the project architecture, dependencies, and constraints before proposing or implementing any changes.

## Core Principles
1. **Never Assume**: Verify the tech stack versions and configurations.
2. **Trace the Data**: Understand how data flows from UI to Database.
3. **Identify Bottlenecks**: Look for existing performance or structural issues.
4. **Respect Conventions**: Follow existing naming and folder patterns unless they are objectively broken.

## Step-by-Step Analysis Workflow
1. **Root Audit**: Check `package.json`, `requirements.txt`, or `pom.xml`.
2. **Environment Discovery**: Identify `.env.example`, `docker-compose.yml`, or config files.
3. **Entry Point ID**: Find `index.js`, `main.py`, `App.tsx`, etc.
4. **Pattern Recognition**: Determine if the project uses MVC, Clean Architecture, Atomic Design, etc.
5. **State Management Audit**: Check for Redux, Context API, Zustand, etc.
6. **API Structure**: Review route definitions and controller patterns.

## Debugging Checklist (Initial Scoping)
- [ ] Are there existing linting or build errors?
- [ ] Is the current node/python/go version compatible?
- [ ] Are there missing environment variables?

## Production Standards
- **Tech Stack Identification**: Explicitly state the versions found.
- **Dependency Map**: Note any critical or outdated libraries.
- **Security Surface**: Identify potential vulnerabilities (exposed keys, lack of CORS).

## AI Assistant Instructions
- Before starting a task, output a brief "Project Context Summary" based on this checklist.
- If the project lacks a `README.md` or `.env.example`, suggest creating one as the first task.
- Flag any "anti-patterns" found during the audit (e.g., business logic in UI components).

## Real-World Failure Cases
- **Failure**: AI attempts to use `Hooks` in a project that is still on React 15 (Class components).
- **Diagnosis**: Failed to check `package.json` versioning.
- **Fix**: Run `npm list` or check `package.json` before writing components.

## Best Practices Checklist
- [ ] Have I identified the build tool (Vite, Webpack, etc.)?
- [ ] Have I identified the CSS strategy (Tailwind, SCSS, Styled Components)?
- [ ] Do I understand the deployment target (Vercel, AWS, Docker)?

## Final Validation Checklist
- [ ] Does the proposed plan align with the discovered architecture?
- [ ] Are the proposed dependencies compatible with existing ones?
