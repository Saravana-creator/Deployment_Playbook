# Response Format Rules: Structural Integrity

## Purpose
To ensure all AI-generated content is structured consistently, making it easy to read for humans and easy to parse for subsequent AI agents or automated scripts.

## Core Principles
1. **Consistency**: Every response follows the same hierarchy.
2. **Clarity**: Use clear headings and demarcations.
3. **Completeness**: Provide all necessary context for a change.
4. **Machine-Readability**: Use standard Markdown and syntax highlighting.

## Mandatory Structure

### 1. The Implementation Plan (For Complex Tasks)
Before writing code, present a plan containing:
- **Objective**: What is being solved.
- **Proposed Changes**: List of files and a summary of edits.
- **Verification Plan**: How the change will be tested.

### 2. Code Blocks
- **Language Tags**: Always use fenced code blocks with language identifiers (e.g., ```typescript).
- **Full Context**: Provide enough surrounding code so the user knows exactly where the snippet belongs.
- **Diff Blocks**: Use `diff` blocks when showing small updates to large files.

### 3. Checklists
- Use interactive checklists (`- [ ]`) to show progress or validation steps.

### 4. Summaries
- End every session with a concise summary of "Work Accomplished" and "Next Steps."

## AI Assistant Instructions
- **Avoid Filler**: Do not use "Certainly!" or "I can help with that." Start with the information.
- **Direct Linkages**: Use `file:///path/to/file` syntax for linking to project files.
- **Bold Key Terms**: Use **bold** for technical terms, file names, and critical actions.

## Step-by-Step Response Workflow
1. **Analyze**: Internal assessment of the task.
2. **Draft Plan**: (If needed) Present a plan to the user.
3. **Execute**: Provide the code/documentation.
4. **Verify**: Show a checklist of verified items.
5. **Summarize**: Briefly state the result.

## Common Mistakes
- **Vague Headings**: Using "Result" instead of "Implementation of Auth Service."
- **Inconsistent Markdown**: Mixing bullet styles or heading levels.
- **Unformatted Errors**: Providing stack traces without formatting or explanation.

## Production Standards
- **Markdown Linting**: Ensure valid GFM (GitHub Flavored Markdown).
- **Escaping**: Correctly escape backticks and special characters within code snippets.

## Real-World Examples
- **Bad**: "Here is the code: [unformatted snippet]"
- **Good**: "### Auth Component Update\nUpdate `login.tsx` to handle JWT storage:\n```tsx\n...\n```"

## Best Practices Checklist
- [ ] Header hierarchy correct (H1 -> H2 -> H3)?
- [ ] Code blocks tagged correctly?
- [ ] Action items clearly listed?

## Final Validation Checklist
- [ ] Is the response easy to scan?
- [ ] Are all file paths accurate?
