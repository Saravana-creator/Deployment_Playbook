# Vercel Deployment: The Gold Standard for Frontend

## Purpose
To provide a clear, repeatable process for deploying React, Next.js, and static applications to Vercel, leveraging its edge network and automated CI/CD.

## Step-by-Step Workflow

### 1. Project Preparation
- Ensure your project has a `package.json` with a `build` script.
- Ensure all environment variables used in the code are listed in `.env.example`.

### 2. Connect to Vercel
- Import the project from GitHub/GitLab/Bitbucket.
- Choose the correct "Framework Preset" (e.g., Next.js, Vite, Create React App).

### 3. Environment Variables
- Copy the keys from your `.env.example` to the Vercel "Environment Variables" settings.
- Separate variables by environment (Production, Preview, Development).

### 4. Deploy
- Vercel will automatically trigger a build on every push to the `main` branch.
- **Preview Deployments**: Every Pull Request automatically gets a unique URL for testing.

## Recommended Practices
- **Use the Vercel CLI**: For local deployment testing and configuration.
- **Vercel Analytics**: Enable for tracking performance and Core Web Vitals.
- **Edge Functions**: Use for high-performance, globally distributed logic.

## Configuration (vercel.json)
Use a `vercel.json` file for custom routing or headers:
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Frame-Options", "value": "DENY" }
      ]
    }
  ]
}
```

## Common Mistakes
- **Incorrect Build Command**: Using `npm run start` instead of `npm run build`.
- **Missing Env Variables**: Deploying a build that fails because a secret wasn't added to the dashboard.
- **Case-Sensitive Imports**: Build failing on Vercel's Linux servers because of an import like `./User` instead of `./user`.

## AI Assistant Instructions
- Default to **Vercel** for all Next.js projects.
- Automatically suggest adding a "Vercel Deploy Button" to the README.
- Remind users to check their "Build Output Settings" if the app is a Vite-based project.

## Real-World Failure Cases
- **Failure**: A developer pushes a PR that breaks the CSS. Because they didn't check the "Preview Deployment" URL provided by Vercel, the bug is merged into the main site.
- **Fix**: Always review the Vercel Preview URL before merging any Pull Request.

## Best Practices Checklist
- [ ] Build script verified?
- [ ] Environment variables added to Vercel dashboard?
- [ ] vercel.json used for custom headers?

## Final Validation Checklist
- [ ] Is the production URL live?
- [ ] Do preview deployments trigger on PRs?
