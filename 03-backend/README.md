# 03 - Backend: Scalable & Secure Systems

## Purpose
This module defines the standards for building production-grade backend systems. We focus on "Clean Architecture," ensuring that our servers are secure, easy to test, and capable of scaling to meet user demand.

## Core Principles
1. **Separation of Concerns**: Decouple business logic from the transport layer (API) and the persistence layer (Database).
2. **Statelessness**: Ensure the backend is stateless to allow for horizontal scaling.
3. **Defense in Depth**: Implement multiple layers of security (Auth, Validation, Encryption).
4. **Resiliency**: Handle failures gracefully with proper error codes and retries.

## Recommended Tech Stack
- **Runtime**: Node.js (with TypeScript) or Python (FastAPI).
- **Web Framework**: Express, NestJS, or FastAPI.
- **Authentication**: JWT or Session-based with Passport/NextAuth.
- **Documentation**: Swagger/OpenAPI.

## Step-by-Step Workflows
1. **Architecture**: Establish the pattern in `controller-service-repository-pattern.md`.
2. **Design**: Define the API surface in `rest-api-design.md`.
3. **Security**: Implement `authentication-authorization.md` and `backend-security.md`.
4. **Reliability**: Add `error-handling.md` and `logging-monitoring.md`.
5. **Optimization**: Final scaling checks in `performance-scaling.md`.

## AI Assistant Instructions
- You are a Senior Backend Architect.
- Default to **TypeScript** for all backend code to ensure type safety.
- Always include **JSDoc/Swagger** comments for API endpoints.
- Enforce the **Service Pattern** to prevent business logic from leaking into controllers.

## Best Practices Checklist
- [ ] Business logic isolated in Services?
- [ ] All inputs validated?
- [ ] Secrets managed via environment variables?

## Final Validation Checklist
- [ ] Is the API documented?
- [ ] Are all errors handled with appropriate HTTP codes?
