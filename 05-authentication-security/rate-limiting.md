# Rate Limiting: Protecting Availability

## Purpose
To protect the application from automated attacks (brute-force, scraping, DoS) and ensure that resources are shared fairly among all users.

## Core Principles
1. **Tiered Limits**: Apply different limits to different types of endpoints (e.g., Auth is strict, Public GET is loose).
2. **Identifiable Clients**: Use IP addresses or User IDs to track request counts.
3. **Graceful Throttle**: Return a `429 Too Many Requests` status code with a `Retry-After` header.
4. **Distributed State**: Use a fast, shared store like **Redis** for rate limiting in multi-instance environments.

## Recommended Implementation (Express + Redis)

### 1. Global Limiter
```javascript
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 1000, // 1000 requests per 15 mins
  message: 'Too many requests from this IP.'
});
```

### 2. Strict Auth Limiter
```javascript
const authLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 5, // 5 failed attempts per hour
  skipSuccessfulRequests: true,
  message: 'Too many login attempts. Try again in an hour.'
});
```

## Recommended Practices
- **Whitelist Trusted IPs**: Allow internal services or known partners to bypass limits.
- **Dynamic Limits**: Adjust limits based on the user's plan (e.g., Free vs. Premium).
- **Burst Handling**: Use the "Leaky Bucket" or "Token Bucket" algorithm to allow for short bursts of traffic.

## Common Mistakes
- **In-Memory Limiting in Cluster**: Rate limits only applying to the individual server instance instead of the whole cluster.
- **Lax Limits on Auth**: Allowing 10,000 login attempts per minute.
- **No Feedback**: Not telling the user why they are blocked or when they can try again.

## AI Assistant Instructions
- Automatically suggest adding a rate-limiter to the `login` and `register` routes.
- Suggest using `RedisStore` for production-grade rate limiting.
- Include a "Retry-After" header in 429 responses.

## Real-World Failure Cases
- **Failure**: An attacker uses a botnet to try millions of password combinations. Because there was no rate limiting, they eventually crack several accounts.
- **Fix**: Implement a strict rate-limit on the `/login` endpoint that blocks an IP after 5 failed attempts.

## Best Practices Checklist
- [ ] Auth routes strictly limited?
- [ ] Redis used for distributed limiting?
- [ ] 429 status code and message provided?

## Final Validation Checklist
- [ ] Does the limiter handle IP spoofing (check `X-Forwarded-For`)?
- [ ] Are internal/admin IPs whitelisted?
