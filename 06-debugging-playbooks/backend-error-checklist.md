# Backend Error Checklist: Server-Side Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing backend failures, ensuring API reliability and data consistency.

## Failure → Diagnosis → Fix Patterns

### 1. "Server is returning 500 Internal Server Error"
- **Diagnosis**: Unhandled exception in the code or a crashed database connection.
- **Fix**: Check the server logs (Stdout/Sentry). Wrap the failing logic in a `try-catch`. Check DB connectivity.

### 2. "API is returning 401 Unauthorized"
- **Diagnosis**: Missing or expired JWT/Session cookie.
- **Fix**: Check the `Authorization` header. Verify the token expiry (`exp`). Ensure the JWT secret matches the server configuration.

### 3. "Changes aren't being saved to the Database"
- **Diagnosis**: Validation failure or a transaction rollback.
- **Fix**: Check for a `400 Bad Request` response. Inspect the database logs for constraint violations (Unique, Foreign Key).

### 4. "Timeout / Request hangs"
- **Diagnosis**: Deadlock, infinite loop, or a blocking long-running task.
- **Fix**: Check for `await` on all async calls. Ensure all code paths call `res.send()` or `next()`. Check for database locks.

### 5. "CORS Error in the Browser"
- **Diagnosis**: Backend is not whitelisting the frontend origin.
- **Fix**: Check the `cors` middleware configuration. Ensure `ALLOWED_ORIGINS` in `.env` is correct.

## Step-by-Step Checklist
- [ ] Server logs checked for stack traces?
- [ ] Environment variables (.env) verified?
- [ ] Database connection is active?
- [ ] Request payload matches the validation schema?
- [ ] All async calls are awaited?

## Recommended Tools
- **Postman / Insomnia**: For testing endpoints in isolation.
- **Pino-Pretty / Morgan**: For readable local logs.
- **Sentry / Datadog**: For production error tracking.

## AI Assistant Instructions
- When a user reports a backend error, ask for the HTTP status code and the response body.
- Suggest "Logging Middleware" to see exactly what data the server is receiving.
- Verify that the error is not a simple "Environment Variable" mismatch.

## Best Practices Checklist
- [ ] Try-catch used on all async controllers?
- [ ] Meaningful HTTP status codes returned?
- [ ] Sensitive info removed from error responses?

## Final Validation Checklist
- [ ] Is the fix verified with a Postman/CURL request?
- [ ] Does the fix handle edge cases (null inputs, empty strings)?
