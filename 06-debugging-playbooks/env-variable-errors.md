# Env Variable Errors: Configuration Recovery

## Purpose
To provide a systematic way to identify and fix failures caused by incorrect or missing configuration, ensuring the application has the correct settings for every environment.

## Failure → Diagnosis → Fix Patterns

### 1. "Undefined is not a function / Cannot read property of undefined"
- **Diagnosis**: A critical environment variable (like `DATABASE_URL` or `JWT_SECRET`) is missing.
- **Fix**: Check `.env`. Ensure it's not in `.gitignore` (it should be). Verify the key name matches exactly (e.g., `DB_URL` vs `DATABASE_URL`).

### 2. "Env variable works in Dev but not in Prod"
- **Diagnosis**: The variable was added to `.env` locally but not in the production dashboard (Vercel, Railway, etc.).
- **Fix**: Update the production environment settings in the provider's dashboard. Restart the production server/deployment.

### 3. "Boolean Env Variable is always True"
- **Diagnosis**: Environment variables are always strings. `process.env.IS_ENABLED = "false"` is a truthy string.
- **Fix**: Use a comparison: `const isEnabled = process.env.IS_ENABLED === 'true';`.

### 4. "Secrets are appearing in logs / browser"
- **Diagnosis**: Prefixing a secret with `NEXT_PUBLIC_` or `VITE_` makes it accessible to the client-side code.
- **Fix**: Remove the client-side prefix from sensitive keys (API Keys, Secrets). Use a backend proxy for sensitive requests.

### 5. "Changes to .env are not taking effect"
- **Diagnosis**: The application process needs to be restarted to reload the `.env` file.
- **Fix**: Stop and start the dev server (`npm run dev`).

## Recommended Practices
- **Validate at Startup**: Use a library like `zod` or `dotenv-safe` to crash the app immediately if a required variable is missing.
- **Provide a Template**: Always maintain a `.env.example` file.
- **No Defaults for Secrets**: Never provide a fallback like `|| 'secret'` for security-sensitive keys.

## AI Assistant Instructions
- When an "undefined" error occurs, automatically ask to see the `.env.example` and the usage of `process.env`.
- Check for "Case Sensitivity" and "Typo" issues in variable names.
- Suggest "Runtime Validation" for environment variables.

## Best Practices Checklist
- [ ] Required variables validated at startup?
- [ ] No secrets prefixed for the client-side?
- [ ] Dev server restarted after .env changes?

## Final Validation Checklist
- [ ] Are all variables correctly typed (e.g., numbers parsed from strings)?
- [ ] Is the app running with the correct configuration?
