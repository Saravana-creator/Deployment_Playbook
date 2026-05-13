# Routing Guide: Navigating Complex Apps

## Purpose
To establish a robust, scalable routing architecture that handles authentication, nested layouts, and performance through code-splitting and intelligent navigation.

## Core Principles
1. **Centralized Configuration**: Define routes in a single location (or modularized by feature).
2. **Declarative Navigation**: Prefer `<Link>` and `<Navigate>` over programmatic `history.push` where possible.
3. **Type Safety**: Use typed route paths to prevent broken links.
4. **Performance**: Implement route-level code splitting (Lazy Loading).

## Recommended Pattern (React Router 6+)

### 1. The Route Object Structure
```typescript
const routes = [
  {
    path: '/',
    element: <MainLayout />,
    children: [
      { index: true, element: <HomePage /> },
      { path: 'products', element: <ProductsPage /> },
    ],
  },
  {
    path: '/admin',
    element: <ProtectedRoute role="admin"><AdminLayout /></ProtectedRoute>,
    children: [
      { path: 'dashboard', element: <Dashboard /> },
    ],
  },
];
```

### 2. Protected Routes (RBAC)
Wrap sensitive routes in an authentication/authorization guard component.

### 3. Lazy Loading
```typescript
const Dashboard = lazy(() => import('./pages/Dashboard'));

// In the router
<Suspense fallback={<PageLoader />}>
  <Dashboard />
</Suspense>
```

## Recommended Practices
- **Use Nested Routes**: For layouts that persist across multiple sub-pages (e.g., Sidebars).
- **Slug Naming**: Use kebab-case for URLs (`/user-profile` instead of `/userProfile`).
- **Loading States**: Always provide a skeleton or spinner during route transitions.

## Common Mistakes
- **Giant Main File**: Putting 50 `<Route>` tags in `App.tsx`.
- **Direct Link Strings**: Using `<Link to="/users/123/profile">` instead of a route helper.
- **Missing 404**: Forgetting to implement a "Catch-all" page.

## Debugging Checklist
- [ ] Does the URL update correctly?
- [ ] Does the page scroll to top on navigation?
- [ ] Is the auth guard redirecting back after login?

## AI Assistant Instructions
- Automatically suggest route-level code splitting for new pages.
- Ensure that the "Not Found" (404) route is always present.
- When generating links, verify they match the established route configuration.

## Real-World Failure Cases
- **Failure**: A user refreshes a protected page and gets redirected to the home page because the auth state wasn't initialized yet.
- **Fix**: Implement a "Global Loading" state that waits for the auth session to resolve before mounting the router.

## Best Practices Checklist
- [ ] Lazy loading implemented?
- [ ] Protected routes correctly guarded?
- [ ] 404 page exists?

## Final Validation Checklist
- [ ] No "broken link" warnings in console?
- [ ] Layout transitions are smooth?
