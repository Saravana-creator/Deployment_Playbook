# API Documentation with Swagger: The Living Spec

## Purpose
To ensure that all API endpoints are documented in a standardized, interactive, and machine-readable format using the OpenAPI (Swagger) specification.

## Core Principles
1. **Interactive**: Developers should be able to "Try it out" directly from the documentation.
2. **Detailed**: Every request parameter and response field must be typed and described.
3. **Always Synchronized**: The documentation should be generated from the code (where possible) or verified by tests.

## Recommended Implementation (Swagger-JSDoc)

### 1. Endpoint Annotation
```javascript
/**
 * @swagger
 * /users/{id}:
 *   get:
 *     summary: Retrieve a single user by ID
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema:
 *           type: string
 *     responses:
 *       200:
 *         description: A user object
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/User'
 */
```

### 2. Schema Definition
Define reusable schemas in a central `swagger.yaml` or in the JSDoc.

## Recommended Practices
- **Use "Tagging"**: Group endpoints by resource (e.g., `Users`, `Orders`, `Products`).
- **Document Errors**: Always include a 400, 401, and 500 response schema.
- **Security Definitions**: Document how to authenticate (e.g., Bearer Token).

## Common Mistakes
- **Vague Descriptions**: Writing `description: "The ID"` for an ID field.
- **Outdated Docs**: Changing the code but forgetting to update the Swagger annotation.
- **Missing Examples**: Not providing example JSON payloads for POST requests.

## AI Assistant Instructions
- Automatically provide Swagger annotations for all new API controllers.
- Suggest "OpenAPI Linting" to ensure the spec is valid.
- Include a `/api-docs` endpoint in every backend project.

## Real-World Failure Cases
- **Failure**: A frontend developer spends 2 hours debugging why their request is failing, only to realize the backend changed a field name from `user_id` to `userId`, but the documentation was never updated.
- **Fix**: Use a "Spec-First" approach or ensure the Swagger docs are part of the PR review process.

## Best Practices Checklist
- [ ] Every endpoint documented?
- [ ] Error responses (4xx/5xx) included?
- [ ] Examples provided for all JSON payloads?

## Final Validation Checklist
- [ ] Does the `/api-docs` page load correctly?
- [ ] Can you successfully execute a request via the Swagger UI?
