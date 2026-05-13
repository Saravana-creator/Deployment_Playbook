# Debugging Methodology: The Scientific Approach

## Purpose
To move away from "trial and error" and establish a disciplined, evidence-based workflow for identifying and fixing software defects.

## The 5-Step Workflow

### 1. Reproduction (The Proof)
- **Goal**: Create a reliable, minimal environment where the bug consistently occurs.
- **Action**: Identify the exact inputs, environment variables, and user actions.
- **Verification**: Can another developer reproduce it using your instructions?

### 2. Isolation (The Search)
- **Goal**: Narrow down the location of the bug to a single file, function, or line of code.
- **Action**: Use binary search (commenting out code), logging, and breakpoints.
- **Question**: Is it Frontend, Backend, Database, or an external API?

### 3. Diagnosis (The Why)
- **Goal**: Understand the root cause. Why is the code behaving this way?
- **Action**: Compare expected vs. actual data. Trace the logic path.
- **Verification**: State the hypothesis: "I believe X is happening because Y."

### 4. Fix (The Solution)
- **Goal**: Implement a permanent correction.
- **Action**: Write a test that fails (RED), implement the fix, and see the test pass (GREEN).
- **Standard**: The fix must follow all `code-quality-standards.md`.

### 5. Verification (The Audit)
- **Goal**: Ensure the fix works and hasn't broken anything else.
- **Action**: Run the full test suite. Check logs for side effects.
- **Post-Fix**: Check if this pattern of bug exists elsewhere in the codebase.

## Recommended Practices
- **Master Your Tools**: Use the Browser Debugger, VS Code Debugger, and Database Profilers.
- **Log Data, not Strings**: `console.log({ user, id, status })` is better than `console.log("here")`.
- **Read the Error**: 90% of the time, the answer is in the stack trace. Read it from top to bottom.

## Common Mistakes
- **Guessing**: Changing code because "it might work" without understanding why.
- **Ignoring the Cache**: Spending hours debugging code that isn't even running because of a stale cache.
- **Fixing Symptoms**: Suppressing an error message instead of fixing the logic that caused it.

## AI Assistant Instructions
- When a bug is reported, guide the user through these 5 steps.
- Do not provide a fix until the "Diagnosis" step is clear.
- Automatically suggest a unit test for the identified bug.

## Real-World Failure Cases
- **Failure**: A developer fixes a "White Screen" by adding a null-check `if (data)`. The error goes away, but the user now sees an empty page instead of their profile, because the real bug was a failed API call that should have been retried.
- **Fix**: Diagnose the API failure and implement a retry/error-boundary instead of just hiding the crash.

## Best Practices Checklist
- [ ] Minimal reproduction created?
- [ ] Root cause identified and explained?
- [ ] Automated test added to prevent regression?

## Final Validation Checklist
- [ ] Does the fix handle edge cases?
- [ ] Is the code more resilient after the fix?
