# Secure Env Management: Protecting Secrets

## Purpose
To ensure that sensitive configuration data (API keys, DB passwords, Secrets) are never exposed in the source code or logs and are managed securely throughout the application lifecycle.

## Core Principles
1. **Never in Git**: `.env` and other secret files MUST be in `.gitignore`.
2. **Standard Templates**: Provide a `.env.example` with dummy values.
3. **Environment Isolation**: Never use production keys in development or testing.
4. **Use a Secrets Manager**: For production, use AWS Secrets Manager, HashiCorp Vault, or Vercel Secrets.

## Recommended Practices

### 1. Local Development
- Use `.env` for local config.
- Use a library like `dotenv-safe` to ensure all required variables are present before starting.

### 2. CI/CD & Deployment
- Inject secrets via GitHub Actions Secrets, GitLab CI Variables, or the hosting platform's dashboard.
- **NEVER** print the environment variables in build logs.

### 3. Production
- Use a dedicated secrets service that provides encryption at rest.
- Fetch secrets at runtime or inject them as environment variables during the container start.

## Recommended Structure (.env.example)
```bash
# REQ: The URL of the production database
DATABASE_URL=postgresql://user:password@localhost:5432/db

# REQ: Secret for signing JWTs
JWT_SECRET=generate_a_random_64_char_string

# OPT: Port for the server (defaults to 3000)
PORT=3000
```

## Common Mistakes
- **Hardcoded Defaults**: `const secret = process.env.SECRET || 'my_default_secret';`.
- **Committing .env.production**: Thinking it's safe because it's "production config."
- **Sharing .env over Slack/Email**: Use a secure password manager (Bitwarden, 1Password) to share secrets with team members.

## AI Assistant Instructions
- Automatically check for a `.env.example` file. If missing, suggest creating one.
- Warn the user if they paste a real API key or password into the chat.
- When generating deployment scripts, include a section for setting up environment variables.

## Real-World Failure Cases
- **Failure**: A developer accidentally commits their `.env` file to a public GitHub repo. Within 10 minutes, an automated bot finds their AWS keys and starts mining crypto, costing the company $5000.
- **Fix**: Revoke the keys immediately, purge the Git history (using BFG Repo-Cleaner), and implement a "Pre-commit hook" that scans for secrets.

## Best Practices Checklist
- [ ] .env in .gitignore?
- [ ] .env.example present and up to date?
- [ ] Secrets manager used for production?

## Final Validation Checklist
- [ ] Are all required variables validated at startup?
- [ ] Are there no hardcoded secrets in the code?
