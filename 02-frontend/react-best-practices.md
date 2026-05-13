# React Best Practices: Engineering for Performance

## Purpose
To establish a high-quality standard for React development, ensuring that code is readable, performant, and easy to maintain while avoiding common React-specific anti-patterns.

## Core Principles
1. **Functional First**: Use Functional Components and Hooks. Avoid Class components.
2. **Declarative UI**: Describe *what* the UI should look like for a given state, not *how* to change it.
3. **Immutability**: Never mutate state directly. Use updater functions and spread operators.
4. **Composition over Inheritance**: Build complex UIs by nesting smaller components.

## Recommended Practices

### 1. Hooks Standard
- **Custom Hooks**: Extract complex logic (API calls, form handling, timers) into custom hooks (e.g., `useAuth`, `useFetchData`).
- **Rules of Hooks**: Never call hooks inside loops, conditions, or nested functions.
- **Dependency Arrays**: Always include every variable used inside `useEffect` or `useCallback` in the dependency array.

### 2. State Management
- **Keep State Local**: Don't put everything in global state (Redux/Zustand). If it's only needed in one component, keep it there.
- **Derived State**: Don't store data in state that can be calculated from other state/props.
```javascript
// BAD
const [fullName, setFullName] = useState('');
useEffect(() => { setFullName(`${first} ${last}`); }, [first, last]);

// GOOD
const fullName = `${first} ${last}`;
```

### 3. Performance Optimization
- **Memoization**: Use `React.memo`, `useMemo`, and `useCallback` strategically, but don't over-use them (they have a cost).
- **Key Prop**: Always use unique, stable IDs for list keys (not the array index).

## Step-by-Step Workflow
1. **Draft**: Create the component structure.
2. **State**: Define the minimum necessary state.
3. **Logic**: Implement custom hooks for side effects.
4. **Refine**: Apply memoization if performance profiling shows a need.

## Common Mistakes
- **Giant Components**: Components with 300+ lines of code.
- **Prop Drilling**: Passing props through 5 levels of components (use Context/Zustand instead).
- **Infinite Loops**: Caused by incorrect `useEffect` dependencies.
- **Business Logic in JSX**: Putting complex filtering/sorting directly in the `return` statement.

## Debugging Checklist
- [ ] Is the component re-rendering unnecessarily?
- [ ] Are there any memory leaks in `useEffect` (missing cleanup)?
- [ ] Is the `key` prop unique?

## Production Standards
- **Lazy Loading**: Use `React.lazy` and `Suspense` for route-level code splitting.
- **Error Boundaries**: Wrap major UI sections in Error Boundaries.
- **Proptypes/TypeScript**: Use TypeScript interfaces for all component props.

## AI Assistant Instructions
- Default to TypeScript for all React code.
- Automatically suggest extracting logic into custom hooks if a component grows too large.
- When generating forms, use `react-hook-form` or similar for better performance and validation.

## Real-World Failure Cases
- **Failure**: A list of 1000 items lags because every keystroke in a search bar re-renders the entire list.
- **Diagnosis**: Missing `React.memo` and expensive filtering logic inside the render cycle.
- **Fix**: Memoize the list items and use `useDeferredValue` for the search input.

## Best Practices Checklist
- [ ] Custom hooks used for logic?
- [ ] State is as local as possible?
- [ ] Types/Interfaces defined for all props?

## Final Validation Checklist
- [ ] Zero linting errors?
- [ ] Performant on low-end devices?
