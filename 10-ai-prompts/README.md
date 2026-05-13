# 10 - AI Prompts: The Art of Collaboration

## Purpose
This module defines the standards for interacting with AI coding assistants (like Antigravity, Claude, or ChatGPT). We treat "Prompting" as an engineering discipline—requiring structure, context, and iterative refinement.

## Core Principles
1. **Context is King**: Always provide the relevant code snippets, error logs, and architectural constraints.
2. **Role-Based Prompting**: Explicitly tell the AI what persona to adopt (e.g., "Senior Lead Engineer," "QA Specialist").
3. **Instruction over Request**: Give clear, imperative instructions (e.g., "Implement the repository pattern for...") rather than vague requests.
4. **Iterative Refinement**: If the first response is not perfect, refine the prompt with more constraints rather than giving up.

## Recommended Prompting Framework (S.T.A.R.)
- **Situation**: Describe the current state of the code and the environment.
- **Task**: State exactly what needs to be done.
- **Action**: Provide the specific steps or constraints the AI must follow.
- **Result**: Define the expected output format (e.g., "Markdown with a code block").

## Step-by-Step Workflows
1. **Foundation**: Review `prompt-engineering-standards.md`.
2. **Bug Fixing**: Use `bug-fix-prompt.md` for rapid diagnosis.
3. **Features**: Use `feature-generation-prompt.md` for new logic.
4. **Security**: Audit code using `security-audit-prompt.md`.
5. **Workflow**: Implement the `ai-assisted-debugging-workflow.md`.

## AI Assistant Instructions
- You are an AI Interaction Expert.
- Automatically suggest improvements to user prompts to increase accuracy.
- Enforce the use of the "Senior Engineer" standards in all AI-generated code.
- Provide a "Prompt Template" for every major development task.

## Best Practices Checklist
- [ ] Role-based persona defined?
- [ ] Full context (code/logs) provided?
- [ ] Specific output format requested?

## Final Validation Checklist
- [ ] Does the AI response solve the problem correctly?
- [ ] Is the generated code production-ready?
