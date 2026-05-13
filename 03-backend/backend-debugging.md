# Backend Debugging: Systematic Resolution

## Purpose
To provide a disciplined approach to diagnosing and fixing backend issues, minimizing downtime and preventing the "revolving door" of bugs.

## Core Principles
1. **Log Everything (Relevant)**: Use high-fidelity logs to understand the state of the system during failure.
2. **Reproduce in Isolation**: Use Unit and Integration tests to recreate the bug.
3. **Environment Parity**: Ensure the dev environment matches production as closely as possible (use Docker).
4. **Follow the Request**: Trace the request from the Load Balancer to the Controller to the Service to the DB.

## Systematic Debugging Workflow

### 1. The Log Audit
Check the application logs for stack traces and error messages.
- Look for `Error`, `Exception`, `Timeout`, or `ECONNREFUSED`.

### 2. The Database Check
- Is the database reachable?
- Are the queries returning what you expect? (Run raw SQL).
- Is there a lock or a long-running query blocking the system?

### 3. Step-by-Step Debugging
Use a debugger (VS Code Debugger, `node --inspect`) to pause execution and inspect variables.
- Don't just guess; see what's in memory.

### 4. Network & Environment
- Are there DNS issues?
- Is an environment variable missing?
- Is there a firewall blocking the port?

## Recommended Tools
- **VS Code Debugger**: For interactive debugging.
- **Postman/Insomnia**: For testing API endpoints in isolation.
- **DBeaver/pgAdmin**: For direct database inspection.
- **New Relic/Datadog**: For production performance and error tracing.

## Common Mistakes
- **Shadow Fixing**: Fixing the symptom instead of the root cause.
- **Ignoring the Logs**: Re-deploying code over and over without reading why it failed.
- **Debugging in Production**: Changing code directly on the server (NEVER do this).

## AI Assistant Instructions
- When a backend bug is reported, ask for the full error stack trace.
- Suggest "Integration Tests" to verify the fix across the entire request chain.
- Provide a clear "Diagnosis -> Root Cause -> Fix" summary for every bug resolution.

## Real-World Failure Cases
- **Failure**: A "User Login" bug is reported. The developer spends 3 hours checking the auth code, only to realize the real issue was that the Redis session store was full and rejecting new connections.
- **Fix**: Check the system health/logs for all dependencies (Redis, DB, External APIs) first.

## Best Practices Checklist
- [ ] Is the bug reproduced in a test?
- [ ] Are all dependencies checked?
- [ ] Is the fix verified in a staging environment?

## Final Validation Checklist
- [ ] Is the root cause documented to prevent future occurrences?
- [ ] Are the logs clear and helpful for the next time?
