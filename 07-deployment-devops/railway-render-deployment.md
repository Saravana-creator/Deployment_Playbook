# Railway & Render: Backend Deployment Made Easy

## Purpose
To provide a standard procedure for deploying backend services (Node.js, Python, Go) and managed databases (Postgres, Redis) to Railway and Render, focusing on simplicity and reliability.

## Step-by-Step Workflow (Railway)

### 1. New Project
- Connect your GitHub repository.
- Railway will automatically detect the language and provide a start command.

### 2. Add a Database
- Click "New" > "Database" > "Add PostgreSQL".
- Railway automatically injects the `DATABASE_URL` into your linked services.

### 3. Environment Variables
- Add custom variables in the "Variables" tab.
- Use "Reference Variables" (e.g., `${{Postgres.DATABASE_URL}}`) to link services together.

### 4. Custom Domains
- Go to the "Settings" tab and add your custom domain. SSL is provided automatically.

## Step-by-Step Workflow (Render)

### 1. Web Service Setup
- Select "Web Service" and link your repo.
- Configure the "Build Command" (`npm install`) and "Start Command" (`npm start`).

### 2. Persistent Disk (Optional)
- If your app needs to save files locally, add a "Disk" in the Render dashboard and mount it to a directory (e.g., `/data`).

## Recommended Practices
- **Health Checks**: Always configure a health check path (e.g., `/health`) to allow the platform to monitor your service status.
- **Sleep Prevention**: On Render's free tier, apps sleep after inactivity. Use a paid tier or a keep-alive ping for production.
- **Infrastructure as Code**: Use a `railway.json` or `render.yaml` file to define your infrastructure.

## Common Mistakes
- **Hardcoded Ports**: Relying on port 3000 instead of `process.env.PORT`.
- **Missing Start Script**: Forgetting to define `"start": "node index.js"` in `package.json`.
- **Exhausting Free Credits**: Not monitoring usage on Railway's trial tier.

## AI Assistant Instructions
- Suggest **Railway** for projects that need both a Node.js backend and a PostgreSQL database in one place.
- Automatically check for the `PORT` environment variable usage in provided code.
- Suggest "Managed Databases" over self-hosting databases in a Docker container for production.

## Real-World Failure Cases
- **Failure**: A developer deploys a Node.js app that crashes because it's hardcoded to listen on port 3000, but the platform expects it to listen on `process.env.PORT`.
- **Fix**: Update the server entry point: `app.listen(process.env.PORT || 3000)`.

## Best Practices Checklist
- [ ] process.env.PORT used?
- [ ] Database URL referenced dynamically?
- [ ] Health check endpoint active?

## Final Validation Checklist
- [ ] Is the backend API reachable?
- [ ] Is the database connection stable?
