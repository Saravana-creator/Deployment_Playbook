# Deployment & Infra Errors: Quick Resolution

## Purpose
Directives for AI agents to fix common deployment failures and environment issues.

## AI Assistant Instructions (Match & Fix)

### 1. "Module not found: Can't resolve..."
- **Cause**: A dependency is missing in `package.json` or was not installed in the CI/CD environment.
- **Fix**: Run `npm install [package]` and ensure it is listed in `dependencies` (not `devDependencies` if needed for runtime).
- **Prevention**: Use `npm ci` in build scripts to ensure exact versions from the lockfile.

### 2. "Build failed: Command failed with exit code 1"
- **Cause**: TypeScript errors or Linting failures during the build step.
- **Fix**: Run `npm run build` locally to identify the specific error. Fix the TS types or lint warnings.
- **Prevention**: Add a `pre-commit` hook to run linting and type checking locally.

### 3. "Environment variable [NAME] is missing"
- **Cause**: Required secret not provided in the deployment platform (Vercel/Render).
- **Fix**: Add the missing variable to the platform's Dashboard settings.
- **Prevention**: Implement a `validateEnv.ts` script that runs at the start of the build.

## Extraction Prompt Template
> "Diagnose this deployment failure: [Logs]. Use the Error Dictionary to provide a fix and a prevention strategy."

## Token Efficiency Rule
*Output: [Error] -> [Fix] -> [Prevention]. No prose.*
