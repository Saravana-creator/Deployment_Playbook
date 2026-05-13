# REST API Design: The Professional Interface

## Purpose
To ensure that all APIs are intuitive, consistent, and follow industry standards, making them easy for both internal and external developers to consume.

## Core Principles
1. **Resource-Oriented**: Use nouns for resources, not verbs (e.g., `/users` instead of `/getUsers`).
2. **Stateless**: Every request contains all the information needed to process it.
3. **Idempotency**: Multiple identical requests should have the same effect as a single request (for GET, PUT, DELETE).
4. **Consistency**: Use the same naming conventions and error formats across all endpoints.

## Naming & Methods

### 1. Resources
- Use plural nouns: `/products`, `/orders`, `/categories`.
- Use nesting for sub-resources: `/products/123/reviews`.

### 2. HTTP Methods
- **GET**: Retrieve a resource or collection.
- **POST**: Create a new resource.
- **PUT**: Update an existing resource (replace).
- **PATCH**: Partial update of a resource.
- **DELETE**: Remove a resource.

### 3. Status Codes
- **200 OK**: Success.
- **201 Created**: Successful creation via POST.
- **204 No Content**: Successful DELETE or update with no return body.
- **400 Bad Request**: Client-side error (validation).
- **401 Unauthorized**: Missing or invalid authentication.
- **403 Forbidden**: Authenticated but lacks permission.
- **404 Not Found**: Resource doesn't exist.
- **500 Internal Server Error**: Backend crash/unhandled exception.

## Recommended Practices
- **Versioning**: Use URL versioning (`/api/v1/...`) to prevent breaking changes.
- **Filtering & Pagination**: Use query parameters: `/products?limit=10&page=2&category=electronics`.
- **Snake Case vs Camel Case**: Be consistent. JSON usually prefers `camelCase`, but many APIs use `snake_case` for query params. Standardize on `camelCase` for this project.

## Common Mistakes
- **Verbs in URLs**: `/api/createUser`.
- **Returning 200 for Errors**: Putting an `error: true` flag in a 200 OK response.
- **Exposing Internal IDs**: Using auto-incrementing integers directly (use UUIDs or CUIDs for public APIs).

## AI Assistant Instructions
- Enforce standard HTTP methods for CRUD operations.
- Automatically suggest plural nouns for route definitions.
- Ensure all POST/PUT requests include input validation documentation.

## Real-World Failure Cases
- **Failure**: A developer uses GET for a "Delete User" action. A web crawler follows the link and deletes half the users.
- **Fix**: Always use the correct HTTP method (DELETE) and require authentication for destructive actions.

## Best Practices Checklist
- [ ] Plural nouns used for resources?
- [ ] Correct HTTP status codes implemented?
- [ ] API versioning present?

## Final Validation Checklist
- [ ] Is the API intuitive without reading documentation?
- [ ] Are error responses descriptive?
