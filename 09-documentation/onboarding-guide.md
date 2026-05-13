# Onboarding Guide: From Clone to Code

## Purpose
To ensure that a new developer can get up and running with the project in less than 2 hours, with a clear understanding of the architecture and development workflows.

## Core Principles
1. **Frictionless Setup**: The environment setup should be automated (e.g., `npm run setup`).
2. **Path to First Commit**: Provide a simple "First Task" to build confidence.
3. **Contextual Knowledge**: Explain "The Why" behind the tech stack and architectural choices.
4. **Buddy System**: Link to team members who can help with specific areas.

## The First Day Workflow

### 1. The Environment (The First Hour)
- Clone the repository.
- Install Node.js/pnpm/Docker.
- Run the setup script.
- **Goal**: The app is running locally on `localhost:3000`.

### 2. The Architecture (The Second Hour)
- Read the `README.md` and `architecture.md`.
- Understand the Folder Structure.
- Explore the API docs (`/api-docs`).

### 3. The First Task (The Third Hour)
- Find a "good first issue" in the backlog.
- Create a feature branch.
- Make a change, run tests, and open a Pull Request.

## Recommended Content
- **Tech Stack Overview**: Why did we choose Next.js? Why Postgres?
- **Workflow Tools**: VS Code Extensions, CLI tools, Pre-commit hooks.
- **Communication**: Slack channels, Jira boards, Standup times.
- **Deployment**: How do we release code to staging/production?

## Recommended Practices
- **Use a "Setup" Script**: `npm run setup` should handle `.env` creation, DB migrations, and seeding.
- **Onboarding Checklist**: Provide a markdown checklist for the new hire to follow.
- **Documentation Audit**: If a new hire finds a gap in the docs, their first task should be to fix it.

## Common Mistakes
- **Outdated Setup Instructions**: Having 20 steps that no longer work.
- **No Help**: Leaving a new dev alone with a 5000-file repository and no guidance.
- **Assuming Knowledge**: Assuming the new dev knows your specific internal tools.

## AI Assistant Instructions
- Automatically provide a "Getting Started" section for all new projects.
- Suggest "Good First Issues" for newcomers.
- When asked "how does this work," provide a high-level architectural overview first.

## Real-World Failure Cases
- **Failure**: A senior developer spends 2 days helping a junior developer setup their environment because the `.env` template was missing 5 critical keys.
- **Fix**: Use `dotenv-safe` and a robust `npm run setup` script.

## Best Practices Checklist
- [ ] Setup script automated?
- [ ] Architecture overview clear?
- [ ] First task identified?

## Final Validation Checklist
- [ ] Can a fresh clone be running in < 30 minutes?
- [ ] Is the onboarding process documented and tested?
