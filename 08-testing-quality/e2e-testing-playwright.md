# E2E Testing with Playwright: The User's Perspective

## Purpose
To verify the entire application stack by simulating real user actions in a real browser, ensuring that critical business paths (Login, Checkout, etc.) are always functional.

## Core Principles
1. **Golden Flows Only**: Only test the most important "Happy Paths" and critical "Error States."
2. **Real Environment**: Run tests against a staging-like environment with a real DB and API.
3. **Cross-Browser**: Test on Chromium, Firefox, and WebKit (Safari).
4. **Resilience**: Use "Auto-waiting" and "Locators" to avoid flaky tests caused by slow networks or animations.

## Recommended Implementation
```typescript
import { test, expect } from '@playwright/test';

test('User can search for a product and add it to cart', async ({ page }) => {
  await page.goto('https://myapp.com');
  
  // Search
  await page.fill('[data-testid="search-input"]', 'Laptop');
  await page.press('[data-testid="search-input"]', 'Enter');
  
  // Verify Results
  await expect(page.locator('text=Results for "Laptop"')).toBeVisible();
  
  // Add to Cart
  await page.click('text=Add to Cart');
  await expect(page.locator('[data-testid="cart-count"]')).toHaveText('1');
});
```

## Recommended Practices
- **Use `data-testid`**: Avoid using CSS selectors or text that might change. Use dedicated test attributes.
- **Trace Viewer**: Enable the Playwright Trace Viewer in CI to debug failed tests with video and snapshots.
- **Parallelization**: Run tests in parallel to keep the CI pipeline fast.

## Common Mistakes
- **Testing Logic in E2E**: Using E2E to test "if 2+2=4" (Use Unit tests instead).
- **Hardcoded Timeouts**: `await page.waitForTimeout(5000)` (Use `expect(...).toBeVisible()` instead).
- **Not Cleaning State**: Leaving a "Test User" in the database that breaks the next run.

## AI Assistant Instructions
- Automatically suggest `Playwright` for any request related to "UI Testing" or "Regression Testing."
- Enforce the use of `data-testid` in all React component generations.
- Provide a `playwright.config.ts` template for new projects.

## Real-World Failure Cases
- **Failure**: A CSS change accidentally hides the "Pay Now" button on mobile devices. All unit tests pass, but the company loses sales for 12 hours.
- **Fix**: Implement an E2E test that covers the "Checkout" flow on both Desktop and Mobile viewports.

## Best Practices Checklist
- [ ] data-testid used for locators?
- [ ] No hardcoded sleep/timeout?
- [ ] Tests run in parallel?

## Final Validation Checklist
- [ ] Do tests pass on Chromium, Firefox, and Safari?
- [ ] Is there a video/trace for every failure in CI?
