# MySQL Rules: Efficiency & Reliability

## Purpose
To establish a clear set of standards for MySQL development, ensuring data is stored efficiently and queries are optimized for high throughput.

## Core Principles
1. **InnoDB Only**: Always use the InnoDB storage engine for ACID compliance and row-level locking.
2. **Predictable Types**: Use `UNSIGNED` for positive-only numbers to save space.
3. **Explicit Character Sets**: Use `utf8mb4` to support all Unicode characters (including emojis).
4. **Primary Key Focus**: Every table must have a Primary Key (ideally an auto-incrementing `BIGINT`).

## Technical Rules

### 1. Storage & Engines
- **Engine**: Always specify `ENGINE=InnoDB`.
- **Charset**: Always use `utf8mb4` with `utf8mb4_unicode_ci`.

### 2. Indexing Strategies
- **Primary Key**: Always defined.
- **Foreign Keys**: Enforced to maintain data integrity.
- **Covering Indexes**: Use indexes that include all columns required by the query to avoid data lookups.

### 3. Query Optimization
- Avoid `SELECT *`. Explicitly list columns.
- Use `LIMIT` to prevent massive data dumps.
- Use `EXPLAIN` to verify that queries are using indexes.

## Recommended Practices
- **Standardized Naming**: Use `snake_case` for tables and columns.
- **Regular Optimization**: Run `OPTIMIZE TABLE` periodically for high-churn tables.
- **Use Prepared Statements**: To prevent SQL injection.

## Common Mistakes
- **Using MyISAM**: No crash recovery, no transactions, table-level locking.
- **Implicit Conversions**: Joining an `INT` column with a `STRING` column (kills performance).
- **Silent Truncation**: Inserting a string longer than `VARCHAR` limit without strict mode.

## AI Assistant Instructions
- Check for `InnoDB` usage in all `CREATE TABLE` suggestions.
- Ensure `utf8mb4` is the default charset.
- Suggest "Clustered Indexes" for tables with heavy read patterns.

## Real-World Failure Cases
- **Failure**: A table uses `latin1` and a user tries to sign up with a name containing an emoji. The app crashes or saves "???".
- **Fix**: Convert the table to `utf8mb4`.

## Best Practices Checklist
- [ ] InnoDB engine used?
- [ ] utf8mb4 charset used?
- [ ] Primary keys defined?

## Final Validation Checklist
- [ ] Are all foreign keys indexed?
- [ ] Is the data distribution balanced?
