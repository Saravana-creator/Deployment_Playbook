# 13 - Error Dictionary: The Rapid Resolution Map

## Purpose
This module is a high-speed reference for AI agents to diagnose and fix common development errors. It focuses on the "Cause -> Fix" pattern to minimize debugging time and credit usage.

## Core Principles
1. **Searchability**: Errors are categorized by environment (Frontend, Backend, Deployment).
2. **Actionable Fixes**: Every entry must provide a direct code snippet or terminal command to resolve the issue.
3. **Prevention**: Include a brief "Pro-Tip" to avoid the error in the future.

## AI Assistant Instructions (Diagnosis Workflow)
When an error is reported:
1. **Search the Map**: Match the error message or code to the entries in this module.
2. **Apply the Fix**: Immediately suggest the resolution provided in the dictionary.
3. **Verify**: Ask the user to run the fix and report back.

## Dictionary Sections
1. **[Frontend Runtime Errors](file:///d:/Development_Playbook/AI-Coding-Playbook/13-error-dictionary/frontend-runtime-errors.md)**: React, Vite, and Browser issues.
2. **[Backend Logic Errors](file:///d:/Development_Playbook/AI-Coding-Playbook/13-error-dictionary/backend-logic-errors.md)**: Express, Node, and Database issues.
3. **[Deployment & Infra Errors](file:///d:/Development_Playbook/AI-Coding-Playbook/13-error-dictionary/deployment-infra-errors.md)**: Vercel, Docker, and CI/CD issues.

## Checklist for AI Diagnosis
- [ ] Error message matches a known pattern?
- [ ] Fix provided as a single, copy-pasteable block?
- [ ] Prevention strategy mentioned?

## Token Efficiency Rule
*Do not explain why the error happened in depth. Provide the 'Fix' and the 'Prevention' only.*
