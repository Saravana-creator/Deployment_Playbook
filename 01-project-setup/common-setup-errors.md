# Common Setup Errors: Troubleshooting Guide

## Purpose
To provide instant solutions for the most frequent failures encountered during the initial setup phase, reducing developer downtime and frustration.

## Core Principles
1. **Diagnosis First**: Read the error message carefully before acting.
2. **Isolate the Cause**: Determine if it's an environment, network, or code issue.
3. **Clean Starts**: When in doubt, clear caches and reinstall.

## Failure → Diagnosis → Fix Patterns

### 1. "EACCES: permission denied"
- **Diagnosis**: Node.js or the package manager doesn't have permission to write to a folder.
- **Fix**: **NEVER** use `sudo npm install`. Instead:
    - Change directory ownership: `sudo chown -R $USER ~/.npm`
    - Or use a version manager like `nvm`.

### 2. "Module not found" (after install)
- **Diagnosis**: Corrupted `node_modules` or failed installation.
- **Fix**: `rm -rf node_modules package-lock.json && npm install`

### 3. "The engine 'node' is incompatible"
- **Diagnosis**: Current Node version doesn't match `package.json` requirements.
- **Fix**: Use `nvm` to switch: `nvm install <version> && nvm use <version>`

### 4. "ENOTFOUND / ETIMEDOUT" (Network)
- **Diagnosis**: Registry is blocked or DNS issue.
- **Fix**: Check your internet or try a different registry: `npm config set registry https://registry.npmjs.org/`

### 5. "Command not found"
- **Diagnosis**: Dependency not installed or not in PATH.
- **Fix**: Check if it should be in `devDependencies` and use `npx <command>` instead of the bare command.

## Step-by-Step Recovery Workflow
1. **Log Audit**: Check `npm-debug.log` or the console output.
2. **Clean**: Remove lockfiles and modules.
3. **Reset**: Reset the package manager cache (`npm cache clean --force`).
4. **Retry**: Re-run the installation with verbose logging (`npm install --verbose`).

## AI Assistant Instructions
- If the user provides a setup error, match it against this dictionary first.
- Always recommend `nvm` for Node.js version management issues.
- Warn against using `sudo` for package installations.

## Real-World Failure Cases
- **Failure**: A developer spends 2 hours debugging a "Module not found" error only to realize they had `yarn.lock` and `package-lock.json` competing.
- **Diagnosis**: Lockfile conflict.
- **Fix**: Standardize on one manager, delete the other lockfile, and reinstall.

## Best Practices Checklist
- [ ] Error message read in full?
- [ ] Node version checked against requirements?
- [ ] Package manager cache cleared?

## Final Validation Checklist
- [ ] Is the environment stable?
- [ ] Can the app run `dev` and `build` scripts without errors?
