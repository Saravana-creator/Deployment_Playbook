# Deployment Error Checklist: Production Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing failures during the deployment process, ensuring that new code reaches production without downtime.

## Failure → Diagnosis → Fix Patterns

### 1. "Build failed on Vercel/Netlify"
- **Diagnosis**: Missing dependencies or environmental differences.
- **Fix**: Check the build logs. Ensure all `devDependencies` are correctly listed. Verify the Node.js version in the dashboard matches your local version.

### 2. "Docker container won't start"
- **Diagnosis**: Missing environment variables or port conflicts.
- **Fix**: Run `docker logs <container_id>`. Check the `EXPOSE` port and the `-p` mapping. Ensure `.env` is passed to the container.

### 3. "CI/CD Pipeline failed"
- **Diagnosis**: Linting errors or failing unit tests.
- **Fix**: Check the GitHub Actions / GitLab CI logs. Run `npm run lint` and `npm test` locally to reproduce the failure.

### 4. "Application crashed after deployment (502 Bad Gateway)"
- **Diagnosis**: The app failed to start due to a missing secret or database connection issue.
- **Fix**: Check the Runtime Logs (Logtail, CloudWatch). Verify all production environment variables are set in the provider's dashboard.

### 5. "Static assets (images/CSS) not loading"
- **Diagnosis**: Incorrect base path or build folder configuration.
- **Fix**: Check the `public` folder and the `assetPrefix`. Verify the build output directory in the deployment settings (e.g., `dist` vs `build`).

## Step-by-Step Checklist
- [ ] Build logs inspected for specific error messages?
- [ ] Production environment variables verified?
- [ ] Runtime logs checked for startup crashes?
- [ ] Health check endpoint responding?
- [ ] Rollback performed if the site is down?

## Recommended Tools
- **Vercel / Railway / Render Dashboards**: For logs and settings.
- **Docker Desktop**: For local container testing.
- **Sentry**: For monitoring crashes in real-time.

## AI Assistant Instructions
- When a deployment fails, ask for the last 20 lines of the build log.
- Suggest "Rollback" as the first priority if the production site is offline.
- Check for "Case Sensitivity" issues (e.g., `User.js` vs `user.js`) which often break builds on Linux-based servers.

## Best Practices Checklist
- [ ] Build succeeds locally before push?
- [ ] Environment variables match between local and prod?
- [ ] Zero-downtime deployment strategy used?

## Final Validation Checklist
- [ ] Is the site live and functional?
- [ ] Are all external integrations (DB, API) working?
