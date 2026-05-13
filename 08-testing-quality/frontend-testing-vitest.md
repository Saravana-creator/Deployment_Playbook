# Frontend Testing with Vitest: Fast UI Verification

## Purpose
To provide a specialized workflow for testing modern React applications using Vitest, emphasizing speed, simplicity, and a "User-Centric" approach to testing components.

## Core Principles
1. **Test Behavior, not Implementation**: Focus on what the user sees and interacts with.
2. **Speed**: Vitest's HMR-like speed should allow for a continuous testing workflow.
3. **Accessibility**: Use `testing-library` to select elements the way a screen reader would (e.g., `getByRole`).

## Recommended Implementation

### 1. Component Testing
```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from './LoginForm';

test('submitting the form calls the login handler', async () => {
  const onLogin = vi.fn();
  render(<LoginForm onSubmit={onLogin} />);
  
  await userEvent.type(screen.getByLabelText(/email/i), 'test@example.com');
  await userEvent.click(screen.getByRole('button', { name: /login/i }));
  
  expect(onLogin).toHaveBeenCalledWith({ email: 'test@example.com' });
});
```

### 2. Testing Hooks
Use `renderHook` from `@testing-library/react`.

## Recommended Practices
- **Use `user-event`**: It better simulates real user interactions (like focus and tab order) compared to `fireEvent`.
- **Global Setup**: Configure Vitest to automatically clean up after each test and include a global `expect` extend (e.g., `@testing-library/jest-dom`).
- **Mock Service Worker (MSW)**: Always use MSW to mock API responses in component tests.

## Common Mistakes
- **Selecting by CSS Class**: `container.querySelector('.btn-primary')` (Fragile; use `getByRole`).
- **Not Awaiting Async Actions**: Forgetting to use `await` or `waitFor` for elements that appear after a state update.
- **Manual Cleanup**: Not using `cleanup()` (though most modern setups handle this automatically).

## AI Assistant Instructions
- Default to **Vitest** for all React/Vite projects.
- Suggest "Snapshot Testing" only for stable UI components that rarely change.
- Automatically provide the `vitest.config.ts` setup.

## Real-World Failure Cases
- **Failure**: A developer changes the button text from "Login" to "Sign In". Because the tests used `getByText('Login')`, all tests fail even though the functionality is correct.
- **Fix**: Use `getByRole('button', { name: /login|sign in/i })` or a dedicated `data-testid`.

## Best Practices Checklist
- [ ] getByRole used instead of CSS selectors?
- [ ] MSW used for API mocking?
- [ ] user-event used for interactions?

## Final Validation Checklist
- [ ] Do tests pass in "Watch" mode?
- [ ] Is the coverage report accurate?
