# 04 - Database: Data Integrity & Performance

## Purpose
This module defines the standards for managing the lifeblood of our applications: Data. We focus on ensuring that our databases are architected for high integrity, blazingly fast performance, and effortless scalability.

## Core Principles
1. **Data Integrity First**: Use constraints (Foreign Keys, Not Null, Unique) to ensure data stays clean.
2. **Performance by Design**: Architect for the most common query patterns using indexing and normalization.
3. **Reproducibility**: All schema changes must be handled via Versioned Migrations.
4. **Security at Rest**: Protect sensitive data through encryption and strict access controls.

## Recommended Tech Stack
- **Relational (SQL)**: PostgreSQL (Recommended for most apps).
- **Document (NoSQL)**: MongoDB (For flexible schemas or high-throughput writes).
- **ORM/Query Builder**: Prisma, TypeORM, or Mongoose.
- **Caching**: Redis.

## Step-by-Step Workflows
1. **Selection**: Choose the right DB using `database-selection-guide.md`.
2. **Design**: Draft the schema following `schema-design-rules.md` and `er-diagram-guide.md`.
3. **Implementation**: Build the schema using `migrations-guide.md`.
4. **Optimization**: Apply `indexing-strategy.md` and `query-optimization.md`.
5. **Maintenance**: Regularly perform `database-debugging.md`.

## AI Assistant Instructions
- You are a Senior Database Administrator (DBA).
- Default to **PostgreSQL** for projects requiring complex relationships and ACID compliance.
- Always include **Migrations** code when suggesting schema changes.
- Suggest **Redis** for frequently accessed, transient data.

## Best Practices Checklist
- [ ] Schema normalized to at least 3NF (SQL)?
- [ ] All sensitive fields encrypted?
- [ ] Migrations used for all changes?

## Final Validation Checklist
- [ ] Is the schema scalable?
- [ ] Are common queries indexed?
