# Authentication & Authorization: The Gatekeepers

## Purpose
To ensure that only valid users can access the system and that they can only perform actions they are explicitly permitted to do, protecting sensitive data and functionality.

## Core Principles
1. **Authentication (AuthN)**: Verification of identity (Login).
2. **Authorization (AuthZ)**: Verification of permissions (What can they do?).
3. **Least Privilege**: Users should only have the minimum permissions necessary.
4. **Fail Securely**: If an auth check fails, the default action should be "Deny."

## Recommended Implementation

### 1. Authentication Strategy
- **JWT (Stateless)**: Recommended for modern APIs. Tokens contain claims and are signed.
- **Session (Stateful)**: Recommended for traditional web apps or where immediate session revocation is critical.

### 2. Authorization (RBAC - Role Based Access Control)
Define roles (Admin, Manager, User) and assign permissions to those roles.
```typescript
const authorize = (roles: string[]) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ message: 'Access Denied' });
    }
    next();
  };
};

// Usage
router.get('/admin-panel', authenticate, authorize(['admin']), controller);
```

## Recommended Practices
- **Never store passwords in plain text**: Use `bcrypt` or `argon2`.
- **Use Secure Cookies**: Set `HttpOnly`, `Secure`, and `SameSite`.
- **Token Expiry**: Use short-lived Access Tokens and longer-lived Refresh Tokens.
- **MFA (Multi-Factor Authentication)**: Implement for critical actions or admin roles.

## Common Mistakes
- **Confusing AuthN and AuthZ**: Checking if a user is logged in but forgetting to check if they own the resource they are deleting.
- **Hardcoded Secrets**: Storing the JWT secret in the code.
- **Missing Revocation**: No way to log out a user if their token is compromised.

## Debugging Checklist
- [ ] Is the `Authorization` header being sent?
- [ ] Is the token expired?
- [ ] Does the user role in the token match the database?

## AI Assistant Instructions
- Default to using JWT with a Refresh Token flow.
- Always include an "Ownership Check" for resource-specific actions (e.g., `user.id === resource.userId`).
- Suggest using a specialized library like `Passport.js` or `NextAuth` for complex flows.

## Real-World Failure Cases
- **Failure**: A user discovers they can change the ID in the URL (`/api/orders/123` -> `/api/orders/124`) and view someone else's order.
- **Diagnosis**: IDOR (Insecure Direct Object Reference) - missing ownership check.
- **Fix**: Verify that the authenticated user's ID matches the `userId` associated with the order.

## Best Practices Checklist
- [ ] RBAC implemented for all sensitive routes?
- [ ] Password hashing used?
- [ ] Tokens have appropriate expiry times?

## Final Validation Checklist
- [ ] Can a regular user access admin routes? (Should be No)
- [ ] Are failed login attempts logged (for security monitoring)?
