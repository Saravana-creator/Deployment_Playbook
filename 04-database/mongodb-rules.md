# MongoDB Rules: Document Modeling & Scale

## Purpose
To provide a clear strategy for using MongoDB effectively, avoiding common "NoSQL pitfalls" and ensuring the database remains fast as data grows.

## Core Principles
1. **Model for the Query**: Design your documents based on how you will read the data, not how you write it.
2. **Embedding over Referencing**: Prefer embedding related data to avoid multiple round-trips (within the 16MB document limit).
3. **Index Everything**: Every query must be supported by an index (ESR Rule: Equality, Sort, Range).
4. **No Joins**: Avoid the use of `$lookup` in performance-critical paths. Denormalize instead.

## Technical Rules

### 1. Document Modeling
- **Embedding**: Use for 1-to-few relationships or data that is always read together.
- **Referencing**: Use for 1-to-many (where many > 100) or many-to-many relationships.

### 2. Indexing
- Always index the `_id` field (automatic).
- Create **Compound Indexes** for queries with multiple filters.
- Use **Partial Indexes** to reduce index size and improve write speed.
- Monitor `index usage` and delete unused indexes.

### 3. Performance
- **Projections**: Only return the fields you need using `db.collection.find({}, { field: 1 })`.
- **Capped Collections**: Use for logs or temporary data to automatically expire old entries.
- **Connection Management**: Use a single MongoClient instance across the application.

## Recommended Practices
- **Use Mongoose (Node.js)**: For schema enforcement and better DX.
- **Consistent ID format**: Standardize on `ObjectId` or `UUID`.
- **Pre-aggregation**: Calculate totals/counts on write, not read.

## Common Mistakes
- **Unbounded Arrays**: Embedding items in an array that can grow indefinitely (e.g., all comments on a post).
- **Ignoring the 16MB Limit**: Creating massive documents that exceed the limit.
- **No Schema Validation**: Letting messy data pollute the collection.

## AI Assistant Instructions
- Default to **Mongoose** for all MongoDB-related code.
- Warn users when they are embedding an array that could grow without limits.
- Automatically suggest indexes based on the provided query patterns.

## Real-World Failure Cases
- **Failure**: An "Activity Feed" collection gets slow because it's doing a `$lookup` for every single post to get the user's name.
- **Fix**: Denormalize the `userName` into the Post document.

## Best Practices Checklist
- [ ] Queries match the ESR (Equality, Sort, Range) index rule?
- [ ] No unbounded arrays?
- [ ] Document size < 16MB?

## Final Validation Checklist
- [ ] Is the data distribution balanced (sharding)?
- [ ] Are all fields properly typed in the Mongoose schema?
