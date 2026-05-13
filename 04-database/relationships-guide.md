# Relationships Guide: Connecting the Data

## Purpose
To define the standards for linking tables/collections, ensuring that relationships are clear, maintainable, and enforce data integrity at the database level.

## Relationship Types & Implementation

### 1. One-to-One (1:1)
- **SQL**: Add a Unique Foreign Key to one of the tables.
- **Example**: `users` and `user_profiles`.

### 2. One-to-Many (1:N)
- **SQL**: Add a Foreign Key to the "Many" side.
- **Example**: `users` and `orders`. Each order has a `user_id`.

### 3. Many-to-Many (N:M)
- **SQL**: Use a **Join Table** (Linking Table).
- **Example**: `products` and `categories`. A `product_categories` table with `product_id` and `category_id`.

## Cascade Rules (ON DELETE)
- **CASCADE**: If the parent is deleted, delete the children (Use for dependent data like `OrderItems`).
- **SET NULL**: If the parent is deleted, set the child's FK to NULL (Use for optional links).
- **RESTRICT**: Prevent deletion of the parent if children exist (Use for critical entities like `Users` with `Orders`).

## Recommended Practices
- **Explicit Foreign Keys**: Always define Foreign Key constraints in the database schema.
- **Index Foreign Keys**: Always create an index on FK columns to improve Join performance.
- **Avoid "God Tables"**: Don't link every table to every other table. Use a logical hierarchy.

## Common Mistakes
- **No FK Constraints**: Relying on the application code to maintain relationships.
- **Deep Nesting**: (NoSQL) Embedding 10 levels of relationships inside one document.
- **Incorrect Cascade**: Accidentally deleting a User because a temporary Log entry was deleted.

## AI Assistant Instructions
- Automatically add Foreign Key constraints to all SQL schema generations.
- For Many-to-Many relationships, always provide the Join Table schema.
- Suggest appropriate Cascade rules based on the entity types.

## Real-World Failure Cases
- **Failure**: A developer deletes a "Product Category" and because there were no FK constraints, 1000 products are now "orphaned" with an ID that doesn't exist.
- **Fix**: Re-implement with `RESTRICT` or `SET NULL` and proper Foreign Keys.

## Best Practices Checklist
- [ ] Join Tables used for N:M?
- [ ] ON DELETE rules specified?
- [ ] FK columns indexed?

## Final Validation Checklist
- [ ] Is data integrity guaranteed at the DB level?
- [ ] Are relationships documented in the ERD?
