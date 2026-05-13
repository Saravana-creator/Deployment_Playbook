# Input Validation: Data Integrity at the Gate

## Purpose
To ensure that all data entering the system is valid, safe, and formatted correctly, preventing database corruption, application crashes, and security vulnerabilities like SQL injection.

## Core Principles
1. **Validate Early**: Validate input as the very first step in the Controller/Handler.
2. **Schema-First**: Use a centralized schema library (Zod, Joi, Class-validator).
3. **Fail Fast**: Return a 400 Bad Request immediately if validation fails.
4. **Sanitize & Normalize**: Strip unknown fields and trim strings.

## Recommended Implementation (Zod Example)

### 1. Define the Schema
```typescript
const CreateUserSchema = z.object({
  email: z.string().email(),
  age: z.number().min(18).max(100),
  username: z.string().min(3).max(20).trim(),
});
```

### 2. Validation Middleware
```typescript
export const validateBody = (schema: z.Schema) => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ errors: result.error.errors });
  }
  req.body = result.data; // Use the sanitized/parsed data
  next();
};
```

## Recommended Practices
- **Never trust client-side validation**: Always re-validate on the backend.
- **Whitelist, don't Blacklist**: Only allow fields explicitly defined in the schema.
- **Custom Errors**: Provide clear, human-readable error messages for validation failures.

## Common Mistakes
- **Direct DB Insertion**: Passing `req.body` directly to `db.create()`.
- **Manual If-Else Checks**: Writing 20 lines of `if (!req.body.name) ...`.
- **Missing Type Safety**: Not linking the validation schema to your TypeScript types.

## AI Assistant Instructions
- Automatically generate Zod schemas for all new API endpoints.
- Ensure that the "Unknown Fields" are stripped from the input.
- Suggest "Input Sanitization" for text fields that might contain HTML/Script tags.

## Real-World Failure Cases
- **Failure**: A user sends `{ "isAdmin": true }` in their profile update request, and because the backend didn't strip unknown fields, they become an administrator.
- **Fix**: Use a schema that only allows `username`, `bio`, and `avatar`.

## Best Practices Checklist
- [ ] Schema used for all POST/PUT/PATCH requests?
- [ ] Unknown fields stripped?
- [ ] Meaningful error messages returned?

## Final Validation Checklist
- [ ] Does validation happen before any business logic?
- [ ] Is the code DRY (schemas reused where possible)?
