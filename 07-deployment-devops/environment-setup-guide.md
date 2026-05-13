# Environment Setup Guide: Consistency across the Stack

## Purpose
To ensure that every environment (Local, Staging, Production) is configured correctly and consistently, minimizing "it works on my machine" errors and ensuring secure transitions.

## Core Principles
1. **Parity**: Dev, Staging, and Production should be as identical as possible (Node version, DB engine).
2. **Configuration by Env**: All environment-specific settings must be in environment variables, not in code.
3. **Automated Provisioning**: Use scripts or IaC to setup new environments.
4. **Validation**: The application should refuse to start if critical environment variables are missing.

## Environment Definitions

### 1. Local Development
- **Source**: `.env` file (git-ignored).
- **Goal**: Rapid feedback, debug mode active.
- **Data**: Mock data or local database.

### 2. Staging (Pre-production)
- **Source**: CI/CD pipeline variables.
- **Goal**: Final QA, performance testing.
- **Data**: A sanitized copy of production data or a robust set of test data.

### 3. Production (Live)
- **Source**: Managed Secrets (Vault, AWS Secrets Manager, Vercel Dashboard).
- **Goal**: High availability, security, and performance.
- **Data**: Real user data with automated backups.

## Recommended Practices
- **Use `.env.example`**: Always provide a template for other developers.
- **Node Version Management**: Use an `.nvmrc` file to pin the Node.js version.
- **Dependency Pining**: Use a lockfile (`package-lock.json`, `pnpm-lock.yaml`) to ensure identical library versions.

## Common Mistakes
- **Different DB Types**: Using SQLite for local and Postgres for production (causes SQL syntax mismatches).
- **Hardcoded URLs**: Putting `http://localhost:3000` in the code instead of `process.env.APP_URL`.
- **Mixing Production Keys**: Accidentally using the production Stripe key during local testing.

## AI Assistant Instructions
- Automatically suggest creating an `.nvmrc` and `.env.example` file.
- When generating deployment instructions, emphasize the need to set up variables in the new environment.
- Suggest "Environment Validation" logic at the app entry point.

## Real-World Failure Cases
- **Failure**: A developer uses a feature available in Node 18 locally, but the production server is running Node 14. The app crashes immediately upon deployment.
- **Fix**: Use an `.nvmrc` file and ensure the CI/CD pipeline checks for the correct Node version.

## Best Practices Checklist
- [ ] .nvmrc file present?
- [ ] .env.example contains all required keys?
- [ ] Staging environment is a mirror of production?

## Final Validation Checklist
- [ ] Does the app start successfully in all three environments?
- [ ] are secrets properly isolated?
