# Package Manager Guide: Dependency Harmony

## Purpose
To standardize how dependencies are managed across the organization, ensuring that everyone uses the same tools and workflows to prevent "it works on my machine" issues.

## Core Principles
1. **Consistency**: One project = One package manager. Never mix `npm` and `yarn`.
2. **Deterministic Builds**: Always commit the lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`).
3. **Security**: Audit dependencies regularly for vulnerabilities.
4. **Cleanliness**: Use `peerDependencies` and `devDependencies` correctly to keep production builds slim.

## Recommended Practices

### 1. Choice of Tool
- **pnpm**: Recommended for performance and disk space efficiency (monorepos).
- **npm**: Standard for simple projects where compatibility is key.
- **yarn (Berry)**: Use if specific features like Zero-Installs are required.

### 2. Lockfile Policy
- **NEVER** delete the lockfile to fix a build error.
- Use `npm ci` instead of `npm install` in CI/CD environments to ensure exact matches.

### 3. Script Standards
Every `package.json` should have:
- `dev`: Start local development server.
- `build`: Production build command.
- `start`: Run the production build.
- `lint`: Run style checks.
- `test`: Run unit tests.

## Step-by-Step Workflow
1. **Identify**: Check for existing lockfiles to determine the manager.
2. **Install**: Run the appropriate install command (`npm install`, `pnpm i`).
3. **Audit**: Run `npm audit` or `pnpm audit` to check for security issues.
4. **Clean**: Periodically run `npm prune` to remove unused packages.

## Common Mistakes
- **Mixing Managers**: Running `npm install` in a project with `yarn.lock`.
- **Direct Editing**: Modifying `package.json` manually without running the install command.
- **Vague Versions**: Using `*` or `latest` instead of pinned versions for critical libraries.

## Debugging Checklist
- [ ] Is there a lockfile conflict? (Delete node_modules and re-install).
- [ ] Is the Node.js version compatible with the package manager?
- [ ] Are there "phantom dependencies" (packages used but not in package.json)?

## AI Assistant Instructions
- Detect the package manager automatically based on the lockfile.
- Use the correct syntax for the detected manager (e.g., `pnpm dlx` vs `npx`).
- When suggesting a new package, always specify if it should be a `--save-dev`.

## Real-World Failure Cases
- **Failure**: A developer runs `npm install` and breaks the `yarn.lock` integrity.
- **Diagnosis**: Ignored existing lockfile.
- **Fix**: Remove `package-lock.json`, restore `yarn.lock`, and run `yarn install`.

## Best Practices Checklist
- [ ] Only one lockfile exists?
- [ ] Are critical dependencies pinned?
- [ ] Are `scripts` descriptive?

## Final Validation Checklist
- [ ] Does `npm audit` return zero high-severity vulnerabilities?
- [ ] Is the production bundle size optimized?
