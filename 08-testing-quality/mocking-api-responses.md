# Mocking API Responses: Controlled Environments

## Purpose
To provide a standard methodology for simulating API responses during testing, allowing for the verification of "Error States," "Loading States," and "Empty States" without a real backend.

## Recommended Tool: MSW (Mock Service Worker)
MSW is the industry standard for mocking because it intercepts requests at the network level, allowing you to use your real fetching logic (Axios/Fetch).

### 1. Handler Definition
```typescript
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/user', (req, res, ctx) => {
    return res(ctx.status(200), ctx.json({ name: 'John Doe' }));
  }),
  rest.post('/api/login', (req, res, ctx) => {
    return res(ctx.status(401), ctx.json({ message: 'Invalid credentials' }));
  }),
];
```

### 2. Test Setup
```typescript
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## Recommended Practices
- **Mock the Endpoint, not the Function**: Mocking the network call (`MSW`) is better than mocking the Axios function (`jest.mock`), as it tests your data parsing logic.
- **Dynamic Mocks**: Pass parameters to your handlers to return different data based on the request.
- **Reuse Handlers**: Use the same handlers for local development (Storybook) and testing.

## Common Mistakes
- **Hardcoded Global Mocks**: Setting a mock once that affects all tests (causing unexpected behavior). Use `afterEach(() => server.resetHandlers())`.
- **Incomplete Mocks**: Forgetting to mock the "Error" path.
- **Out of Sync Mocks**: Your mock returns `{ user: {} }` but the real API now returns `{ data: { user: {} } }`.

## AI Assistant Instructions
- Default to **MSW** for all frontend data-fetching tests.
- Provide a `src/mocks/handlers.ts` file for new projects.
- Suggest "Chaos Testing" by randomly returning 500 errors in mocks to test app resilience.

## Real-World Failure Cases
- **Failure**: An app crashes because it didn't handle a "404 Not Found" from an API. Because the developer only tested with a real, working API, the bug was never found.
- **Fix**: Use MSW to simulate a 404 response and verify that the UI shows a "Not Found" message instead of crashing.

## Best Practices Checklist
- [ ] MSW used for network interception?
- [ ] Error states (4xx/5xx) tested?
- [ ] Handlers reset between tests?

## Final Validation Checklist
- [ ] Do tests pass without an active internet connection?
- [ ] Does the UI handle all simulated API states correctly?
