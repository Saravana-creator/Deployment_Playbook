# Security Debugging: Auditing & Defense

## Purpose
To provide a systematic approach to identifying security vulnerabilities before they are exploited, and a clear methodology for responding to security incidents.

## Core Principles
1. **Be Proactive**: Don't wait for a breach to check your security.
2. **Think Like an Attacker**: Use common attack vectors (OWASP Top 10) to test your own code.
3. **Automate the Boring Stuff**: Use security scanners in your CI/CD pipeline.
4. **Assume Compromise**: Always have a plan for "What if the DB is leaked today?".

## Systematic Auditing Workflow

### 1. Dependency Audit
- Run `npm audit` or `yarn audit` to find known vulnerabilities in libraries.
- Use `Snyk` or `Dependabot` for automated monitoring.

### 2. Static Analysis (SAST)
- Use tools like `ESLint-plugin-security` to find insecure code patterns (e.g., `eval`, `innerHTML`).
- Check for hardcoded secrets using `gitleaks`.

### 3. Dynamic Analysis (DAST)
- Use `OWASP ZAP` or `Burp Suite` to crawl and test the running application for XSS, SQLi, and broken auth.

### 4. Logic Audit
- Manually review Auth & AuthZ logic.
- Can a User become an Admin by changing a field?
- Can a User see another User's private data (IDOR)?

## Recommended Tools
- **Snyk**: Vulnerability scanning for dependencies.
- **OWASP ZAP**: Automated security testing for web apps.
- **Burp Suite**: Professional manual penetration testing tool.
- **Have I Been Pwned API**: To check if user passwords have been compromised in other breaches.

## Incident Response Steps
1. **Containment**: Isolate the affected systems (e.g., block an IP, disable a feature).
2. **Eradication**: Identify and remove the root cause (e.g., patch the vulnerability).
3. **Recovery**: Restore data from backups and re-enable services.
4. **Post-Mortem**: Document what happened, why, and how to prevent it.

## Common Mistakes
- **Ignoring Audit Warnings**: Leaving "moderate" vulnerabilities in production for months.
- **No Rate Limiting on Debug Endpoints**: Leaving `/debug/user-info` open to the world.
- **Security through Obscurity**: Thinking that changing a URL makes it "secure" without authentication.

## AI Assistant Instructions
- When a user provides code, automatically scan for common security pitfalls.
- Suggest "Security Headers" and "CSP" for every web project.
- Provide a "Security Audit" checklist for every major feature release.

## Real-World Failure Cases
- **Failure**: A developer leaves a "test" account with the password `password123` in the production database. An attacker finds it and uses the admin privileges to dump the entire user table.
- **Fix**: Implement a script that checks for weak passwords in admin roles and ensure test data is never moved to production.

## Best Practices Checklist
- [ ] Regular dependency audits performed?
- [ ] Static analysis tools integrated into CI/CD?
- [ ] Incident response plan documented?

## Final Validation Checklist
- [ ] Is the application hardened against the OWASP Top 10?
- [ ] Are all security patches up to date?
