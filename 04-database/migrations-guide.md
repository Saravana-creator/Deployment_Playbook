# Migrations Guide: Safe Schema Evolution

## Purpose
To ensure that all database schema changes are versioned, reproducible, and can be applied safely across local, staging, and production environments without manual intervention.

## Core Principles
1. **Never Manual**: Never run `CREATE TABLE` or `ALTER TABLE` manually in production.
2. **Versioned**: Every change is a script with a timestamp/version number.
3. **Up/Down**: Every migration should (ideally) have an `up` (apply) and `down` (rollback) path.
4. **Immutable**: Once a migration is committed and merged, never modify it. Create a new migration to undo it.

## Recommended Workflow (Prisma Example)

### 1. Create the Migration
```bash
npx prisma migrate dev --name add_user_bio
```
- This generates a new SQL file in `prisma/migrations/`.

### 2. Apply to Production
```bash
npx prisma migrate deploy
```
- This runs only the pending migrations.

## Recommended Practices
- **Small Migrations**: One logical change per migration.
- **Safety First**: Before running a migration on production, test it on a copy of the production data.
- **Data Migrations**: If you need to transform data, do it in a separate migration script or a custom script.

## The "Dangerous" Migrations
- **Deleting a Column**: Ensure no code is still using the column before migrating.
- **Adding a NOT NULL Column**: You must provide a default value for existing rows or update them first.
- **Renaming a Table**: Usually requires a "Zero Downtime" strategy (Create new table -> Sync data -> Rename).

## Common Mistakes
- **Out of Sync**: Deleting a migration file that has already been applied to production.
- **Data Loss**: Running a migration that drops a column without a backup.
- **Manual Fixes**: Fixing a failed migration manually on the server instead of fixing the script and re-running.

## AI Assistant Instructions
- Always suggest creating a migration for any schema change.
- Warn users about "Destructive" migrations (dropping tables/columns).
- Provide the CLI command for the specific migration tool used in the project (Prisma, Knex, Sequelize).

## Real-World Failure Cases
- **Failure**: A developer adds a `NOT NULL` column to a table with 1 million rows without a default value. The migration fails, and the site is down for 30 minutes while the DB is locked.
- **Fix**: Add the column as nullable first, fill the data, and then add the `NOT NULL` constraint.

## Best Practices Checklist
- [ ] Migrations versioned and committed?
- [ ] Rollback path tested?
- [ ] Large table migrations analyzed for locking?

## Final Validation Checklist
- [ ] Does the `migrate deploy` command succeed on a clean DB?
- [ ] Is the `schema.sql` file up to date?
