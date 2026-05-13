# Logs Analysis Guide: Decoding the System

## Purpose
To provide a systematic approach to reading and interpreting application logs, turning raw data into actionable insights for debugging and performance optimization.

## Core Principles
1. **Context is King**: A log entry without a timestamp or a request ID is useless.
2. **Search for Patterns**: Look for recurring error messages or spikes in log volume.
3. **Structured First**: Prefer JSON logs (Structured Logging) for easier searching and filtering.
4. **Follow the Trace**: Use Correlation IDs to follow a single request across multiple services.

## Systematic Analysis Workflow

### 1. The Entry Point
- Start with the **Timestamp** of the reported issue.
- Look for `ERROR` or `FATAL` log levels.

### 2. Identify the Correlation ID
- Find the unique ID associated with the failing request.
- Search for all logs containing that ID to see the entire lifecycle of the request.

### 3. Analyze the Stack Trace
- Read the stack trace from **Top to Bottom**.
- The top-most line in *your* code (not a library) is usually the location of the bug.

### 4. Check Dependency Logs
- Are there errors from the Database, Redis, or External APIs happening at the same time?

## Recommended Tools & Commands

### CLI (Local)
- **Tail**: `tail -f logs/app.log` (Watch in real-time).
- **Grep**: `grep -i "error" logs/app.log` (Find all errors).
- **Less**: `less logs/app.log` (Scroll and search through large files).

### GUI (Production)
- **Sentry**: For aggregated error logs and stack traces.
- **Datadog / ELK Stack**: For searching and visualizing high-volume logs.
- **Logtail / Papertrail**: Simple log aggregation for cloud apps.

## Common Log Patterns to Watch For
- **Connection Refused**: Database or downstream service is down.
- **Timeout**: Query is slow or network is congested.
- **Invalid Token**: JWT issues or secret mismatches.
- **Memory Leak**: "Out of Memory" errors followed by a process restart.

## AI Assistant Instructions
- When a user provides logs, look for the **Exception Name** and the **Source File**.
- Automatically summarize the log output to highlight the most relevant error.
- Check for "Red Herring" logs (logs that look like errors but are normal system behavior).

## Real-World Failure Cases
- **Failure**: A system is crashing periodically. The logs show "Connection pool full." The developer realizes they are not closing database connections in a specific loop.
- **Fix**: Add a cleanup function to close connections or use a connection pool correctly.

## Best Practices Checklist
- [ ] Structured (JSON) logging enabled?
- [ ] Request IDs included in all logs?
- [ ] Sensitive data (PII) stripped from logs?

## Final Validation Checklist
- [ ] Are the logs easy to search?
- [ ] Do logs provide enough context to fix the bug without reproducing it?
