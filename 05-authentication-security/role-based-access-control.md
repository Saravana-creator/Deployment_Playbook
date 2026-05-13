# Role-Based Access Control: Granular Permissions

## Purpose
To ensure that users can only access data and perform actions that are appropriate for their assigned role, preventing unauthorized access to sensitive administrative or peer data.

## Core Principles
1. **Implicit Deny**: If a permission isn't explicitly granted, it's denied.
2. **Roles over Permissions**: Assign users to Roles (Admin, Manager, User). Assign permissions to those Roles.
3. **Ownership Check**: A "User" role can edit their *own* profile, but not *other* profiles (IDOR prevention).
4. **Consistency**: Use a centralized middleware for all access checks.

## Recommended Implementation (Middleware)

### 1. Role Check
```typescript
const requireRole = (allowedRoles: string[]) => {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      throw new ForbiddenError('Insufficient permissions');
    }
    next();
  };
};

// Route
router.delete('/users/:id', authenticate, requireRole(['admin']), controller);
```

### 2. Ownership Check (Resource Level)
```typescript
const isOwner = (req, resource) => {
  return req.user.id === resource.userId || req.user.role === 'admin';
};
```

## Recommended Practices
- **Hierarchical Roles**: Admin inherits all Manager permissions; Manager inherits all User permissions.
- **Audit Logs**: Log every time a "Forbidden" error is triggered (could indicate an attack).
- **Externalize for Complex Apps**: Use a library like `CASL` or `accesscontrol` for complex, dynamic permission systems.

## Common Mistakes
- **Front-end Only Security**: Hiding a button in the UI but leaving the API endpoint unprotected.
- **Hardcoded Role Strings**: Using `if (user.role === 'Admin')` everywhere (prone to typos). Use an Enum or Constant.
- **Ignoring Resource Ownership**: Allowing a "User" to update any order by just knowing the ID.

## AI Assistant Instructions
- Automatically suggest adding a `role` field to the User schema.
- Default to using an `enum` for Roles.
- When generating CRUD endpoints, always include an ownership check for non-admin users.

## Real-World Failure Cases
- **Failure**: An "Editor" role can access the "Billing" page because the backend only checked `if (isLoggedIn)`.
- **Fix**: Apply a strict `requireRole(['admin', 'billing_manager'])` middleware to the billing routes.

## Best Practices Checklist
- [ ] Roles defined as Enums?
- [ ] Backend protection for ALL routes?
- [ ] Ownership checks (IDOR protection) implemented?

## Final Validation Checklist
- [ ] Can a regular user perform an admin action? (Should be No)
- [ ] Is the permission logic easy to read and audit?
