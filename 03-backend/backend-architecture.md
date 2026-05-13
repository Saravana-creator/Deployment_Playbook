# Backend Architecture: Designing for Longevity

## Purpose
To establish a clear architectural blueprint that ensures the backend remains maintainable, testable, and scalable as features are added and the team grows.

## Core Principles
1. **Layered Architecture**: Group code by its role in the system (Input, Logic, Data).
2. **Dependency Inversion**: Higher-level modules should not depend on lower-level modules. Both should depend on abstractions.
3. **Modular Monolith**: Start with a single deployment unit but keep the code modular to allow for future microservice extraction.
4. **Single Source of Truth**: Data should be managed by a dedicated service/repository.

## Recommended Pattern: Layered (Clean) Architecture

### 1. Presentation Layer (Controllers/Routes)
Responsible for receiving requests and returning responses. No business logic here.
- Validates inputs.
- Calls the appropriate Service.
- Maps results to HTTP status codes.

### 2. Business Logic Layer (Services)
The "Brain" of the application.
- Orchestrates complex operations.
- Contains domain rules.
- Interacts with multiple repositories or external APIs.

### 3. Data Access Layer (Repositories/Models)
Responsible for database interactions.
- Performs CRUD operations.
- Handles database-specific logic (SQL queries, ORM calls).

### 4. Infrastructure Layer
External concerns like Email, File Storage, and 3rd-party integrations.

## Recommended Practices
- **Use DTOs (Data Transfer Objects)**: For passing data between layers to prevent leaking database models to the UI.
- **Interface-Driven**: Define interfaces for Services and Repositories to facilitate mocking during tests.
- **Avoid Global State**: Use dependency injection or a service locator.

## Common Mistakes
- **The "Fat" Controller**: Putting database queries and business logic inside the route handler.
- **Circular Dependencies**: Service A depends on Service B, and Service B depends on Service A.
- **Leaky Abstractions**: Passing a raw SQL result directly to the frontend.

## AI Assistant Instructions
- Enforce the separation of Controllers and Services.
- When generating a new feature, automatically create the `controller`, `service`, and `repository` files.
- Suggest "Domain Driven Design" (DDD) concepts for complex business domains.

## Real-World Failure Cases
- **Failure**: A project becomes impossible to test because every function directly calls `db.query()`, making it impossible to mock the database.
- **Fix**: Refactor the database logic into a Repository class and inject it into the Service.

## Best Practices Checklist
- [ ] Layers clearly separated?
- [ ] No database logic in controllers?
- [ ] DTOs used for API responses?

## Final Validation Checklist
- [ ] Can a service be tested without a database connection?
- [ ] Is the data flow unidirectional?
