# Runtime Error Checklist: Execution Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing failures that occur while the application is actively running, ensuring stability and a smooth user experience.

## Failure → Diagnosis → Fix Patterns

### 1. "Uncaught TypeError: Cannot read property of undefined"
- **Diagnosis**: Accessing a property on an object that hasn't been initialized or returned from an API yet.
- **Fix**: Use Optional Chaining (`user?.profile?.name`) or provide a default value. Verify API response structure.

### 2. "Unhandled Rejection (Promise)"
- **Diagnosis**: An async function failed but didn't have a `.catch()` or `try-catch` block.
- **Fix**: Wrap the call in a `try-catch`. Use a global unhandled rejection handler for logging.

### 3. "Maximum update depth exceeded (React)"
- **Diagnosis**: An infinite loop caused by a state update triggering another state update.
- **Fix**: Check `useEffect` dependency arrays. Ensure `setState` isn't called directly in the render body.

### 4. "Memory Leak / Performance Sluggishness"
- **Diagnosis**: Growing memory usage over time, often due to uncleared timers or listeners.
- **Fix**: Use the Browser Profiler to find the leak. Ensure `useEffect` cleanup functions are implemented for `setInterval` and `addEventListener`.

### 5. "Logic Crash (Incorrect state transition)"
- **Diagnosis**: The app is in an impossible state because multiple events fired out of order.
- **Fix**: Use a State Machine (XState) or a robust reducer to handle transitions. Add logging for every state change.

## Step-by-Step Checklist
- [ ] Console checked for unhandled errors?
- [ ] Try-catch blocks present on all async operations?
- [ ] Memory usage stable in the DevTools "Performance" tab?
- [ ] Cleanup functions implemented for all side effects?
- [ ] Error boundary caught the crash?

## Recommended Tools
- **Chrome DevTools Performance Tab**: For profiling.
- **React DevTools Profiler**: For identifying slow components.
- **Sentry / LogRocket**: For production runtime monitoring and replay.

## AI Assistant Instructions
- When a "Crash" is reported, ask for the sequence of user actions leading up to it.
- Suggest "Defensive Programming" patterns (null checks, default values) by default.
- Check for "Race Conditions" in async data fetching.

## Best Practices Checklist
- [ ] Optional chaining used everywhere?
- [ ] Global error handler implemented?
- [ ] Cleanup functions verified?

## Final Validation Checklist
- [ ] Does the app recover gracefully from a component crash?
- [ ] Is the memory usage constant after 10 minutes of use?
