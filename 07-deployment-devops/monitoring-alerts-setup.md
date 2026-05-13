# Monitoring & Alerts Setup: System Vigilance

## Purpose
To ensure that we have 24/7 visibility into the health and performance of our infrastructure, allowing us to identify and fix issues before they impact the end-user.

## Core Principles
1. **Real-time Alerting**: If the site is down, the team should know in < 1 minute.
2. **Proactive Metrics**: Monitor CPU, RAM, and Disk space before they reach 100%.
3. **Application Health**: Check the `/health` endpoint of every service.
4. **Actionable Alerts**: Every alert should have a clear "What to do next" instruction.

## Recommended Stack
- **Availability**: UptimeRobot or BetterStack (Free tier available).
- **Infrastructure**: Prometheus & Grafana (Self-managed) or New Relic (PaaS).
- **Alerting**: Slack, Discord, or PagerDuty integration.

## Recommended Monitors

### 1. Uptime Check
- Check the homepage and API root every 60 seconds.
- Alert if status code is not 200.

### 2. Resource Usage
- Alert if **CPU usage** > 80% for 5 minutes.
- Alert if **Memory usage** > 90%.
- Alert if **Disk usage** > 85% (Critical for DBs).

### 3. Error Rate
- Alert if the percentage of 5xx errors exceeds 1% of total traffic.

## Recommended Practices
- **Define Thresholds**: Set thresholds that are sensitive enough to catch issues but not so sensitive that they cause "Alert Fatigue."
- **Dashboarding**: Create a central dashboard (Grafana) showing the "Golden Signals": Latency, Traffic, Errors, and Saturation.
- **On-Call Rotation**: Ensure a clear owner for alerts during non-business hours.

## Common Mistakes
- **No Monitoring**: Only finding out the site is down when a user emails you.
- **Too Many Alerts**: Silencing Slack channels because there are 100 meaningless alerts an hour.
- **Monitoring the Monitor**: Not testing your alerting pipeline to ensure it actually works.

## AI Assistant Instructions
- Automatically suggest adding a `/health` endpoint to all backend services.
- Provide a `Prometheus` config template for new infrastructure.
- Recommend "Log Aggregation" (Logtail/Papertrail) for real-time debugging.

## Real-World Failure Cases
- **Failure**: A database disk fills up, causing all writes to fail. Because there was no "Disk Usage" alert, the team didn't realize until 4 hours later.
- **Fix**: Setup an alert to trigger when disk usage hits 80%.

## Best Practices Checklist
- [ ] Uptime monitoring active?
- [ ] Critical resource alerts (CPU/RAM/Disk) configured?
- [ ] Team notified via Slack/Discord?

## Final Validation Checklist
- [ ] Does a simulated "Down" event trigger an alert?
- [ ] Is the monitoring dashboard readable?
