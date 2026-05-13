# Backend Logic Errors: Quick Resolution

## Purpose
Directives for AI agents to fix common server-side crashes and logic failures.

## AI Assistant Instructions (Match & Fix)

### 1. "Headers already sent"
- **Cause**: Attempting to send a second response after one has already been sent (e.g., missing a `return` after `res.send()`).
- **Fix**: Ensure all response calls are followed by a `return` statement.
- **Prevention**: Use an `if/else` block or early returns to ensure only one response path is taken.

### 2. "EADDRINUSE: address already in use :::3000"
- **Cause**: Another process is already running on the requested port.
- **Fix**: Run `npx kill-port 3000` or change the `PORT` variable in `.env`.
- **Prevention**: Use a dynamic port allocation logic `process.env.PORT || 3000`.

### 3. "MongooseServerSelectionError: connect ECONNREFUSED"
- **Cause**: The application cannot reach the MongoDB instance.
- **Fix**: Check if the DB is running and verify the `MONGODB_URI` in `.env`.
- **Prevention**: Implement a "Database Health Check" endpoint to monitor connectivity.

## Extraction Prompt Template
> "Diagnose this backend error: [Error Message]. Use the Error Dictionary to provide a fix and a prevention strategy."

## Token Efficiency Rule
*Output: [Error] -> [Fix] -> [Prevention]. No prose.*
