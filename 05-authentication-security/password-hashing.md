# Password Hashing: Secure Identity Storage

## Purpose
To ensure that user passwords are never stored in a format that can be reversed, protecting users even in the event of a full database breach.

## Core Principles
1. **Never Store Plaintext**: Not even for a second.
2. **Use Strong, Slow Algorithms**: Use `Argon2` (Recommended) or `BCrypt`. Avoid MD5 or SHA-1.
3. **Unique Salts**: Every password must have a unique, cryptographically secure salt to prevent rainbow table attacks.
4. **Adaptive Hashing**: Use a cost factor that is high enough to be slow for attackers but fast enough for your users.

## Recommended Implementation (Argon2)
Argon2id is the current industry standard (winner of PHC).
```typescript
import argon2 from 'argon2';

// Hashing
const hashedPassword = await argon2.hash(plainPassword, {
  type: argon2.argon2id,
  memoryCost: 2 ** 16, // 64 MB
  timeCost: 3,
});

// Verification
const isValid = await argon2.verify(hashedPassword, plainPassword);
```

## Recommended Practices
- **Minimum Password Length**: Enforce at least 10-12 characters.
- **Credential Stuffing Prevention**: Use rate limiting and account lockout after multiple failed attempts.
- **Hashing Cost Audit**: Periodically review and increase hashing cost as hardware improves.

## Common Mistakes
- **Rolling Your Own**: Trying to write a custom hashing algorithm.
- **Reusing Salts**: Using the same salt for all users.
- **Low Cost Factor**: Using BCrypt with a cost of 4 (too fast for modern GPUs).

## AI Assistant Instructions
- Default to **Argon2id** for all new projects.
- Automatically include password complexity validation logic in Auth Controllers.
- Warn against using simple SHA-256 for passwords without significant salting and stretching.

## Real-World Failure Cases
- **Failure**: A major site is breached, and because they used SHA-1 without salts, 90% of user passwords are cracked in 24 hours using rainbow tables.
- **Fix**: Re-hash all passwords using `Argon2id` and implement salt per user.

## Best Practices Checklist
- [ ] Argon2id or BCrypt used?
- [ ] Unique salt per user?
- [ ] Work factor set appropriately?

## Final Validation Checklist
- [ ] Are passwords validated for complexity (Length, special chars)?
- [ ] Is the app resilient to brute-force attacks?
