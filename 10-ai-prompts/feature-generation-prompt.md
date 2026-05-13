# Feature Generation Prompt: Architectural Design

## Purpose
To provide a structured prompt that ensures new features are built according to the project's architectural standards, with a focus on type safety, scalability, and clean integration.

## The Prompt Template

```markdown
**Persona**: You are a Senior Full-Stack Architect.

**Goal**: Implement a new feature for [FEATURE NAME, e.g., real-time order tracking].

**Requirements**:
- [List specific functional requirements, e.g., Users can see their order status in real-time].
- [List non-functional requirements, e.g., Latency must be < 200ms].

**Architectural Constraints**:
- **Backend**: Use the Controller-Service-Repository pattern.
- **Frontend**: Use React functional components with Hooks.
- **Database**: PostgreSQL with Prisma ORM.

**Context**:
- **Existing Models**: [PASTE RELEVANT DATABASE SCHEMAS]
- **API Standards**: [REST/GraphQL]

**Task**:
1. Design the database migration.
2. Implement the Backend Service and Controller.
3. Implement the Frontend Hook and Component.
4. Provide a sample integration test.

**Output**: Provide the code for each layer in separate, clearly labeled markdown blocks.
```

## Recommended Practices
- **Define the "Edge Cases"**: Explicitly ask the AI to handle errors and empty states.
- **Use "Type-First" Design**: Ask the AI to define the TypeScript interfaces/types before implementing the logic.
- **Incremental Implementation**: For large features, ask for the "Backend" first, verify it, and then ask for the "Frontend."

## Common Mistakes
- **Under-specifying**: Not providing enough detail on how the feature should behave.
- **Ignoring Existing Code**: Not providing the context of the models the feature needs to interact with.
- **No Documentation**: Forgetting to ask the AI to update the README or API docs.

## AI Assistant Instructions
- Automatically apply the "Senior Architect" persona when generating features.
- Always check for architectural consistency with existing files.
- Provide "Success" and "Error" states in all UI components.

## Best Practices Checklist
- [ ] Database migration included?
- [ ] TypeScript types defined?
- [ ] UI success/error states covered?
