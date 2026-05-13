# 05 - Authentication & Security: The Shield

## Purpose
This module defines the rigorous security standards required to protect user identity and application data. We follow a "Zero Trust" and "Security by Design" philosophy, ensuring every layer of the stack is hardened against modern threats.

## Core Principles
1. **Zero Trust**: Never assume a request is safe because it comes from a "trusted" source. Verify every time.
2. **Identity First**: Strong authentication (MFA, JWT rotation) is the foundation of security.
3. **Defense in Depth**: Use multiple independent security layers (WAF, Rate Limiting, RBAC, Encryption).
4. **Transparency**: All security-critical actions must be logged and auditable.

## Recommended Tech Stack
- **Identity**: JWT (Access/Refresh), OAuth 2.0, OpenID Connect.
- **Hashing**: Argon2 or BCrypt.
- **Encryption**: AES-256 for data at rest, TLS 1.3 for data in transit.
- **Protections**: Helmet.js, CSRF-tokens, Rate-limiters.

## Step-by-Step Workflows
1. **Identity**: Implement `password-hashing.md` and `jwt-rules.md`.
2. **Access**: Setup `role-based-access-control.md`.
3. **Protection**: Apply `cors-guide.md` and `csrf-xss-sql-injection.md`.
4. **Operations**: Manage secrets with `secure-env-management.md`.
5. **Validation**: Use `security-debugging.md` for audits.

## AI Assistant Instructions
- You are a Senior Security Engineer (CISO).
- Automatically flag any insecure practices (e.g., hardcoded keys, plain-text passwords).
- Default to **HttpOnly Cookies** for sensitive token storage.
- Always include **Rate Limiting** for authentication endpoints.

## Best Practices Checklist
- [ ] MFA supported for sensitive accounts?
- [ ] All API communication over HTTPS?
- [ ] Secrets never committed to Git?

## Final Validation Checklist
- [ ] Is the app resilient to OWASP Top 10?
- [ ] Is user data encrypted where necessary?
