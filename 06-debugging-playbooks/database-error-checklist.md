# Database Error Checklist: Data Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing database-related failures, ensuring data availability and integrity.

## Failure → Diagnosis → Fix Patterns

### 1. "Can't connect to Database"
- **Diagnosis**: Incorrect credentials, server down, or firewall blocking the port.
- **Fix**: Verify `DATABASE_URL` in `.env`. Ping the DB server. Check if the database process is running (`systemctl status postgresql`).

### 2. "Unique constraint violation"
- **Diagnosis**: Trying to insert a value that already exists in a unique column (e.g., email).
- **Fix**: Check the data source. Use an `upsert` or check for existence before inserting.

### 3. "Foreign key violation"
- **Diagnosis**: Reference to an ID that doesn't exist in the parent table.
- **Fix**: Ensure the parent record is created first. Check for "Orphaned" data.

### 4. "Query is very slow"
- **Diagnosis**: Missing index or a full table scan.
- **Fix**: Run `EXPLAIN ANALYZE`. Add an index to the columns in the `WHERE` or `JOIN` clauses.

### 5. "Database is locked / Timeout"
- **Diagnosis**: A long-running transaction is holding a lock on a table.
- **Fix**: Identify the blocking process (`pg_stat_activity`) and kill it. Optimize the code to keep transactions short.

## Step-by-Step Checklist
- [ ] DB connection string verified?
- [ ] DB server resource usage (CPU/RAM) checked?
- [ ] Slow query logs inspected?
- [ ] Table schema matches the model/ORM?
- [ ] Migrations are up to date?

## Recommended Tools
- **DBeaver / pgAdmin / MongoDB Compass**: For direct inspection.
- **EXPLAIN ANALYZE**: For query profiling.
- **Prometheus / Grafana**: For resource monitoring.

## AI Assistant Instructions
- Automatically suggest "Indexes" for any query optimization request.
- Warn against making large schema changes without a backup.
- Provide the exact SQL to check for active locks or slow queries.

## Best Practices Checklist
- [ ] All Foreign Keys indexed?
- [ ] Unique constraints applied where necessary?
- [ ] Regular backups are functional?

## Final Validation Checklist
- [ ] Is the data consistent across related tables?
- [ ] Are queries responding in < 200ms?
