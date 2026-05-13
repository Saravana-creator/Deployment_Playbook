# Architecture Decision Records (ADR): Documenting the Why

## Purpose
To provide a record of the significant architectural decisions made during the project, including the context, alternatives considered, and the final rationale.

## Core Principles
1. **Document the Why**: Focus on the reasoning, not just the result.
2. **Immutable History**: Once an ADR is "Accepted," don't edit it. Create a new ADR to "Supercede" it.
3. **Low Friction**: Keep ADRs short and focused on a single decision.
4. **Collaborative**: Use PRs to discuss and finalize ADRs.

## Recommended ADR Template

### Title: [ADR-001]: [The Decision Title]
- **Status**: [Proposed | Accepted | Superceded | Deprecated]
- **Date**: YYYY-MM-DD
- **Deciders**: [Name 1, Name 2]

### 1. Context
What is the problem we are trying to solve? What are the constraints?

### 2. Decision
What did we decide to do?

### 3. Rationale
Why is this the best choice? What are the benefits?

### 4. Alternatives Considered
What else did we look at? Why were they rejected?

### 5. Consequences
What are the trade-offs? What is the impact on the system?

## Recommended Practices
- **Numbering**: Start with `ADR-001`, `ADR-002`, etc.
- **Location**: Store in a dedicated folder (e.g., `docs/adr/`).
- **Review Period**: For major decisions, allow a 48-hour review period in the Pull Request.

## Common Mistakes
- **Documenting Every Small Change**: Only use ADRs for *significant* architectural choices (e.g., switching from REST to GraphQL, choosing a DB).
- **No Alternatives**: Not explaining *why* other obvious choices weren't picked.
- **Vague Rationale**: Saying "It's faster" without explaining *how* or *why* that matters.

## AI Assistant Instructions
- Suggest creating an ADR whenever a major architectural choice is discussed.
- Provide the template and help the user fill out the "Alternatives" and "Consequences."
- Link back to ADRs when explaining the system's architecture.

## Real-World Failure Cases
- **Failure**: A new lead developer switches the project from Postgres to MongoDB because they "prefer it," not realizing the project had a critical requirement for ACID transactions that the original team documented in a lost email.
- **Fix**: Maintain a central ADR folder that is part of the repository.

## Best Practices Checklist
- [ ] Context clearly defined?
- [ ] Alternatives analyzed?
- [ ] Consequences (trade-offs) acknowledged?

## Final Validation Checklist
- [ ] Is the ADR history clear and searchable?
- [ ] Do ADRs accurately reflect the current system architecture?
