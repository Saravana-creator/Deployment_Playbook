# Dependency Installation: Seamless Environments

## Purpose
To ensure that dependencies are installed correctly across all environments (local, staging, production) while avoiding common pitfalls like binary incompatibilities or peer dependency conflicts.

## Core Principles
1. **Reproducibility**: Use identical versions across the team.
2. **Speed**: Optimize installation using caching and efficient package managers.
3. **Cleanliness**: Avoid polluting the global namespace.
4. **Validation**: Always verify the installation with a build or test command.

## Step-by-Step Installation Workflow

### 1. Fresh Clone Setup
```bash
# 1. Clone the repository
git clone <repo-url>
cd <repo-name>

# 2. Check Node/Runtime version
node -v # Ensure it matches .nvmrc or package.json engines

# 3. Use the correct package manager
# If package-lock.json exists:
npm ci
# If pnpm-lock.yaml exists:
pnpm install --frozen-lockfile
```

### 2. Adding New Dependencies
```bash
# Production dependencies
npm install <package-name>

# Development dependencies (linters, test runners, types)
npm install -D <package-name>
```

### 3. Handling Peer Dependency Conflicts
If you encounter "Peer Dependency Conflict":
1. **Analyze**: Check which packages are clashing.
2. **Standard Fix**: Try to find a version of the new package compatible with the existing ones.
3. **Last Resort**: Use `--legacy-peer-deps` (only if you understand the implications).

## Recommended Practices
- **Check Engines**: Always define `engines` in `package.json` to lock the Node.js version.
- **Use .nvmrc**: Include an `.nvmrc` file for easy version switching.
- **Audit Regularly**: Run `npm audit fix` periodically.

## Common Mistakes
- **Global Installs**: Installing `typescript` or `nodemon` globally.
- **Mismatched Lockfiles**: Having both `yarn.lock` and `package-lock.json`.
- **Ignoring Warnings**: Let peer dependency warnings accumulate until the build breaks.

## Debugging Checklist
- [ ] Is `node_modules` corrupted? (`rm -rf node_modules && npm install`).
- [ ] Is there a architecture mismatch (e.g., M1 Mac vs Intel)?
- [ ] Is the registry reachable?

## AI Assistant Instructions
- Before installing any package, check if a similar package already exists in `package.json`.
- If installing a library like `lodash`, suggest the modular import version (e.g., `lodash-es`).
- Always check for `@types/` packages when adding libraries to a TypeScript project.

## Real-World Failure Cases
- **Failure**: A project fails to build on Vercel because of a missing dependency that was installed globally on the dev's machine.
- **Fix**: Move the dependency to `package.json` and verify with a local `npm ci`.

## Best Practices Checklist
- [ ] Engines defined in `package.json`?
- [ ] No global dependencies required for the build?
- [ ] `.nvmrc` present?

## Final Validation Checklist
- [ ] Does `npm run build` succeed after a fresh install?
- [ ] Is the lockfile updated and committed?
