# Error Handling: Graceful Failures

## Purpose
To provide a consistent, predictable, and informative way to handle failures across the backend, ensuring that users receive helpful feedback and developers can diagnose issues quickly.

## Core Principles
1. **Centralized Management**: All errors should flow through a single global error handler.
2. **Standardized Format**: Every error response must follow the same JSON structure.
3. **No Leakage**: Never expose raw stack traces or database details to the client in production.
4. **Meaningful Codes**: Use appropriate HTTP status codes (4xx/5xx).

## Recommended Implementation

### 1. Custom Error Class
```typescript
class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}
```

### 2. Global Error Middleware
```typescript
export const errorHandler = (err: any, req: Request, res: Response, next: NextFunction) => {
  const statusCode = err.statusCode || 500;
  const message = err.message || 'Internal Server Error';

  res.status(statusCode).json({
    status: 'error',
    statusCode,
    message,
    stack: process.env.NODE_ENV === 'development' ? err.stack : undefined,
  });
};
```

## Recommended Practices
- **Async/Await Wrapper**: Use a utility to wrap async controllers to avoid repetitive try-catch blocks.
- **Log Everything (Internally)**: Log the full error object on the server for debugging.
- **User-Friendly Messages**: Translate technical errors (e.g., `E11000 duplicate key`) into user-friendly ones (`Email already exists`).

## Common Mistakes
- **Empty Catch Blocks**: `catch (e) {}` - The silent killer of applications.
- **Returning Strings**: Sending `res.send('Error')` instead of a structured JSON object.
- **Missing Status Codes**: Defaulting to 200 OK even when something fails.

## AI Assistant Instructions
- Automatically suggest a centralized `errorHandler` for new projects.
- Use `AppError` subclasses (e.g., `NotFoundError`, `UnauthorizedError`) for specific failures.
- Ensure that the `stack` trace is hidden in production.

## Real-World Failure Cases
- **Failure**: A user gets a raw SQL error message saying `Table 'users' not found`, giving a hacker information about the database structure.
- **Fix**: Catch database errors and return a generic `Internal Server Error` while logging the real error to a monitoring service like Sentry.

## Best Practices Checklist
- [ ] Global error middleware present?
- [ ] Custom error classes used?
- [ ] No stack traces in production?

## Final Validation Checklist
- [ ] Are error responses consistent?
- [ ] Is every async route protected from unhandled rejections?
