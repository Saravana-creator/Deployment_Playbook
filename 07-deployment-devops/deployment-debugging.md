# Deployment Debugging: Solving Release Failures

## Purpose
To provide a structured approach to diagnosing and fixing failures that occur during the build or release process, ensuring that code can be deployed safely and predictably.

## Core Principles
1. **Logs are the Truth**: The build log contains the exact reason for failure.
2. **Reproduce Locally**: If the build fails on the server, try to run the exact same build command locally.
3. **Environment Parity**: Check if the Node.js or OS version on the server differs from your local setup.
4. **Isolate the Step**: Did it fail during `install`, `lint`, `test`, or `build`?

## Systematic Debugging Workflow

### 1. The Build Log Audit
- Scroll to the bottom of the log to find the "EXIT CODE 1" error.
- Look for `Error:`, `Fatal:`, or `Command failed`.

### 2. Environment Variable Check
- Are all the keys in `.env.example` also present in the deployment dashboard?
- Are there any typos in the keys or values?

### 3. Dependency Check
- Are you using a private package that the build server can't access?
- Is the `package-lock.json` up to date?

### 4. Code Mismatches
- **Case Sensitivity**: Remember that Windows/Mac is case-insensitive, but Linux (the build server) is case-sensitive (`import User from './User'` vs `./user`).

## Recommended Tools
- **Vercel / Railway Logs**: Built-in log viewers.
- **Docker**: To simulate the production environment locally.
- **GitHub Actions Debugger**: Enable "Step Debugging" to see more detailed logs.

## Common Mistakes
- **Assuming it's the Platform**: Spending hours blaming Vercel/AWS when the real issue is a failing unit test in your code.
- **Ignoring Warnings**: Allowing "Warnings" to pile up until they eventually cause a build failure.
- **Manual "Fixes" in Dashboard**: Changing settings in the dashboard without updating the `vercel.json` or `Dockerfile`.

## AI Assistant Instructions
- When a deployment fails, ask for the **full build log**.
- Suggest checking "Case Sensitivity" as a primary suspect for Linux-based build failures.
- Provide a "Rollback" command immediately if the production site is broken.

## Real-World Failure Cases
- **Failure**: A build fails with "Module not found: ./components/Header". Locally, the file is `Header.tsx`. In Git, it's `header.tsx`.
- **Fix**: Rename the file in Git to match the case exactly as used in the import statement.

## Best Practices Checklist
- [ ] Build logs fully read?
- [ ] Environment variables verified in the dashboard?
- [ ] Build succeeds locally using `npm run build`?

## Final Validation Checklist
- [ ] Is the build successful?
- [ ] Are all features functional in the deployed environment?
