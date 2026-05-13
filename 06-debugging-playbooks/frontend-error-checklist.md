# Frontend Error Checklist: Rapid Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing common frontend issues, ensuring that UI/UX bugs are resolved with minimal downtime.

## Failure → Diagnosis → Fix Patterns

### 1. "The screen is white / Component crashed"
- **Diagnosis**: Unhandled JS error, often a "Cannot read property of null."
- **Fix**: Check the Console for the stack trace. Wrap the component in an **Error Boundary**. Add optional chaining (`data?.user?.name`).

### 2. "Changes are not reflecting"
- **Diagnosis**: Browser cache or HMR (Hot Module Replacement) failure.
- **Fix**: Hard refresh (`Cmd+Shift+R` or `Ctrl+F5`). Check if the build command is running. Restart the dev server.

### 3. "API data is missing in the UI"
- **Diagnosis**: State hasn't updated or the API returned an empty array.
- **Fix**: Check the **Network Tab**. If the data is there, check the **React DevTools** to see if the state was set correctly.

### 4. "Layout is broken / Element is hidden"
- **Diagnosis**: CSS conflict, z-index issue, or overflow hidden.
- **Fix**: Use "Inspect Element". Toggle styles on/off. Check for `position: absolute` parents or `z-index: 9999` conflicts.

### 5. "Infinite Re-renders"
- **Diagnosis**: State update inside a `useEffect` without a proper dependency array.
- **Fix**: Add the missing dependency or use a functional update `setState(prev => prev + 1)`.

## Step-by-Step Checklist
- [ ] Console checked for red errors?
- [ ] Network tab verified (Status 200)?
- [ ] React DevTools inspected (Props/State)?
- [ ] Hard refresh performed?
- [ ] `.env` variables verified for frontend URLs?

## Recommended Tools
- **Browser DevTools**: Elements, Console, Network.
- **React DevTools**: Component tree, Hooks, Profiler.
- **Lighthouse**: For performance and accessibility issues.

## AI Assistant Instructions
- When a user says "the UI is broken," ask for a screenshot and the console output.
- Suggest "Skeleton Screens" if the issue is slow data loading.
- Automatically check for common React anti-patterns in the provided code.

## Best Practices Checklist
- [ ] Optional chaining used for nested data?
- [ ] Error boundaries in place?
- [ ] Dependency arrays in hooks are complete?

## Final Validation Checklist
- [ ] Fix verified on both Chrome and Safari?
- [ ] UI looks consistent across screen sizes?
