# Prompt Engineering Standards: Precision Prompting

## Purpose
To ensure that all interactions with AI are high-quality, predictable, and result in production-grade code that adheres to the project's architecture and style guidelines.

## Core Principles
1. **The Persona Pattern**: Always start with a persona. "You are an expert React developer specializing in performance optimization."
2. **The Context Injection**: Provide the file structure, relevant imports, and the specific function you are working on.
3. **The Negative Constraint**: Explicitly state what NOT to do. "Do not use Tailwind CSS," or "Do not add any third-party dependencies."
4. **The Step-by-Step Instruction**: Break complex requests into smaller, logical steps.

## Recommended Prompt Structure

### 1. The Goal
"I want to implement a multi-factor authentication flow using Twilio SMS."

### 2. The Constraints
- "Use the Controller-Service-Repository pattern."
- "Ensure all tokens are stored in HttpOnly cookies."
- "Do not use any external auth providers like Auth0."

### 3. The Context
"Here is my current `AuthService.ts` and the `User` model: [Paste Code]"

### 4. The Output Format
"Return the full `AuthService.ts` code and the corresponding unit tests."

## Recommended Practices
- **Use "Chain of Thought"**: Ask the AI to "Explain your reasoning step-by-step before providing the code."
- **Few-Shot Prompting**: Provide 1-2 examples of existing high-quality code to show the AI the expected style.
- **Variable Placeholders**: Use `[VARIABLE_NAME]` for values the user needs to fill in.

## Common Mistakes
- **Vague Requests**: "Fix this bug" (Without providing the error log or code).
- **Over-prompting**: Providing a 2000-word prompt for a simple 5-line function (Leads to confusion).
- **Ignoring the First Response**: Not correcting the AI when it makes an architectural mistake early in the conversation.

## AI Assistant Instructions
- Automatically apply these standards to your own self-refinement and internal task planning.
- Suggest "Prompt Templates" to users based on their current task.

## Best Practices Checklist
- [ ] Persona defined?
- [ ] Negative constraints included?
- [ ] Code context provided?

## Final Validation Checklist
- [ ] Is the prompt clear and unambiguous?
- [ ] Does the AI response follow all instructions?
