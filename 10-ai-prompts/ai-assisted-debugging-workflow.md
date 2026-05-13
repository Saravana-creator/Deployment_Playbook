# AI-Assisted Debugging Workflow: Precision Diagnosis

## Purpose
This guide defines the "Golden Path" for using AI to fix bugs. It minimizes "guess-and-check" cycles, saving credits and time by enforcing a scientific methodology.

## Core Principles
1. **Evidence-First**: Never prompt without logs or stack traces.
2. **Isolation**: Use the AI to isolate the bug to a single file or function before proposing a fix.
3. **Hypothesis Testing**: Ask the AI to generate 3 possible causes before choosing one to implement.
4. **Regression Guard**: Always ask for a test case that reproduces the bug.

## AI Assistant Instructions (Debugging Protocol)
When tasked with a bug fix, execute this logic:
1. **Log Analysis**: Parse the provided error log/stack trace. Identify the file and line.
2. **Context Retrieval**: Read the 50 lines above and below the failure point.
3. **Variable Audit**: Identify the state of variables at the moment of failure.
4. **Fix Proposal**: Provide the minimal code change required.
5. **Validation**: Generate a `Jest` or `Vitest` snippet to verify the fix.

## Efficiency Prompt Template
> "Based on the attached logs, identify the root cause of this [Error Type]. 1. State the cause. 2. Provide the fix. 3. Provide a reproduction test case. Constraints: No fluff, no apologies."

## Debugging Workflow Checklist
- [ ] Log/Stack trace provided?
- [ ] Source file context shared?
- [ ] Environment variables checked?
- [ ] Fix verified with a test?

## Token Efficiency Rule
*Discard any part of the file that is not directly related to the error path. Focus only on the 'Hot Path' of execution.*
