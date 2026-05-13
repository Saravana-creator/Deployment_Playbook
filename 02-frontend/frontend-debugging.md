# Frontend Debugging: Systematic Diagnosis

## Purpose
To provide a structured approach to identifying, isolating, and resolving frontend issues, reducing the "guess and check" cycle and improving developer efficiency.

## Core Principles
1. **Reproducibility**: If you can't reproduce it, you can't fix it.
2. **Isolate the Variable**: Change one thing at a time.
3. **Trace the Data**: Follow the data from the API response to the final UI render.
4. **Use Your Tools**: Master the Browser DevTools and React DevTools.

## Systematic Debugging Workflow

### 1. The Console Audit
Check for Red (Errors), Yellow (Warnings), and Blue (Logs).
- Pay attention to `CORS` errors, `404` Not Found, and `TypeError`.

### 2. The Network Inspector
Check the "Network" tab for:
- Response codes (200, 401, 500).
- Payload structure (does the JSON match your types?).
- Latency (is the request timing out?).

### 3. Component Inspection (React DevTools)
- Check component **Props** and **State**.
- Use the **Profiler** to identify slow re-renders.
- Check the **Hooks** tree.

### 4. DOM & Styles
- Use "Inspect Element" to verify computed styles.
- Check for z-index issues or elements being covered by invisible overlays.

## Recommended Tools
- **React DevTools**: Mandatory for state/prop inspection.
- **Redux/Zustand DevTools**: To see state changes over time.
- **Lighthouse**: For performance and accessibility audits.
- **Sentry/LogRocket**: For production error tracking and session replay.

## Common Mistakes
- **Guessing**: Changing code without understanding why the error is happening.
- **Ignoring Warnings**: Let console warnings pile up until they hide real errors.
- **Not Testing Mobile**: Assuming a bug doesn't exist just because it works on desktop.

## Debugging Checklist
- [ ] Is the error client-side or server-side?
- [ ] Does it persist after clearing the browser cache?
- [ ] Does it only happen on specific browsers?

## AI Assistant Instructions
- When a user reports a bug, ask for the console output and network logs first.
- Suggest using `debugger;` statements or breakpoints instead of excessive `console.log`.
- Provide "Hypothesis -> Test -> Fix" patterns for complex issues.

## Real-World Failure Cases
- **Failure**: A bug is reported where "The button doesn't work," but the developer can't reproduce it because it only happens when the user is logged in with an expired token.
- **Fix**: Check the "Network" tab for 401 errors and verify the token refresh logic.

## Best Practices Checklist
- [ ] Is the bug reproduced in isolation?
- [ ] Are logs removed before merging?
- [ ] Is a regression test added (if possible)?

## Final Validation Checklist
- [ ] Is the root cause identified?
- [ ] Is the fix verified across browsers?
