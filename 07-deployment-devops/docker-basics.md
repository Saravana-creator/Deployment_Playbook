# Docker Basics: Containerizing your App

## Purpose
To provide a standard methodology for packaging applications and their dependencies into immutable containers, ensuring the app runs identically in development, staging, and production.

## Core Principles
1. **Immutable Infrastructure**: The container image never changes once built.
2. **Layer Caching**: Order your Dockerfile to maximize cache reuse (e.g., install dependencies before copying source code).
3. **Small Images**: Use "Alpine" or "Slim" base images to reduce build time and security surface area.
4. **Single Process**: Each container should ideally run only one process.

## Recommended Dockerfile (Node.js)
```dockerfile
# 1. Base Image
FROM node:18-alpine AS base

# 2. Dependencies
FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# 3. Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# 4. Runner
FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000
CMD ["npm", "start"]
```

## Basic Commands
- **Build**: `docker build -t my-app .`
- **Run**: `docker run -p 3000:3000 --env-file .env my-app`
- **Inspect**: `docker logs <container_id>`
- **Cleanup**: `docker system prune`

## Recommended Practices
- **Use `.dockerignore`**: To prevent `node_modules` and `.git` from being copied into the image.
- **Multi-stage Builds**: (As shown above) to keep the final image size small.
- **Run as Non-root**: Use the `USER node` instruction for better security.

## Common Mistakes
- **Giant Images**: Using a full Ubuntu base image for a simple Node.js app.
- **Sensitive Info in Images**: Including `.env` or SSH keys in the `COPY` command.
- **No Layer Optimization**: Copying everything before running `npm install`.

## AI Assistant Instructions
- Automatically provide a `Dockerfile` and `.dockerignore` for any project that needs containerization.
- Suggest "Multi-stage builds" to optimize image size.
- Ensure that the `EXPOSE` port matches the application port.

## Real-World Failure Cases
- **Failure**: A developer builds a Docker image that is 2GB in size. It takes 10 minutes to pull and deploy, causing slow rollouts and high storage costs.
- **Fix**: Switch to an `alpine` base image and use multi-stage builds to reduce the size to < 200MB.

## Best Practices Checklist
- [ ] .dockerignore file present?
- [ ] Multi-stage build used?
- [ ] Non-root user configured?

## Final Validation Checklist
- [ ] Does the image build successfully?
- [ ] Does the container start and respond to requests?
