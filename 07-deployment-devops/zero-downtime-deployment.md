# Zero-Downtime Deployment: Continuous Availability

## Purpose
To ensure that new versions of the application can be released without any interruption to the user, providing a seamless and high-professional experience.

## Core Principles
1. **Overlap**: The new version should be up and healthy before the old version is taken down.
2. **Backward Compatibility**: New code must work with the old database schema (and vice versa) during the transition.
3. **Automated Health Checks**: Only route traffic to the new version once it signals that it is "Ready."
4. **Instant Rollback**: The ability to switch back to the old version immediately if a bug is detected.

## Deployment Strategies

### 1. Blue-Green Deployment
- **Blue**: The current production version.
- **Green**: The new version.
- Switch the Load Balancer from Blue to Green once Green is verified.

### 2. Rolling Updates
- Replace old instances with new ones one-by-one or in small batches.
- Commonly used in Kubernetes and AWS ECS.

### 3. Canary Releases
- Deploy the new version to only 5% of users.
- Monitor for errors; if clean, rollout to 100%.

## Handling Database Migrations
The hardest part of zero-downtime is the database.
- **Step 1**: Deploy the migration (Add new column, but don't delete the old one).
- **Step 2**: Deploy the new code that supports both columns.
- **Step 3**: Once verified, deploy a cleanup migration to remove the old column.

## Recommended Practices
- **Feature Flags**: Use feature flags to decouple "Code Deployment" from "Feature Activation."
- **Keep Sessions External**: Use Redis so users don't get logged out during a deployment.
- **Stateless Apps**: Mandatory for zero-downtime.

## Common Mistakes
- **Breaking Schema Changes**: Dropping a column while old code is still running and trying to read it.
- **No Health Checks**: Routing traffic to a new server that is still starting up.
- **Slow Rollouts**: Deployments that take 30 minutes, making it hard to react quickly to bugs.

## AI Assistant Instructions
- Default to recommending **Vercel** or **Railway** as they handle zero-downtime deployment automatically.
- Suggest "Multi-phase migrations" for any destructive schema changes.
- Ensure that the application has a `/health` or `/ready` endpoint.

## Real-World Failure Cases
- **Failure**: A developer renames a database column and deploys. For 2 minutes during the rollout, some users hit the old code (which errors on the missing column) and some hit the new code.
- **Fix**: Use the "Expand and Contract" pattern for database migrations.

## Best Practices Checklist
- [ ] Health checks active?
- [ ] Backward compatible migrations?
- [ ] External session storage (Redis) used?

## Final Validation Checklist
- [ ] Can you deploy during peak traffic without 5xx errors?
- [ ] Is rollback instantaneous?
