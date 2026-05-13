# Security Audit Prompt: The Defensive Engineer

## Purpose
To provide a structured framework for AI models to audit code for vulnerabilities, ensuring that security is never an afterthought. Optimized for rapid scanning and high precision.

## Core Principles
1. **Trust Nothing**: Assume all external inputs (API, DB, User) are malicious.
2. **Layered Defense**: Audit for multiple points of failure.
3. **OWASP Alignment**: Focus on Top 10 vulnerabilities (SQLi, XSS, CSRF, etc.).
4. **Least Privilege**: Ensure components only have the access they absolutely need.

## AI Assistant Instructions (Audit Workflow)
When performing a security audit, follow these exact steps:
1. **Scan for Hardcoded Secrets**: Identify strings that look like API keys, passwords, or tokens.
2. **Validate Input Handling**: Check every `req.body`, `req.query`, and URL parameter for sanitization.
3. **Audit Auth Logic**: Verify that protected routes have robust middleware checks.
4. **Data Exposure**: Ensure PII (Personally Identifiable Information) is not leaked in error messages or logs.

## Security Audit Prompt Template
> "Audit the following code for the OWASP Top 10 vulnerabilities. Identify specific line numbers where risks exist, explain the exploit vector, and provide the 'Defensive Fix'. Priority: Critical > High > Medium."

## Checklist for AI Verification
- [ ] Have I checked for SQL Injection in DB queries?
- [ ] Is CORS configured with a strict whitelist?
- [ ] Are headers like `Helmet` or `CSP` present?
- [ ] Is sensitive data encrypted at rest and in transit?

## Token Efficiency Rule
*Do not provide general security theory. Only output: [File/Line] -> [Vulnerability] -> [Recommended Fix].*
