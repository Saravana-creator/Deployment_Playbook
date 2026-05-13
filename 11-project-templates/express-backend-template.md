# Express Backend Template: AI Extraction Guide

## Purpose
Instructional blueprint for AI agents to build a scalable Express.js backend using TypeScript and Clean Architecture.

## AI Assistant Instructions (Architecture)
Implement the **Controller-Service-Repository** pattern to ensure testability and separation of concerns.

### Directory Structure
```text
src/
├── controllers/ (Handle HTTP)
├── services/ (Business Logic)
├── repositories/ (Database Queries)
├── models/ (Type Definitions/Schemas)
├── middlewares/ (Auth, Error Handling)
├── routes/ (Express Router)
└── app.ts (Entry Point)
```

### Core Logic Guidelines
1. **Global Error Handler**: Implement a central middleware to catch and format all errors.
2. **Validation**: Use `Zod` or `Joi` for request body validation.
3. **Response Wrapper**: Use a standardized JSON response format `{ success: boolean, data: any, message: string }`.

## Extraction Prompt Template
> "Generate an Express backend module for [Feature Name] following the Playbook. 1. Create the Route, Controller, and Service. 2. Include Zod validation. 3. Ensure proper error handling."

## Validation Checklist
- [ ] Logic isolated from controllers?
- [ ] Database calls restricted to repositories?
- [ ] All environment variables validated at startup?

## Token Efficiency Rule
*Do not provide implementation for multiple features. Provide a single, perfect example module.*
