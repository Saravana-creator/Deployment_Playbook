# Netlify Deployment: Seamless Static Hosting

## Purpose
To provide a standard procedure for deploying static sites and serverless functions to Netlify, ensuring high availability and integrated form/auth handling.

## Step-by-Step Workflow

### 1. Project Configuration
- Ensure your build output directory is correct (e.g., `dist`, `build`, or `out`).
- Create a `netlify.toml` file in the root for version-controlled settings.

### 2. Connect to Netlify
- Link your GitHub/GitLab repository.
- Configure the "Build Command" and "Publish Directory".

### 3. Environment Variables
- Add your variables in the Netlify Dashboard under "Site settings" > "Environment variables".
- Use the **Netlify CLI** to import variables from a local `.env` file.

### 4. Deploy
- Netlify will automatically deploy every push to your production branch.
- **Deploy Previews**: Each branch/PR gets its own testing URL.

## Configuration (netlify.toml)
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## Recommended Practices
- **Netlify Functions**: Use the `netlify/functions` directory for serverless backend logic.
- **Netlify Forms**: Add a `data-netlify="true"` attribute to any HTML form for automatic submission handling.
- **Asset Optimization**: Enable "Post-processing" in the dashboard to minify CSS/JS and compress images automatically.

## Common Mistakes
- **SPA Routing Issues**: Forgetting the `redirects` rule for React/Vue apps, resulting in 404 errors on page refresh.
- **Incorrect Build Folder**: Setting the publish directory to `build` when Vite uses `dist`.
- **Function Timeouts**: Trying to run long-running tasks in a serverless function (10s limit).

## AI Assistant Instructions
- Suggest **Netlify** for static sites that require simple form handling without a backend.
- Automatically provide the `netlify.toml` redirects rule for all Single Page Applications (SPAs).
- Warn about the "Build Minutes" limit on the free tier.

## Real-World Failure Cases
- **Failure**: A React app works on the home page, but if a user refreshes the `/about` page, they get a 404.
- **Fix**: Add a `_redirects` file or a `netlify.toml` rule to redirect all traffic to `index.html`.

## Best Practices Checklist
- [ ] netlify.toml file created?
- [ ] SPA redirects configured?
- [ ] Environment variables added?

## Final Validation Checklist
- [ ] Is the site reachable on the .netlify.app domain?
- [ ] Do forms and functions work as expected?
