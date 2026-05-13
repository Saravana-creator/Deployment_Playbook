# Database Selection Guide: SQL vs NoSQL

## Purpose
To provide a clear, logical framework for selecting the appropriate database technology for a given feature or project, avoiding the "one size fits all" trap.

## Decision Matrix

| Feature | Relational (SQL - Postgres) | Document (NoSQL - MongoDB) |
| :--- | :--- | :--- |
| **Schema** | Rigid / Predefined | Flexible / Dynamic |
| **Relationships** | Complex (Joins) | Simple (Nesting) |
| **Consistency** | ACID (Strong) | BASE (Eventual) |
| **Scaling** | Vertical (Mostly) | Horizontal (Easier) |
| **Best For** | E-commerce, Finance, ERP | Content Management, Real-time Analytics |

## The Selection Framework

### 1. Choose SQL (PostgreSQL) if:
- You need **Strong Consistency** (ACID).
- You have complex, multi-table relationships.
- Your data structure is stable and well-defined.
- You need robust data integrity constraints.

### 2. Choose NoSQL (MongoDB) if:
- Your data is **unstructured** or the schema changes frequently.
- You need high-speed ingestion of large volumes of data.
- You prefer storing data as JSON-like documents.
- You need to scale out (sharding) effortlessly.

## CAP Theorem Considerations
- **SQL** usually prioritizes **Consistency** and **Availability**.
- **NoSQL** often prioritizes **Availability** and **Partition Tolerance**.

## Recommended Practices
- **Polyglot Persistence**: Don't be afraid to use both. Use Postgres for the "Source of Truth" and MongoDB/ElasticSearch for search/logs.
- **Start with SQL**: If you're unsure, start with PostgreSQL. It is more versatile and handles JSON via `JSONB` if needed.

## Common Mistakes
- **NoSQL for Relational Data**: Trying to simulate "Joins" in MongoDB manually.
- **SQL for High-Speed Logs**: Flooding a relational DB with millions of log entries that don't need ACID.

## AI Assistant Instructions
- When asked to "setup a database," ask about the data's structure and consistency requirements first.
- If the project involves payments or inventory, always recommend a Relational DB.
- If the project is a "Blog" or "Social Media Feed," MongoDB is an acceptable choice.

## Real-World Failure Cases
- **Failure**: A startup uses MongoDB for a banking app. A network partition causes "eventual consistency" issues, allowing a user to spend the same money twice.
- **Fix**: Re-platform to PostgreSQL for strict ACID compliance.

## Best Practices Checklist
- [ ] Data relationships analyzed?
- [ ] Consistency vs Availability weighed?
- [ ] Future scaling needs considered?

## Final Validation Checklist
- [ ] Does the choice align with the team's expertise?
- [ ] Does the database support the required query patterns?
