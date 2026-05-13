# CORS Error Fixes: The Definitive Guide

## Purpose
To provide instant solutions for one of the most common and frustrating web errors, ensuring that the frontend can communicate with the backend securely.

## Failure → Diagnosis → Fix Patterns

### 1. "Access to fetch at ... has been blocked by CORS policy"
- **Diagnosis**: The Origin (Frontend URL) is not in the Backend's `Allow-Origin` whitelist.
- **Fix**: Add the frontend URL (e.g., `http://localhost:3000`) to the `cors` middleware origin list on the backend.

### 2. "The 'Access-Control-Allow-Origin' header contains multiple values"
- **Diagnosis**: You have multiple CORS middlewares or both Nginx and Node are adding the header.
- **Fix**: Remove one of the layers. Standardize on either the application layer (Node) or the server layer (Nginx).

### 3. "The value of the 'Access-Control-Allow-Credentials' header in the response is '' which must be 'true'"
- **Diagnosis**: The frontend is sending cookies (`credentials: include`), but the backend has `credentials: false`.
- **Fix**: Set `credentials: true` in the backend CORS configuration.

### 4. "Response to preflight request doesn't pass access control check"
- **Diagnosis**: The browser's `OPTIONS` request failed because the backend doesn't handle the pre-flight request correctly.
- **Fix**: Ensure the `cors` middleware is placed **before** all other routes. Verify that the allowed methods include the one you are using (e.g., `PUT`, `DELETE`).

### 5. "CORS Error only in Production"
- **Diagnosis**: The `ALLOWED_ORIGINS` environment variable is missing or set to `localhost`.
- **Fix**: Update the production environment variables to include the actual production domain.

## Recommended Practices
- **Check the Origin Header**: Use the browser "Network" tab to see exactly what `Origin` is being sent.
- **Use the `cors` Package**: Don't manually set headers if you can use a well-tested library.
- **Strict Protocol**: Remember that `http://` and `https://` are different origins.

## AI Assistant Instructions
- When a user reports a CORS error, ask for the "Request Method" and the "Origin" from the Network tab.
- Automatically check if the user is trying to use cookies with a wildcard `*` origin (which is not allowed).
- Suggest checking the Nginx/Reverse Proxy config if the backend code looks correct.

## Best Practices Checklist
- [ ] Frontend origin whitelisted?
- [ ] Credentials correctly configured?
- [ ] OPTIONS requests handling is active?

## Final Validation Checklist
- [ ] Can the frontend make a POST/PUT request without errors?
- [ ] Are headers like `Authorization` and `Content-Type` allowed?
