# JWT Rules: Secure Token Management

## Purpose
To ensure that JWTs are used correctly as a stateless authentication mechanism, preventing common vulnerabilities like token forgery, relay attacks, and information leakage.

## Core Principles
1. **Strong Signing**: Use `RS256` (Asymmetric) or `HS512` (Symmetric with long secret). Avoid `none` algorithm.
2. **Minimal Claims**: Only store the `sub` (User ID) and essential roles. No PII.
3. **Strict Validation**: Always validate `exp` (Expiry), `iat` (Issued At), `iss` (Issuer), and `aud` (Audience).
4. **Stateless but Revocable**: Use short-lived tokens and implement a mechanism for revocation (e.g., Refresh Token Blacklist).

## Recommended Configuration

### 1. Header & Payload
- **Algorithm**: `RS256` (Requires a Private/Public key pair).
- **Payload**:
```json
{
  "sub": "user_12345",
  "role": "admin",
  "iat": 1625097600,
  "exp": 1625098500,
  "iss": "https://auth.myapp.com",
  "aud": "https://api.myapp.com"
}
```

### 2. Signing Secrets
- **HS256**: Secret must be at least 64 characters long, random, and stored in `.env`.
- **RS256**: Private key must be kept secret; Public key can be distributed to microservices for local validation.

## Recommended Practices
- **Short Lifetime**: Access tokens should expire in 5-15 minutes.
- **Clock Skew**: Allow for a small clock skew (e.g., 30 seconds) during validation.
- **Header Injection Prevention**: Explicitly check the `alg` header during verification to prevent "Algorithm Switching" attacks.

## Common Mistakes
- **Sensitive Data in Payload**: Storing email or credit card info in the JWT (anyone can base64-decode it).
- **Infinite Expiry**: Tokens that never expire.
- **Weak Secrets**: `process.env.JWT_SECRET || 'secret'`.

## AI Assistant Instructions
- Default to **RS256** for multi-service architectures.
- Always include `exp` and `iss` claims in generated tokens.
- Suggest "Blacklisting" or "JTI (JWT ID)" for critical revocation needs.

## Real-World Failure Cases
- **Failure**: An attacker changes the JWT header from `alg: RS256` to `alg: none`, and the server accepts the token without a signature, allowing the attacker to become `admin`.
- **Fix**: Use a library like `jsonwebtoken` and explicitly pass the allowed algorithms: `jwt.verify(token, secret, { algorithms: ['RS256'] })`.

## Best Practices Checklist
- [ ] RS256 or strong HS256 used?
- [ ] Token expiry < 1 hour?
- [ ] No PII in payload?

## Final Validation Checklist
- [ ] Is the secret/key rotation plan in place?
- [ ] Are claims validated on every request?
