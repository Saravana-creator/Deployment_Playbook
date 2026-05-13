# Middleware Guide: The Request Pipeline

## Purpose
To establish a clear understanding of how to use middlewares to modularize cross-cutting concerns (Auth, Logging, Validation) and create a robust request processing pipeline.

## Core Principles
1. **Single Responsibility**: Each middleware should do one thing (e.g., check a token, log a request).
2. **Order Matters**: Middlewares are executed in the order they are defined.
3. **Always Call `next()`**: Ensure the pipeline continues unless an error occurs.
4. **Non-Blocking**: Middlewares should be efficient to avoid slowing down the request.

## Standard Middleware Stack

### 1. Global Security
- **Helmet**: Set security headers.
- **CORS**: Manage cross-origin requests.
- **Rate Limiter**: Prevent brute force/DDoS.

### 2. Request Parsing/Logging
- **Body Parser**: Parse JSON/URL-encoded data.
- **Morgan/Winston**: Log incoming requests.

### 3. Application Logic
- **Authentication**: Verify JWT/Session.
- **Validation**: Validate request body/params (using Zod/Joi).

## Implementation Example
```typescript
// Authentication Middleware
export const authenticate = async (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) throw new UnauthorizedError('Token missing');
  
  const payload = verifyToken(token);
  req.user = payload; // Attach user to request object
  next();
};
```

## Recommended Practices
- **Use "Wrapper" Middlewares**: For injecting services or shared configuration.
- **Route-Specific Middlewares**: Only apply `isAdmin` checks to admin routes.
- **Error Handling at the End**: The global error handler must be the last middleware in the chain.

## Common Mistakes
- **Giant Middlewares**: Putting too much logic in a single middleware function.
- **Incorrect Order**: Putting the `errorHandler` before the routes.
- **State Pollution**: Attaching too much data to the `req` object.

## AI Assistant Instructions
- Suggest using standard middlewares like `helmet` and `cors` for every project.
- Automatically organize middlewares into a dedicated `src/middlewares/` directory.
- Explain the execution flow clearly when adding new middlewares.

## Real-World Failure Cases
- **Failure**: A developer puts the `authenticate` middleware after the `updateUser` route. Anyone can now update any user without a token.
- **Fix**: Move the `authenticate` middleware to the top level or before the specific route definition.

## Best Practices Checklist
- [ ] Middlewares are modular and reusable?
- [ ] Order is logically sound?
- [ ] Security middlewares (Helmet, CORS) present?

## Final Validation Checklist
- [ ] Does every middleware handle errors via `next(err)`?
- [ ] Is the `req` object used sparingly for sharing data between middlewares?
