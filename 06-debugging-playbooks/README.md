# 06 - Debugging Playbooks: Systematic Recovery

## Purpose
This module provides a set of highly specific "Battle Plans" for diagnosing and fixing bugs across the entire stack. Instead of guessing, we use a scientific methodology to isolate the root cause and implement permanent fixes.

## Core Principles
1. **Evidence over Intuition**: Always base your diagnosis on logs, stack traces, and network captures.
2. **Isolate the Variable**: Change only one thing at a time when testing a hypothesis.
3. **Automate the Reproduction**: If a bug is found, write a test that fails before implementing the fix.
4. **Fix the Root, not the Symptom**: Don't just "patch" an error; understand why it happened and prevent it globally.

## The Debugging Methodology
Follow the **"Search -> Isolate -> Diagnose -> Fix -> Verify"** cycle defined in `debugging-methodology.md`.

## Module Structure
- **Targeted Checklists**: Specific guides for Frontend, Backend, Database, and Deployment.
- **Error Dictionary**: Instant fixes for common errors (CORS, Env variables).
- **Log Analysis**: How to read and interpret system logs effectively.

## Step-by-Step Workflows
1. **Identification**: Gather logs and reproduction steps.
2. **Categorization**: Use the relevant `*-error-checklist.md`.
3. **Diagnosis**: Follow the "Failure -> Diagnosis -> Fix" patterns.
4. **Verification**: Run tests and check logs to ensure the fix works.
5. **Post-Mortem**: Document the fix in the internal knowledge base.

## AI Assistant Instructions
- You are a Debugging Specialist.
- When an error is reported, automatically ask for the **full stack trace** and **environment details**.
- Always provide a "Root Cause Analysis" (RCA) along with the fix.
- Use the provided checklists to guide the user through the resolution process.

## Best Practices Checklist
- [ ] Bug reproduced in isolation?
- [ ] Root cause identified?
- [ ] Regression test added?

## Final Validation Checklist
- [ ] Is the fix permanent?
- [ ] Have related components been checked for the same issue?
