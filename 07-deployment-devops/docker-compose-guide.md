# Docker Compose: Multi-Container Orchestration

## Purpose
To provide a simple, version-controlled way to define and run multi-container applications (e.g., Frontend + Backend + Database), ensuring all services can communicate effortlessly.

## Core Principles
1. **Declarative Infrastructure**: Define all services, networks, and volumes in a single `docker-compose.yml` file.
2. **Service Isolation**: Each service runs in its own container but can communicate via the internal network.
3. **Persistent Data**: Use **Volumes** to ensure database data survives container restarts.
4. **Environment Injection**: Pass environment variables to services using the `env_file` or `environment` key.

## Recommended Structure (Full Stack)
```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb

volumes:
  postgres_data:
```

## Basic Commands
- **Start All**: `docker-compose up -d` (Detached mode).
- **Stop All**: `docker-compose down`.
- **View Logs**: `docker-compose logs -f`.
- **Rebuild**: `docker-compose up --build`.

## Recommended Practices
- **Use `depends_on`**: To ensure the database starts before the application.
- **Health Checks**: Add health checks to services to ensure they are fully ready before other services try to connect.
- **Profiles**: Use "Profiles" to run optional services (e.g., a "Seed" service or a "Worker" service).

## Common Mistakes
- **Hardcoded Localhost**: Trying to connect to the database via `localhost:5432` from the backend container (should use `db:5432`).
- **No Volumes for DB**: Losing all your data every time you run `docker-compose down`.
- **Gigantic Compose Files**: Putting too many unrelated services in one file.

## AI Assistant Instructions
- Automatically provide a `docker-compose.yml` for projects with multiple services.
- Ensure that the internal service names (e.g., `db`) are used in the application's connection strings.
- Suggest using `volumes` for all database and file storage services.

## Real-World Failure Cases
- **Failure**: A developer runs `docker-compose down` and realizes their local database is empty because they forgot to define a `volume`.
- **Fix**: Define a named volume and mount it to the correct path in the database container.

## Best Practices Checklist
- [ ] Volumes used for persistence?
- [ ] Service names used for internal networking?
- [ ] Secrets NOT committed to the compose file?

## Final Validation Checklist
- [ ] Do all services start and communicate successfully?
- [ ] Does the data persist after a restart?
