# JWT, Cookies & Sessions: The Implementation Guide

## Purpose
To provide deep technical clarity on the different mechanisms for maintaining user state across requests, ensuring that the chosen method is implemented securely and efficiently.

## Comparison Table

| Feature | JWT (Stateless) | Sessions (Stateful) |
| :--- | :--- | :--- |
| **Storage** | Client (Cookie/Local) | Server (DB/Redis) |
| **Revocation** | Difficult (until expiry) | Easy (delete from DB) |
| **Scalability** | High (No DB lookups) | Lower (Requires shared DB) |
| **Security** | High (if signed/encrypted) | High (if using Secure Cookies) |

## Implementation Standards

### 1. The Secure JWT Flow
- **Access Token**: Short-lived (15 mins). Stored in memory or Secure Cookie.
- **Refresh Token**: Longer-lived (7 days). Stored in `HttpOnly` Cookie.
- **Rotation**: Issue a new Refresh Token every time an Access Token is refreshed to prevent reuse.

### 2. Cookie Security Configuration
```javascript
res.cookie('token', token, {
  httpOnly: true, // Prevents XSS access
  secure: true,   // Only sent over HTTPS
  sameSite: 'Lax', // Prevents CSRF
  maxAge: 3600000  // 1 hour
});
```

### 3. Session Revocation (Redis Example)
```javascript
// Logout
const logout = async (req, res) => {
  const sessionId = req.cookies.sessionId;
  await redis.del(`session:${sessionId}`);
  res.clearCookie('sessionId');
};
```

## Recommended Practices
- **Use RS256**: Use Asymmetric signing (Public/Private key) for JWTs instead of HS256 (Secret).
- **Claim Minimization**: Only store essential data in the JWT (e.g., `sub`, `role`). Never store PII.
- **Audience & Issuer**: Always validate `aud` and `iss` claims to prevent token relay attacks.

## Common Mistakes
- **Storing JWT in LocalStorage**: Exposed to XSS attacks.
- **Infinite Sessions**: Never expiring a session or token.
- **Weak Secrets**: Using `my_secret` as the signing key.

## AI Assistant Instructions
- Default to **HttpOnly Cookies** for token storage.
- If the user needs "Force Logout," recommend a Session-based or Refresh Token Blacklist approach.
- Always include a "Refresh Token" endpoint when generating Auth logic.

## Real-World Failure Cases
- **Failure**: A user logs out, but their JWT is still valid for 2 hours. A hacker steals the token and accesses the account.
- **Fix**: Use short-lived Access Tokens (10 mins) or implement a server-side blacklist for revoked tokens.

## Best Practices Checklist
- [ ] HttpOnly and Secure flags set?
- [ ] JWT claims minimized?
- [ ] Refresh token rotation implemented?

## Final Validation Checklist
- [ ] Is the secret/private key stored in `.env`?
- [ ] Does the app handle token expiry gracefully on the frontend?
