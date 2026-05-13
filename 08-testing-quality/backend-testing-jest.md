# Backend Testing with Jest: Robust API Logic

## Purpose
To provide a specialized workflow for testing Node.js backend services and APIs using Jest, ensuring high reliability for data processing and business logic.

## Core Principles
1. **Service-Layer Focus**: The majority of tests should target the Service layer (business logic) in isolation.
2. **Mocked Externalities**: Use `jest.mock()` to replace external APIs, databases (for unit tests), and email services.
3. **API Integration**: Use `Supertest` to verify that the full Request-Response cycle (including middleware) works correctly.

## Recommended Implementation

### 1. Service Unit Test
```typescript
import { UserService } from './UserService';
import { UserRepository } from './UserRepository';

jest.mock('./UserRepository');

test('UserService.create should hash the password', async () => {
  const userData = { email: 'test@ex.com', password: '123' };
  UserRepository.create.mockResolvedValue({ id: '1', ...userData });
  
  await UserService.create(userData);
  
  // Verify that the repository was called with a hashed password
  expect(UserRepository.create).toHaveBeenCalledWith(
    expect.objectContaining({ password: expect.not.stringMatching('123') })
  );
});
```

### 2. API Integration Test (Supertest)
```typescript
import request from 'supertest';
import app from '../app';

test('POST /api/users should return 201', async () => {
  const response = await request(app).post('/api/users').send({ email: 'a@b.com' });
  expect(response.status).toBe(201);
});
```

## Recommended Practices
- **Use `beforeEach`**: To clear mocks and reset state between tests.
- **Factory Pattern**: Use a "Factory" function to generate consistent test data.
- **Database Isolation**: Use a dedicated "Test Database" or a containerized database for integration tests.

## Common Mistakes
- **No Mocking**: Making real API calls in a unit test (slow and expensive).
- **Leaking DB Connections**: Not closing the database connection after tests, causing the process to hang.
- **Vague Assertions**: `expect(response).toBeDefined()` (Test exactly what you expect).

## AI Assistant Instructions
- Default to **Jest** for all Node.js/Express projects.
- Suggest using `Supertest` for any API-related project.
- Automatically provide the `jest.config.js` and `setupTests.ts` templates.

## Real-World Failure Cases
- **Failure**: A "Checkout" API endpoint works locally but fails in production because the `DiscountService` was returning `undefined` for a specific coupon code.
- **Fix**: Write a unit test suite for the `DiscountService` covering all valid and invalid coupon types.

## Best Practices Checklist
- [ ] Mocks cleared between tests?
- [ ] Supertest used for API verification?
- [ ] Service logic isolated from DB in unit tests?

## Final Validation Checklist
- [ ] Do all tests pass in < 2 seconds?
- [ ] Are error states (4xx/5xx) also tested?
