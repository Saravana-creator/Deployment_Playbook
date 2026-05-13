# Database Schema Documentation: Data Architecture

## Purpose
To ensure that the database structure is clearly documented, allowing developers to understand how data is stored, how tables relate to each other, and which fields are critical for performance.

## Core Principles
1. **ERD Focused**: Always provide a visual Entity Relationship Diagram.
2. **Column Definitions**: Document the purpose, data type, and constraints for every column.
3. **Relationships**: Explicitly state the cardinality (1:1, 1:N, N:M) of all links.
4. **Index Documentation**: List all indexes and the query patterns they support.

## Recommended Structure

### 1. Visual ERD (Mermaid.js)
```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
```

### 2. Table Definitions
For each table, provide a table like this:
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, NOT NULL | Unique identifier for the user |
| `email` | TEXT | UNIQUE, NOT NULL | User's login email address |
| `role` | ENUM | DEFAULT 'USER' | User's permission level |

### 3. Key Relationships
- **User -> Orders**: One-to-Many. Linked via `user_id`.
- **Product -> Categories**: Many-to-Many. Linked via `product_categories` join table.

## Recommended Practices
- **Use DBML**: Use Database Markup Language (dbdiagram.io) for version-controlled schema design.
- **Document "Magic Values"**: If a status column uses integers (0=Draft, 1=Published), document the mapping.
- **Performance Notes**: Highlight columns that are indexed or used in heavy `JOIN` operations.

## Common Mistakes
- **Vague Descriptions**: Writing `id: "The ID"` (Explain *what* it identifies).
- **Outdated ERDs**: Keeping a diagram that was made 6 months ago but doesn't reflect the current schema.
- **Ignoring Constraints**: Not documenting why a field is `UNIQUE` or `NOT NULL`.

## AI Assistant Instructions
- Automatically generate a Mermaid.js ERD for any new database schema.
- Provide a clear markdown table for all table/column definitions.
- Suggest "Status Enums" documentation whenever a status field is found.

## Real-World Failure Cases
- **Failure**: A developer writes a query that does a full table scan on a table with 10 million rows because they didn't know which column was indexed.
- **Fix**: Maintain a clear "Indexing Strategy" section in the schema documentation.

## Best Practices Checklist
- [ ] ERD up to date?
- [ ] All columns described?
- [ ] Indexes listed?

## Final Validation Checklist
- [ ] Can a new developer understand the data model in < 5 minutes?
- [ ] Is the documentation consistent with the `migrations/` files?
