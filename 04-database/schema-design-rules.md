# Schema Design Rules: Architecting for Scale

## Purpose
To provide a non-negotiable set of design principles for creating database schemas that are logical, maintainable, and optimized for performance.

## Core Principles
1. **Normalization**: Minimize data redundancy (aim for 3NF).
2. **Consistency**: Use a unified naming convention and data type standard.
3. **Immutability**: Once written, historical data (logs, transactions) should rarely be modified.
4. **Auditability**: Every table should have `created_at` and `updated_at` timestamps.

## Standard Design Rules

### 1. Naming Conventions
- **Tables/Collections**: Use plural `snake_case` (e.g., `user_profiles`, `order_items`).
- **Columns/Fields**: Use singular `snake_case` (e.g., `first_name`, `is_active`).
- **Foreign Keys**: Reference the singular target table name + `_id` (e.g., `user_id`).

### 2. Primary & Foreign Keys
- Every table must have a Primary Key.
- Use `UUID` or `CUID` for distributed systems to prevent ID guessing and collisions.
- Use `BIGINT` for internal-only, high-volume transactional data.

### 3. Metadata & Auditing
Every table must include:
- `id`: Primary key.
- `created_at`: Timestamp of creation.
- `updated_at`: Timestamp of last modification.
- `deleted_at`: (Optional) For soft deletes.

## Recommended Practices
- **Standardize Enums**: Use a dedicated lookup table or a strictly validated string/int for statuses.
- **Decomposition**: If a table has more than 20 columns, consider splitting it into specialized sub-tables.
- **Soft Deletes**: Use a `deleted_at` flag instead of removing rows for important business data.

## Common Mistakes
- **Mixing Naming Styles**: `UserID` in one table and `user_id` in another.
- **No Primary Key**: Making it impossible to identify unique rows efficiently.
- **Storing Derived Data**: Storing `total_price` in an order table when it can be calculated from `order_items`.

## AI Assistant Instructions
- Automatically add `created_at` and `updated_at` to every suggested schema.
- Suggest using `UUID` for public-facing tables.
- Flag any use of "Reserved Words" (like `order`, `select`, `table`) as column names.

## Real-World Failure Cases
- **Failure**: A system grows to 1 million users, and because IDs were sequential integers, a competitor scrapes the entire database by simply incrementing the URL `/users/1`, `/users/2`...
- **Fix**: Use non-sequential `UUID`s for public resources.

## Best Practices Checklist
- [ ] Plural table names?
- [ ] Timestamps included?
- [ ] Foreign keys defined?

## Final Validation Checklist
- [ ] Is the schema normalized to 3NF?
- [ ] Are all relationships logical?
