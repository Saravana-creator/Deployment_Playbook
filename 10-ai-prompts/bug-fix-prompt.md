# Bug Fix Prompt: Scientific Diagnosis

## Purpose
To provide a structured prompt that allows the AI to accurately identify the root cause of a bug and provide a fix that is both correct and maintainable.

## The Prompt Template

```markdown
**Persona**: You are a Senior Backend Engineer specializing in debugging complex distributed systems.

**Situation**: I am encountering a bug where [DESCRIBE THE SYMPTOM, e.g., the user login fails on mobile devices].

**Evidence**:
- **Error Log**: [PASTE THE STACK TRACE / CONSOLE LOG]
- **Relevant Code**: [PASTE THE RELEVANT FILES]
- **Environment**: [e.g., Production, Node 18, React 18]

**Task**:
1. Perform a Root Cause Analysis (RCA) based on the evidence.
2. Identify the specific line(s) of code causing the failure.
3. Provide a fix that follows our [Controller-Service-Repository] pattern.
4. Provide a unit test that would have caught this bug.

**Constraints**:
- Do not introduce any new dependencies.
- Ensure the fix is backward compatible with existing data.
```

## Recommended Practices
- **Provide the "Before" state**: Show the code as it is now.
- **Explain the "Expected" behavior**: State what *should* have happened.
- **Iterative Check**: Ask the AI "Are there any other files I should provide to help you diagnose this?"

## Common Mistakes
- **Hiding the Error**: Describing the error in your own words instead of providing the raw log.
- **Partial Context**: Only providing the controller but not the service where the logic actually lives.
- **Accepting a "Quick Fix"**: Accepting a fix that hides the symptom rather than solving the root cause.

## AI Assistant Instructions
- When a user says "fix this," automatically ask for the error logs and relevant code files using this template.
- Always perform the "Root Cause Analysis" before providing the code fix.

## Best Practices Checklist
- [ ] Raw error logs provided?
- [ ] Root cause identified?
- [ ] Verification test provided?
