# Transactions & ACID: Ensuring Data Consistency

## Purpose
To provide a clear understanding of how to use transactions to group multiple database operations into a single atomic unit, preventing data corruption and partial updates.

## ACID Principles
1. **Atomicity**: All operations in a transaction succeed, or none do ("All or nothing").
2. **Consistency**: The database moves from one valid state to another valid state.
3. **Isolation**: Concurrent transactions don't interfere with each other.
4. **Durability**: Once a transaction is committed, it remains committed even if the system crashes.

## Recommended Implementation (Prisma Example)
Use transactions for multi-step updates:
```typescript
await prisma.$transaction(async (tx) => {
  const sender = await tx.account.update({
    where: { id: senderId },
    data: { balance: { decrement: amount } },
  });

  if (sender.balance < 0) throw new Error('Insufficient funds');

  await tx.account.update({
    where: { id: receiverId },
    data: { balance: { increment: amount } },
  });
});
```

## Isolation Levels
- **Read Uncommitted**: Low isolation, allows dirty reads.
- **Read Committed**: (Default in Postgres) Prevents dirty reads.
- **Repeatable Read**: Prevents non-repeatable reads.
- **Serializable**: Highest isolation, prevents phantom reads (Can be slow).

## Recommended Practices
- **Keep Transactions Short**: To minimize locks and improve concurrency.
- **Handle Deadlocks**: Implement retry logic for transactions that fail due to deadlocks.
- **Idempotency**: Ensure that re-running a failed transaction (after a partial success) is safe.

## Common Mistakes
- **Giant Transactions**: Including long-running API calls or email sending inside a database transaction.
- **Ignoring Concurrency**: Not accounting for race conditions when updating the same row.
- **No Error Handling**: Forgetting to `rollback` (most ORMs handle this automatically, but check).

## AI Assistant Instructions
- Automatically suggest using transactions for multi-step operations like "Order Placement" or "User Registration with Profile."
- Warn against making external API calls inside a transaction block.
- Explain the "Race Condition" risk for inventory-style updates.

## Real-World Failure Cases
- **Failure**: A system decrements stock from the `Products` table but crashes before creating the `Order` entry. The stock is gone, but there's no record of the purchase.
- **Fix**: Wrap both operations in a single database transaction.

## Best Practices Checklist
- [ ] Transactions used for all multi-step updates?
- [ ] No external I/O inside the transaction?
- [ ] Deadlock handling considered?

## Final Validation Checklist
- [ ] Does the transaction rollback correctly on failure?
- [ ] Is the isolation level appropriate for the data's sensitivity?
