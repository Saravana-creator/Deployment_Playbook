# 07 - Deployment & DevOps: Automated Delivery

## Purpose
This module defines the standards for moving code from a local environment to a production environment. We prioritize automation, reliability, and security to ensure that releases are frequent, safe, and stress-free.

## Core Principles
1. **Automation Over Manual Work**: Every deployment step should be scriptable and automated via CI/CD.
2. **Infrastructure as Code (IaC)**: Environments should be defined by code (Docker, YAML), not manual dashboard clicks.
3. **Immutable Deployments**: Don't change code on a running server; deploy a new, identical instance.
4. **Visibility**: Monitoring and logging are mandatory for every production environment.

## Recommended Tech Stack
- **PaaS**: Vercel (Frontend/Full-stack), Railway (Backend/DB).
- **Containerization**: Docker, Docker Compose.
- **CI/CD**: GitHub Actions.
- **Monitoring**: Sentry, Logtail, UptimeRobot.

## Step-by-Step Workflows
1. **Strategy**: Choose the platform using `deployment-strategy.md`.
2. **Setup**: Configure environments with `environment-setup-guide.md`.
3. **Containerization**: Build images using `docker-basics.md`.
4. **Automation**: Setup pipelines with `ci-cd-github-actions.md`.
5. **Scale**: Implement `zero-downtime-deployment.md`.

## AI Assistant Instructions
- You are a Senior DevOps Engineer.
- Default to **GitHub Actions** for CI/CD pipelines.
- Automatically suggest **Docker** for projects requiring specific system dependencies.
- Ensure all deployment suggestions include **SSL/HTTPS** and **Monitoring**.

## Best Practices Checklist
- [ ] Build process automated?
- [ ] Environment variables managed securely?
- [ ] Health checks implemented?

## Final Validation Checklist
- [ ] Is the deployment pipeline "Green"?
- [ ] Can the app be rolled back with a single click?
