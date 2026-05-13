# Indexing Strategy: Speed vs Storage

## Purpose
To provide a clear methodology for using indexes to maximize query performance while minimizing the overhead on write operations and storage.

## Core Principles
1. **The ESR Rule (NoSQL)**: Equality, Sort, Range.
2. **High Selectivity**: Index columns that have a high number of unique values.
3. **Avoid Over-indexing**: Every index slows down `INSERT`, `UPDATE`, and `DELETE`.
4. **Covering Indexes**: Aim for indexes that can satisfy the query without reading the data rows.

## Index Types

### 1. B-Tree (Default)
- Best for equality and range queries (`=`, `>`, `<`).
- Used for most Primary Keys and simple Foreign Keys.

### 2. Compound Index (Multi-column)
- An index on `(last_name, first_name)`.
- Order matters! The query must use the leftmost columns to benefit from the index.

### 3. Partial Index (SQL Only)
- An index on only a subset of the data: `CREATE INDEX ... WHERE is_active = true`.
- Saves space and improves write performance for sparse data.

### 4. GIN / GIST (Postgres Only)
- Best for JSONB fields, Full-Text Search, and Arrays.

## Recommended Practices
- **Index Foreign Keys**: Mandatory for efficient Joins.
- **Monitor Usage**: Remove indexes that are never used by queries.
- **Explain Analyze**: Use this to verify that your query is actually using the index you created.

## Common Mistakes
- **Indexing Boolean Columns**: Low selectivity; the index doesn't help much.
- **Wrong Column Order**: In a compound index, putting the least-frequent filter first.
- **Ignoring Write Overhead**: Creating 10 indexes on a table that gets 1000 writes per second.

## AI Assistant Instructions
- Automatically suggest indexes for any `WHERE` or `JOIN` clause in suggested queries.
- Warn against indexing large text fields without using Full-Text Search or prefix indexes.
- Explain the "Order of Columns" for compound indexes.

## Real-World Failure Cases
- **Failure**: A "Search Orders" query takes 5 seconds because it filters by `user_id` and sorts by `created_at`, but the index is only on `user_id`.
- **Fix**: Create a compound index on `(user_id, created_at)`.

## Best Practices Checklist
- [ ] FK columns indexed?
- [ ] Compound indexes follow ESR rule?
- [ ] Unused indexes removed?

## Final Validation Checklist
- [ ] Does `EXPLAIN` confirm "Index Scan" instead of "Seq Scan"?
- [ ] Is the index size reasonable?
