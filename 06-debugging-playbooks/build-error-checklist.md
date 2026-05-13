# Build Error Checklist: Transpilation Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing failures during the compilation/build phase, ensuring that code can be successfully transformed into production-ready assets.

## Failure → Diagnosis → Fix Patterns

### 1. "TypeScript Error (Property does not exist)"
- **Diagnosis**: The code is trying to access a property that isn't defined in the Interface/Type.
- **Fix**: Update the interface or add a null check (`?.`). Avoid using `// @ts-ignore`.

### 2. "Module not found (Vite/Webpack)"
- **Diagnosis**: Incorrect import path or case-sensitivity issue (e.g., `import User from './user'`).
- **Fix**: Verify the exact filename and path. Check if the file extension is required (e.g., `.jsx`).

### 3. "SyntaxError: Unexpected token"
- **Diagnosis**: Old build tool version or missing Babel/SWC configuration.
- **Fix**: Update the build tool (`vite`, `next`, `react-scripts`). Check for missing `.babelrc` or `tsconfig.json` settings.

### 4. "Memory Limit Exceeded (JavaScript heap out of memory)"
- **Diagnosis**: The build process is too heavy for the current environment.
- **Fix**: Increase the memory limit: `NODE_OPTIONS=--max-old-space-size=4096 npm run build`.

### 5. "Tailwind CSS not applying"
- **Diagnosis**: Incorrect `content` path in `tailwind.config.js`.
- **Fix**: Verify that all file paths (e.g., `./src/**/*.{js,ts,jsx,tsx}`) are included in the configuration.

## Step-by-Step Checklist
- [ ] TypeScript compiler (`tsc`) passes?
- [ ] Build tool configuration (Vite/Webpack) verified?
- [ ] Import paths checked for case-sensitivity?
- [ ] Build environment (Node version) matches local?
- [ ] Temp build folders (`.next`, `dist`, `.cache`) cleared?

## Recommended Tools
- **TS-Prune**: To find unused exports.
- **Bundle Analyzer**: To find large chunks/dependencies.
- **Vite Inspect**: To debug plugin and transform issues.

## AI Assistant Instructions
- When a "Build Error" is reported, ask for the specific line number and the error message.
- Automatically suggest `tsc --noEmit` to verify type safety before running a full build.
- Check for "Zombie Imports" (imported but unused) which can sometimes cause build warnings/errors.

## Best Practices Checklist
- [ ] Strict mode enabled in `tsconfig.json`?
- [ ] Zero linting errors?
- [ ] Bundle size optimized?

## Final Validation Checklist
- [ ] Does the production build run without console errors?
- [ ] Are all assets (images/fonts) correctly bundled?
