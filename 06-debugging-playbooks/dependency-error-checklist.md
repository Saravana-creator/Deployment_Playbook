# Dependency Error Checklist: Version Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing failures related to external packages and libraries, ensuring a stable and reproducible build environment.

## Failure → Diagnosis → Fix Patterns

### 1. "Module not found" (after installation)
- **Diagnosis**: The package is in `package.json` but not in `node_modules`.
- **Fix**: Run `npm install` or `pnpm install`. If it persists, delete `node_modules` and the lockfile, then reinstall.

### 2. "Invalid Version / Mismatched Dependency"
- **Diagnosis**: A package requires a different version of a peer dependency than what is installed.
- **Fix**: Check the error log for the specific version mismatch. Use `npm install <package>@<version>` to pin the correct one. Try `--legacy-peer-deps` only as a last resort.

### 3. "The engine 'node' is incompatible"
- **Diagnosis**: Your local Node.js version doesn't meet the project requirements.
- **Fix**: Check `.nvmrc` or the `engines` field in `package.json`. Use `nvm use <version>` to switch.

### 4. "Build failed: Missing script 'build'"
- **Diagnosis**: The `scripts` section in `package.json` is missing or misspelled.
- **Fix**: Add the correct script: `"build": "next build"` or `"build": "vite build"`.

### 5. "Lockfile conflict"
- **Diagnosis**: Two different developers updated dependencies simultaneously, causing a Git merge conflict in `package-lock.json`.
- **Fix**: **NEVER** fix the lockfile manually. Delete it, run `npm install` to generate a new one, and commit.

## Step-by-Step Checklist
- [ ] Node_modules exists and is up to date?
- [ ] Lockfile matches package.json?
- [ ] Node.js version matches `engines`?
- [ ] Peer dependency warnings resolved?
- [ ] Global packages avoided?

## Recommended Tools
- **nvm**: For Node.js version management.
- **npm-check-updates (ncu)**: For identifying outdated packages.
- **Depcheck**: To find unused dependencies.

## AI Assistant Instructions
- When an "Import Error" is reported, check the `package.json` dependencies first.
- Suggest "Pinned Versions" (e.g., `1.2.3` instead of `^1.2.3`) for critical production libraries.
- Remind users to run `npm install` after switching branches if the lockfile changed.

## Best Practices Checklist
- [ ] Only one lockfile exists?
- [ ] No `^` or `~` for critical dependencies?
- [ ] `.nvmrc` file present?

## Final Validation Checklist
- [ ] Does the app build from a fresh `npm ci`?
- [ ] Are there zero high-severity vulnerabilities in `npm audit`?
