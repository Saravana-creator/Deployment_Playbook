# State Management: The Source of Truth

## Purpose
To provide a clear strategy for managing data across the application, preventing "state bloat" and ensuring that the UI remains consistent and performant.

## Core Principles
1. **Locality**: Keep state as close to where it's used as possible.
2. **Predictability**: Use unidirectional data flow.
3. **Minimize Global State**: Don't use global stores for data that is only needed by a single branch of the component tree.
4. **Distinguish State Types**: Separate **Server State**, **Global UI State**, and **Local Component State**.

## State Classification

### 1. Server State (Data from APIs)
- **Tool**: React Query (TanStack Query) or SWR.
- **Handling**: Caching, Revalidation, Loading/Error states.

### 2. Global UI State (Auth, Theme, Modals)
- **Tool**: Zustand (Recommended) or React Context.
- **Handling**: Persisted sessions, global settings.

### 3. Local Component State (Form inputs, Toggles)
- **Tool**: `useState`, `useReducer`.
- **Handling**: Transient UI changes.

## Recommended Tool: Zustand
Zustand is preferred over Redux for most modern projects due to its simplicity and small footprint.
```typescript
interface UserState {
  user: User | null;
  setUser: (user: User) => void;
}

export const useUserStore = create<UserState>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
}));
```

## Recommended Practices
- **Custom Selectors**: Use selectors to prevent unnecessary re-renders in Zustand/Redux.
- **Persistent State**: Use middleware to sync global state with `localStorage` (e.g., Auth tokens).
- **Derived Data**: Calculate derived values in the component or store, don't save them to state.

## Common Mistakes
- **Redux for Everything**: Using Redux for a simple "isModalOpen" state.
- **State in Props**: Passing state through 10 levels (Prop Drilling).
- **Manual API State**: Using `useState` and `useEffect` to fetch data (use React Query instead).

## AI Assistant Instructions
- Automatically suggest React Query for any API-related state.
- If a user asks for Redux, check if Zustand or Context API would be simpler.
- Enforce the separation of server data from UI state.

## Real-World Failure Cases
- **Failure**: An application becomes extremely slow because a large global state object is updated on every keystroke in a form.
- **Fix**: Move form state to local `useState` and only update global state on "Submit."

## Best Practices Checklist
- [ ] React Query used for server data?
- [ ] Zustand/Context used for truly global data?
- [ ] No prop drilling?

## Final Validation Checklist
- [ ] Is the state structure flat and normalized?
- [ ] Are re-renders minimized through selectors?
