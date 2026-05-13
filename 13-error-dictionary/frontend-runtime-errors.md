# Frontend Runtime Errors: Quick Resolution

## Purpose
Directives for AI agents to fix the most common frontend crashes and build errors.

## AI Assistant Instructions (Match & Fix)

### 1. "Hydration failed because the initial UI does not match..."
- **Cause**: Server-rendered content differs from client-rendered content (common in Next.js).
- **Fix**: Wrap the client-only component in `useEffect` or use a dynamic import with `ssr: false`.
- **Prevention**: Avoid using `window` or browser-only APIs outside of `useEffect`.

### 2. "Cannot read property 'map' of undefined"
- **Cause**: Attempting to iterate over an array that hasn't loaded yet.
- **Fix**: Use optional chaining `data?.map()` or an empty array fallback `(data || []).map()`.
- **Prevention**: Always initialize state with an empty array `useState([])`.

### 3. "Too many re-renders. React limits the number..."
- **Cause**: Updating state inside the render cycle (e.g., calling `setState` directly in a function body).
- **Fix**: Wrap the state update in an `useEffect` or a callback handler (e.g., `onClick={() => setState(val)}`).

## Extraction Prompt Template
> "Diagnose this frontend error: [Error Message]. Use the Error Dictionary to provide a fix and a prevention strategy."

## Token Efficiency Rule
*Output: [Error] -> [Fix] -> [Prevention]. No prose.*
