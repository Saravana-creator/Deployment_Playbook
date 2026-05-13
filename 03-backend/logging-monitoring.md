# Logging & Monitoring: System Observability

## Purpose
To ensure that the backend system is "observable," meaning we can understand its internal state and identify issues before they impact users through comprehensive logs and metrics.

## Core Principles
1. **Structured Logging**: Use JSON format for logs to make them searchable by tools like ELK or Datadog.
2. **Log Levels**: Use appropriate levels (DEBUG, INFO, WARN, ERROR, FATAL).
3. **No PII in Logs**: Never log passwords, tokens, or personal user data.
4. **Real-time Alerting**: Be notified immediately when a CRITICAL error occurs.

## Recommended Tech Stack
- **Logger**: `Pino` (fastest) or `Winston`.
- **Metrics**: `Prometheus` and `Grafana`.
- **Error Tracking**: `Sentry` or `GlitchTip`.
- **APM (Application Performance Monitoring)**: `New Relic` or `Datadog`.

## Recommended Practices

### 1. Structured Log Example
```javascript
logger.info({
  event: 'ORDER_CREATED',
  orderId: '123',
  userId: '456',
  durationMs: 45
}, 'Order successfully processed');
```

### 2. Error Logging
Always log the full stack trace for errors, but only for the internal log stream.
```javascript
logger.error({ err, reqId: req.id }, 'Critical failure in payment processing');
```

## Step-by-Step Implementation
1. **Setup Logger**: Configure Pino with a "Pretty Print" option for dev and JSON for prod.
2. **Middleware**: Add a request logger middleware to track incoming traffic.
3. **Error Integration**: Connect Sentry to the global error handler.
4. **Metrics**: Add a `/metrics` endpoint for Prometheus scraping.

## Common Mistakes
- **console.log in Prod**: It's blocking and doesn't provide enough context.
- **Vague Logs**: Logging "Something happened" instead of "Failed to connect to Redis at 10.0.0.1".
- **Log Flooding**: Logging every single database query in production.

## AI Assistant Instructions
- Automatically add `pino` or `winston` to every backend project.
- Suggest "Correlation IDs" to trace a single request across multiple services/logs.
- Ensure that the logger instance is easily accessible throughout the app.

## Real-World Failure Cases
- **Failure**: A payment bug occurs intermittently. Because the logs were just plain strings, searching for the specific transaction ID across 10GB of logs took 5 hours.
- **Fix**: Switch to JSON logging and use a log aggregator (like ElasticSearch) for instant searching.

## Best Practices Checklist
- [ ] JSON logging enabled for production?
- [ ] Sentry (or equivalent) configured?
- [ ] Sensitive data stripped from logs?

## Final Validation Checklist
- [ ] Can you find a specific request in the logs using its ID?
- [ ] Do errors include the relevant context (User ID, Params)?
