# Performance & Scaling: Handling the Load

## Purpose
To ensure the backend remains fast and responsive under heavy load, providing a roadmap for both vertical and horizontal scaling.

## Core Principles
1. **Optimize the Bottleneck**: Identify where the slow-down is (usually the DB) before optimizing randomly.
2. **Horizontal Scaling**: Design the system so more servers can be added behind a Load Balancer.
3. **Caching**: Keep frequently accessed data in memory (Redis/Memcached).
4. **Asynchronous Execution**: Move long-running tasks out of the request-response cycle.

## Scaling Techniques

### 1. Database Optimization
- **Indexing**: Ensure all query filters are indexed.
- **Connection Pooling**: Don't open/close connections for every request.
- **Read Replicas**: Offload "Read" traffic to separate database instances.

### 2. Caching Strategy
- **Client-side**: Use `Cache-Control` headers.
- **Application-side**: Use Redis for session data and API responses.
```javascript
const cachedData = await redis.get(cacheKey);
if (cachedData) return JSON.parse(cachedData);
```

### 3. Load Balancing
Use Nginx or Cloud Load Balancers to distribute traffic across multiple app instances.

### 4. Background Jobs
Use a worker pattern for:
- Email sending.
- Image processing.
- Data aggregation.

## Recommended Practices
- **Use a reverse proxy (Nginx)**: For SSL termination, compression (Gzip), and static file serving.
- **Memory Management**: Profile for memory leaks using `node --inspect`.
- **Database Query Audit**: Use `EXPLAIN ANALYZE` to find slow queries.

## Common Mistakes
- **Premature Optimization**: Scaling before you have users.
- **Ignoring the N+1 Problem**: Making 100 database queries in a loop instead of one `JOIN`.
- **Statelessness Violations**: Storing user files on the server's local disk (breaks horizontal scaling).

## AI Assistant Instructions
- Suggest `Redis` for projects that require frequent data retrieval.
- Automatically check for N+1 query patterns in data-fetching logic.
- Recommend using a Load Balancer when the user asks about "Deployment for production."

## Real-World Failure Cases
- **Failure**: An e-commerce site crashes during a sale because the database was overwhelmed by "Check Stock" queries.
- **Fix**: Cache the stock levels in Redis with a short TTL (Time To Live).

## Best Practices Checklist
- [ ] DB indexes present on all search fields?
- [ ] Redis used for caching frequently accessed data?
- [ ] No local state stored on the server?

## Final Validation Checklist
- [ ] Is the app performant under 10x normal load (load test)?
- [ ] Does horizontal scaling work without session loss?
