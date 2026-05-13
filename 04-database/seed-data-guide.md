# Seed Data Guide: Populating Environments

## Purpose
To provide a consistent, automated way to populate the database with initial data for development (dummy data), testing (reproducible states), and production (defaults like Roles or Categories).

## Core Principles
1. **Environment Aware**: Never seed development data (e.g., "John Doe") in production.
2. **Reproducible**: Running the seed script twice should yield the same result (Idempotency).
3. **Realistic**: Development data should look and act like real production data.
4. **Automated**: Seeding should be a single CLI command.

## Seed Categories

### 1. Mandatory Data (Production)
Essential data for the app to function.
- Default Roles (Admin, User).
- Supported Currencies or Languages.
- Initial Configuration settings.

### 2. Development Data
Fake data to help developers build and test.
- 50 dummy users.
- 100 sample products with images.
- A variety of order states (Pending, Shipped, Cancelled).

### 3. Test Data
Static, predictable data used specifically for automated tests (Unit/E2E).

## Recommended Implementation (Prisma Example)
```typescript
async function main() {
  // Use upsert for idempotency
  await prisma.role.upsert({
    where: { name: 'ADMIN' },
    update: {},
    create: { name: 'ADMIN' },
  });

  if (process.env.NODE_ENV === 'development') {
    // Generate 10 fake users using @faker-js/faker
  }
}
```

## Recommended Practices
- **Use Faker**: Use `@faker-js/faker` to generate high-quality random data.
- **Maintain Relationships**: Ensure seeded data correctly links across tables (e.g., Orders belong to Users).
- **Keep it Slim**: Don't seed 1 million rows unless you are performing a load test.

## Common Mistakes
- **Manual Inserts**: Forgetting to update the seed script as the schema evolves.
- **Non-Idempotent Scripts**: A script that fails if you run it a second time because of "Unique Constraint" errors.
- **Production Pollution**: Accidentally running the `dev-seed` command on the production server.

## AI Assistant Instructions
- Automatically include a `seed.ts` file in suggested backend structures.
- Suggest using `upsert` logic to prevent errors on multiple runs.
- Warn against seeding sensitive data.

## Real-World Failure Cases
- **Failure**: A new developer spends 4 hours manually creating categories and products just to test the "Search" page.
- **Fix**: Create a robust `npm run seed` command that sets up a fully functional dev environment in 10 seconds.

## Best Practices Checklist
- [ ] Upsert used for idempotency?
- [ ] Production-critical data separated from dev-data?
- [ ] Faker used for realistic dummy data?

## Final Validation Checklist
- [ ] Does `npm run seed` work on a fresh database?
- [ ] Is all seeded data correctly related?
