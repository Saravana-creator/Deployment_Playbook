# Integration Testing Guide: System Cohesion

## Purpose
To verify that different modules, services, or components work together as expected, catching bugs that occur at the boundaries between units.

## Core Principles
1. **Real Dependencies**: Use a real database (or a containerized one) and real network calls where possible.
2. **Focused Scope**: Test the interaction between 2-3 components, not the entire system.
3. **Data Integrity**: Ensure that data written by one component is correctly read by another.
4. **Error Handling**: Test how the system recovers when one of the integrated parts fails (e.g., a DB timeout).

## Recommended Implementation (Supertest for APIs)
```typescript
describe('POST /api/orders', () => {
  it('should create an order and update the product stock', async () => {
    const response = await request(app)
      .post('/api/orders')
      .send({ productId: '123', quantity: 1 });

    expect(response.status).toBe(201);
    
    // Verify integration with Database
    const product = await db.product.findUnique({ where: { id: '123' } });
    expect(product.stock).toBe(9);
  });
});
```

## Recommended Practices
- **Use Docker (Testcontainers)**: For spin-up/spin-down of real databases during tests.
- **Mock Service Worker (MSW)**: For intercepting and mocking external API calls in frontend integration tests.
- **Clear State**: Always truncate/reset the database between integration tests to avoid data pollution.

## Common Mistakes
- **Mocking the DB**: If you mock the database in an integration test, you are just writing a slow unit test.
- **Over-testing UI**: Trying to test complex CSS/Animations in an integration test (Focus on data flow).
- **Static Seed Data**: Relying on specific IDs in the database that might change.

## AI Assistant Instructions
- Suggest integration tests for any "Service" or "Controller" that interacts with a database.
- Provide the setup/teardown logic for database cleaning.
- Recommend using `MSW` for any frontend component that fetches data.

## Real-World Failure Cases
- **Failure**: The "User Registration" unit test passes, and the "Welcome Email" unit test passes. However, in production, the registration fails because the email service expects a `user_id` which the registration service forgot to pass.
- **Fix**: Write an integration test that covers the full flow from Registration -> Email Service.

## Best Practices Checklist
- [ ] Database state reset between tests?
- [ ] Real (or containerized) dependencies used?
- [ ] Boundary cases between services tested?

## Final Validation Checklist
- [ ] Does the test verify the data flow across layers?
- [ ] Is the test environment isolated from the production environment?
