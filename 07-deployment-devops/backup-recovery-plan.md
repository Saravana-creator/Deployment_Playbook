# Backup & Recovery Plan: Data Resilience

## Purpose
To ensure that all critical application and user data is protected against accidental deletion, hardware failure, or security breaches, and can be restored within a predictable timeframe.

## Core Principles
1. **Automation**: All backups must be performed automatically on a schedule.
2. **Off-site Storage**: Backups must be stored in a different physical region/account than the production data.
3. **Point-in-Time Recovery (PITR)**: Ability to restore the database to a specific second in the past.
4. **Regular Testing**: A backup that hasn't been tested for restoration is not a backup.

## Recommended Backup Strategy

### 1. Databases (Postgres / MySQL)
- **Daily Full Backups**: Retained for 30 days.
- **Continuous WAL (Write-Ahead Log) Archiving**: For PITR.
- **Provider Managed**: Use AWS RDS, Google Cloud SQL, or Railway's internal backup system.

### 2. File Storage (S3 / Cloudinary)
- **Versioning**: Enable versioning on S3 buckets to prevent accidental overwrites/deletes.
- **Cross-Region Replication**: Sync critical assets to a second region.

## Disaster Recovery Objectives
- **RPO (Recovery Point Objective)**: Maximum allowable data loss (Aim for < 5 minutes).
- **RTO (Recovery Time Objective)**: Maximum allowable downtime during restoration (Aim for < 1 hour).

## Recommended Practices
- **Standardized naming**: `backup-YYYY-MM-DD.sql.gz`.
- **Encryption**: All backups must be encrypted at rest.
- **Automated Verification**: Periodically restore a backup to a temporary database to verify its integrity.

## Common Mistakes
- **No Backup**: Thinking the database is "too small" to need a backup.
- **Local-only Backups**: Storing the backup on the same disk as the database (if the disk dies, everything is lost).
- **Untested Backups**: Discovering the backup script has been failing for 3 months only when you need to use it.

## AI Assistant Instructions
- Automatically check for a backup strategy in all infrastructure suggestions.
- Suggest "Managed Databases" specifically for their automated backup features.
- Provide a `pg_dump` script for local/VPS-based database backups.

## Real-World Failure Cases
- **Failure**: A developer accidentally runs `DELETE FROM users` without a `WHERE` clause on the production database.
- **Fix**: Use Point-in-Time Recovery to restore the database to the state it was in 1 minute before the command was run.

## Best Practices Checklist
- [ ] Automated daily backups active?
- [ ] PITR enabled?
- [ ] Backup restoration tested this month?

## Final Validation Checklist
- [ ] Is the RPO < 5 minutes?
- [ ] Are backups stored in a separate region?
