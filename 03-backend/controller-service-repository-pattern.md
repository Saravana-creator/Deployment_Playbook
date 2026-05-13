# Controller-Service-Repository Pattern: Clean Logic

## Purpose
To provide a concrete implementation guide for the most common and robust backend pattern, ensuring that data flow is predictable and logic is isolated for testing.

## The Three Pillars

### 1. The Controller (The Entry)
- **Role**: Entry point for HTTP requests.
- **Responsibilities**: Parse params, validate input schema, call service, return HTTP response.
- **Example**:
```typescript
export const createUser = async (req: Request, res: Response) => {
  const userData = validate(req.body); // Use Joi/Zod
  const user = await UserService.register(userData);
  return res.status(201).json(user);
};
```

### 2. The Service (The Brain)
- **Role**: Contains business logic and orchestrates data.
- **Responsibilities**: Calculations, calling external APIs, managing transactions, calling repositories.
- **Example**:
```typescript
export const register = async (data: UserDto) => {
  const existing = await UserRepository.findByEmail(data.email);
  if (existing) throw new ConflictError('Email already in use');
  
  const hashedPassword = await hash(data.password);
  return UserRepository.create({ ...data, password: hashedPassword });
};
```

### 3. The Repository (The Data)
- **Role**: Direct interface with the database.
- **Responsibilities**: Raw SQL or ORM queries (Prisma, TypeORM, Mongoose).
- **Example**:
```typescript
export const create = async (data: UserEntity) => {
  return prisma.user.create({ data });
};
```

## Recommended Practices
- **Never cross the layers**: Controllers should never call Repositories. Repositories should never call Services.
- **Use Interfaces**: For dependency injection and easier testing.
- **Single Service per Feature**: Group related logic into one service (e.g., `OrderService`).

## Step-by-Step Implementation
1. **Repository**: Create the database query first.
2. **Service**: Implement the business logic and call the repository.
3. **Controller**: Define the route and call the service.
4. **Route**: Register the controller in the router.

## Common Mistakes
- **Leaking DB Models**: Returning a raw Mongoose/Sequelize object to the Controller.
- **Side Effects in Repositories**: Sending an email from the Repository layer.
- **No Service Layer**: Putting 100 lines of logic inside a route handler.

## AI Assistant Instructions
- Automatically scaffold all three layers for new features.
- If logic is found in a Controller, suggest moving it to a Service.
- Ensure that each layer has its own set of tests.

## Real-World Failure Cases
- **Failure**: A bug is found in the "Price Calculation" logic. Because the logic was duplicated in both the `CartController` and `OrderController`, the fix was only applied to one, leading to inconsistent pricing.
- **Fix**: Centralize the calculation logic in a `PricingService`.

## Best Practices Checklist
- [ ] Controller handles only HTTP concerns?
- [ ] Service handles all business logic?
- [ ] Repository handles only DB concerns?

## Final Validation Checklist
- [ ] Is the code DRY?
- [ ] Can you swap the DB (Repository) without changing the business logic (Service)?
