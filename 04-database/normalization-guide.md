# Normalization Guide: Integrity & Efficiency

## Purpose
To explain the process of organizing data to minimize redundancy and maximize integrity, ensuring the database remains consistent even after thousands of updates.

## The Normal Forms

### 1NF (First Normal Form)
- **Rule**: Eliminate repeating groups and ensure each column contains atomic values.
- **Example**: No "comma-separated lists" in a column. Each row must be unique.

### 2NF (Second Normal Form)
- **Rule**: Must be in 1NF. All non-key attributes must be fully dependent on the entire primary key.
- **Example**: Move data that doesn't depend on the Primary Key to a separate table.

### 3NF (Third Normal Form)
- **Rule**: Must be in 2NF. All non-key attributes must be dependent ONLY on the primary key (no transitive dependencies).
- **Example**: If you have `zip_code` and `city`, move `city` to a `zip_codes` table because `city` depends on the `zip_code`, not the `user_id`.

## Denormalization: The Practical Exception
While normalization is the goal, **intentional denormalization** is used for performance:
- **Calculating Totals**: Storing `total_amount` in an `orders` table to avoid summing 100 `order_items` every time.
- **Reporting**: Creating "Flat Tables" for heavy analytical queries.
- **Read-Heavy Apps**: Redundancy to avoid expensive `JOIN`s.

## Recommended Practices
- **Normalize First**: Always start with a 3NF design.
- **Denormalize with Care**: Document why you are duplicating data and how you will keep it in sync (e.g., using triggers or hooks).

## Common Mistakes
- **Over-normalization**: Splitting data into so many tables that every simple query requires 10 `JOIN`s.
- **Accidental Denormalization**: Forgetting to update duplicated data, leading to "stale" or "incorrect" values.

## AI Assistant Instructions
- Check for 3NF compliance in all SQL schema suggestions.
- If a user asks for performance optimization, suggest strategic denormalization as an option.
- Warn against "Comma-separated values" in single columns.

## Real-World Failure Cases
- **Failure**: A system stores the `user_address` directly in the `orders` table. When the user moves, all their old order histories suddenly point to the new address.
- **Fix**: Use a normalized `user_addresses` table and store a reference (FK) in the `orders` table, or snapshot the address at the time of order.

## Best Practices Checklist
- [ ] No repeating groups?
- [ ] No transitive dependencies?
- [ ] Denormalization justified and documented?

## Final Validation Checklist
- [ ] Is data redundancy minimized?
- [ ] Are relationships clear?
