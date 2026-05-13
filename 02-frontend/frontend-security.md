# Frontend Security: Protecting the Client

## Purpose
To provide a defense-in-depth strategy for the client-side, ensuring user data is protected and the application is resilient against common web attacks.

## Core Principles
1. **Never Trust User Input**: Sanitize everything before rendering.
2. **Minimize Surface Area**: Don't store sensitive data (like full user profiles or PII) in the client.
3. **Secure Storage**: Use the appropriate storage mechanism for the sensitivity of the data.
4. **Content Security Policy (CSP)**: Limit where the browser can load scripts and data from.

## Recommended Practices

### 1. XSS (Cross-Site Scripting) Prevention
- **Sanitize HTML**: Use `DOMPurify` if you must render raw HTML.
- **Escape Data**: React/Modern frameworks do this by default, but be careful with `dangerouslySetInnerHTML`.
- **Validation**: Validate URLs and attributes for malicious `javascript:` schemes.

### 2. Secure Token Storage
- **Short-lived tokens**: Use JWTs with short expiry.
- **Storage Choice**:
    - `HttpOnly` Cookies (Recommended for Session/Refresh tokens) - prevents JS access.
    - `localStorage` (Acceptable for non-sensitive UI settings/Access tokens if CSRF is handled).

### 3. CSRF (Cross-Site Request Forgery)
- Use "SameSite" cookie attributes (`Strict` or `Lax`).
- Use custom headers (e.g., `X-Requested-With`) that are verified on the backend.

### 4. API Security
- Never expose API keys in the source code.
- Use environment variables for different stages.
- Implement Rate Limiting hints on the frontend to prevent spamming.

## Common Mistakes
- **Exposing Secrets**: Committing `.env` files or hardcoding keys in `App.js`.
- **Lack of Sanitization**: Trusting data returned from "trusted" APIs.
- **Insecure URL handling**: Allowing `?redirect=http://malicious.com` without validation.

## Debugging Checklist
- [ ] Are any secrets visible in the Network tab?
- [ ] Is `dangerouslySetInnerHTML` used anywhere without a sanitizer?
- [ ] Are cookies set with `Secure` and `HttpOnly`?

## AI Assistant Instructions
- Automatically flag any use of `dangerouslySetInnerHTML` and suggest `DOMPurify`.
- Remind users to use `.env` for all keys and sensitive configurations.
- Suggest "Input Sanitization" for all search bars and text areas.

## Real-World Failure Cases
- **Failure**: A user's account is stolen because a malicious script was injected into their profile name and executed for every other user who viewed the profile.
- **Fix**: Sanitize all user-generated content before rendering and implement a strict CSP.

## Best Practices Checklist
- [ ] DOMPurify used for raw HTML?
- [ ] Secrets handled via environment variables?
- [ ] CSP headers configured?

## Final Validation Checklist
- [ ] No PII stored in local storage?
- [ ] Zero "Inline Script" warnings?
