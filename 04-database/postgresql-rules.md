# PostgreSQL Rules: The Relational Standard

## Purpose
To provide a set of non-negotiable rules for working with PostgreSQL, ensuring that we leverage its full power while maintaining high performance and data integrity.

## Core Principles
1. **Strict Types**: Always use the most specific data type (e.g., `TIMESTAMPTZ` instead of `TIMESTAMP`).
2. **ACID Compliance**: Rely on PostgreSQL's strong consistency for all financial or critical data.
3. **Optimized JSON**: Use `JSONB` for unstructured data to allow for indexing.
4. **Relational Integrity**: Always enforce Foreign Key constraints.

## Technical Rules

### 1. Data Types
- **IDs**: Use `UUID` or `BIGSERIAL` for primary keys.
- **Dates**: Always use `TIMESTAMPTZ` to avoid timezone confusion.
- **Strings**: Use `TEXT` instead of `VARCHAR(255)` unless there is a specific business limit.

### 2. Indexing
- Use **B-Tree** indexes for most equality and range queries.
- Use **GIN** indexes for `JSONB` and Full-Text Search.
- Use **Partial Indexes** for common filtered queries (e.g., `WHERE status = 'active'`).

### 3. Performance
- **Connection Pooling**: Always use a pooler like `PgBouncer` in production.
- **Vacuuming**: Ensure `AUTOVACUUM` is enabled and configured.
- **Explain Analyze**: Use this to find and fix slow queries.

## Recommended Practices
- **Use Migrations**: Never run `ALTER TABLE` manually in production.
- **Standardized Naming**: Use `snake_case` for all table and column names.
- **Row-Level Security (RLS)**: Consider for multi-tenant applications.

## Common Mistakes
- **Over-indexing**: Slowing down writes by indexing every single column.
- **Using `serial`**: Use `identity` columns instead in modern Postgres.
- **N+1 Queries**: Not using `JOIN` or `include` (ORM) correctly.

## AI Assistant Instructions
- Default to **PostgreSQL** for all relational data needs.
- Suggest using `JSONB` for data that changes frequently but still needs SQL query power.
- Automatically generate migration scripts for every schema change.

## Real-World Failure Cases
- **Failure**: A project stores dates without timezone info. When the server moves to a different region, all order times appear 8 hours off.
- **Fix**: Use `TIMESTAMPTZ` and handle conversion on the client side.

## Best Practices Checklist
- [ ] Foreign Keys used?
- [ ] Correct data types selected?
- [ ] Sensitive data encrypted at the application level?

## Final Validation Checklist
- [ ] Is the database schema documented in an ERD?
- [ ] Are all primary keys indexed?
