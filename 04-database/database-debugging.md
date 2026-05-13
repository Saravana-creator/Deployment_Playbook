# Database Debugging: Systematic Recovery

## Purpose
To provide a disciplined approach to identifying and fixing database errors, ranging from connectivity issues and locks to data corruption and slow performance.

## Core Principles
1. **Isolate the Layer**: Is it a code issue (ORM), a network issue, or a database engine issue?
2. **Check the Logs**: The database engine logs (e.g., `postgresql.log`) are the source of truth.
3. **Verify Constraints**: Check if the error is a violation of a rule (Unique, Foreign Key, Check).
4. **Monitor Resources**: Check CPU, Memory, and Disk I/O on the database server.

## Systematic Debugging Workflow

### 1. Connectivity Issues
- Can you ping the DB server?
- Is the port (5432, 3306, 27017) open?
- Are the credentials in `.env` correct?
- Is the connection pool exhausted?

### 2. Lock Contention
- Are there long-running transactions blocking other queries?
- **Postgres**: `SELECT * FROM pg_stat_activity WHERE wait_event IS NOT NULL;`
- **Fix**: Kill the blocking process or optimize the long-running query.

### 3. Data Integrity Errors
- **Foreign Key Violation**: You are trying to reference an ID that doesn't exist.
- **Unique Constraint**: You are trying to insert a duplicate value.
- **Fix**: Trace the data source in the application code.

### 4. Performance Degradation
- Run `EXPLAIN ANALYZE`.
- Check if the statistics are up to date (`ANALYZE` command).
- Check for "Bloat" (Postgres) and run `VACUUM`.

## Recommended Tools
- **pgAdmin / DBeaver**: For visual exploration and query execution.
- **Explain Visualizers**: (e.g., explain.dalibo.com) to understand complex query plans.
- **Sentry / New Relic**: For tracking database errors in the context of application requests.

## Common Mistakes
- **Blindly Restarting**: Restarting the DB might clear the symptom (locks) but won't fix the cause (unoptimized query).
- **Ignoring Deadlocks**: Not implementing retry logic in the application.
- **Manual Data Edits**: Changing data directly via SQL and bypassing application validation logic.

## AI Assistant Instructions
- When a database error is reported, ask for the exact error code (e.g., `ORA-XXXXX`, `PG-XXXX`).
- Suggest "Rollback" strategies for failed migrations.
- Provide the exact SQL commands needed to inspect locks or slow queries.

## Real-World Failure Cases
- **Failure**: An application hangs because a migration failed halfway through and left a lock on the `users` table.
- **Fix**: Identify the pid of the migration process and kill it, then manually clean up the partial schema changes.

## Best Practices Checklist
- [ ] DB logs accessible?
- [ ] Monitoring alerts configured for CPU/Memory?
- [ ] Backups verified?

## Final Validation Checklist
- [ ] Is the database stable?
- [ ] Are all application-level errors resolved?
