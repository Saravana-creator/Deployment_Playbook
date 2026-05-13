# Backend Service Documentation: Logic & Flow

## Purpose
To ensure that complex business logic within services is clearly documented, allowing developers to understand "Why" a specific calculation or flow exists, not just "How" it is implemented.

## Core Principles
1. **Explain the Logic**: Focus on the "Business Rules" being implemented.
2. **Document Side Effects**: Explicitly state if a service sends an email, updates a cache, or triggers a webhook.
3. **Dependency Mapping**: List all external services or databases the service relies on.

## Recommended Structure

### 1. The Header
- **Purpose**: A single sentence explaining what the service does.
- **Complexity**: Is it a simple CRUD wrapper or a complex calculation engine?

### 2. Logic Flow (Mermaid.js)
Use a sequence or flow diagram to show multi-step processes.
```mermaid
sequenceDiagram
    User->>OrderService: Place Order
    OrderService->>Inventory: Check Stock
    Inventory-->>OrderService: Stock OK
    OrderService->>Payment: Charge Card
    Payment-->>OrderService: Success
```

### 3. Error Handling
- List the specific custom errors this service can throw.
- Explain how the service recovers from partial failures.

## Recommended Practices
- **Use TSDoc**: For documenting class methods and parameters.
- **Maintain a "Gotchas" Section**: Document non-obvious behavior or limitations.
- **Include Performance Notes**: If a service is known to be slow or resource-intensive.

## Common Mistakes
- **Documenting the Obvious**: Writing `/** Returns a user */` for a `getUser` function.
- **Ignoring Async Flows**: Forgetting to document what happens if an async background job fails.
- **No Revision History**: Not explaining *why* a piece of logic was changed (use git history, but summarize complex changes in comments).

## AI Assistant Instructions
- Automatically provide a Mermaid.js diagram for all complex multi-step services.
- Use TSDoc for all public service methods.
- Suggest "Unit Tests" as a form of executable documentation for complex logic.

## Real-World Failure Cases
- **Failure**: A service was designed to handle "Refunds" but had a hidden side effect of also canceling the user's subscription. Because this wasn't documented, a developer used it for a partial refund and accidentally canceled 1000 subscriptions.
- **Fix**: Explicitly document all side effects in the service header.

## Best Practices Checklist
- [ ] Side effects documented?
- [ ] Logic flow visualized with Mermaid.js?
- [ ] External dependencies listed?

## Final Validation Checklist
- [ ] Can a new developer understand the logic without reading every line of code?
- [ ] Are error states clearly defined?
