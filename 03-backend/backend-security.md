# Backend Security: Hardening the Server

## Purpose
To provide a comprehensive set of security controls that protect the backend from common attacks and ensure the confidentiality, integrity, and availability of data.

## Core Principles
1. **Never Trust the Client**: Validate and sanitize all inputs.
2. **Minimize Privileges**: The app should only have the permissions it needs.
3. **Secure the Communication**: Use TLS/SSL everywhere.
4. **Assume Breach**: Design the system so that even if one component is compromised, the rest remains secure.

## The Security Stack

### 1. HTTP Headers (Helmet)
Use `helmet` to set secure headers:
- `Content-Security-Policy` (CSP)
- `X-Frame-Options` (Prevents Clickjacking)
- `Strict-Transport-Security` (HSTS)

### 2. Rate Limiting
Prevent brute force and DDoS by limiting requests per IP.
```javascript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per window
});
```

### 3. SQL Injection / NoSQL Injection
Use ORMs or Parameterized Queries. Never use string interpolation for queries.
```javascript
// BAD
db.query(`SELECT * FROM users WHERE id = ${req.body.id}`);

// GOOD
db.query('SELECT * FROM users WHERE id = $1', [req.body.id]);
```

## Recommended Practices
- **Use a Security Scanner**: Run `npm audit` and `snyk` regularly.
- **Regular Backups**: Ensure the database is backed up and the recovery process is tested.
- **Audit Logs**: Record all administrative actions and security-sensitive events.

## Common Mistakes
- **Exposing Stack Traces**: Giving attackers a map of your code.
- **Using Outdated Libraries**: Vulnerabilities in dependencies are a top attack vector.
- **Default Credentials**: Leaving the default database password as `root`.

## AI Assistant Instructions
- Automatically include `helmet` and `express-rate-limit` in backend boilerplate.
- Flag any use of raw string interpolation in database queries.
- Suggest "Environment Variable Audits" to ensure no secrets are missing.

## Real-World Failure Cases
- **Failure**: A developer uses `eval()` to parse JSON. An attacker sends a payload that deletes all files on the server.
- **Fix**: Never use `eval()`. Use `JSON.parse()` and rigorous validation.

## Best Practices Checklist
- [ ] Helmet headers enabled?
- [ ] Rate limiting implemented for Auth routes?
- [ ] No raw queries used?

## Final Validation Checklist
- [ ] Is the app scan-free by tools like Snyk?
- [ ] Are all dependencies up to date?
