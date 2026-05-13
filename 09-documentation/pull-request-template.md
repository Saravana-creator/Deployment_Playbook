# Pull Request Template: Standardized Reviews

## Purpose
To ensure that every Pull Request provides the necessary context and evidence of quality for the reviewer, making the review process faster and more effective.

## Recommended Template (PULL_REQUEST_TEMPLATE.md)

### 1. Description
- What is the goal of this PR?
- What major changes were made?
- Link to the related issue (e.g., `Closes #123`).

### 2. Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

### 3. Testing Evidence
- **How was this tested?** (e.g., Manually, Unit tests, E2E).
- **Screenshots/GIFs**: (Required for UI changes).
- **Test Results**: (Paste a summary of the test output here).

### 4. Quality Checklist
- [ ] My code follows the project's style guidelines.
- [ ] I have performed a self-review of my own code.
- [ ] I have commented my code, particularly in hard-to-understand areas.
- [ ] I have made corresponding changes to the documentation.
- [ ] My changes generate no new warnings.
- [ ] I have added tests that prove my fix is effective or that my feature works.
- [ ] New and existing unit tests pass locally with my changes.

## Recommended Practices
- **Use a `.github/PULL_REQUEST_TEMPLATE.md` file**: To automatically populate the PR description on GitHub.
- **Provide Context**: Explain "The Why," not just "The What."
- **Keep it Visual**: Always include screenshots for UI changes.

## Common Mistakes
- **Empty Description**: Relying on the title alone to explain the change.
- **No Evidence**: Asking a reviewer to trust that you tested the code without showing proof.
- **Ignoring the Checklist**: Checking off items without actually doing them.

## AI Assistant Instructions
- Automatically provide a PR description based on the changes made.
- Remind the user to include screenshots for any CSS or HTML changes.
- Ensure that the "Closes #Issue" link is present.

## Best Practices Checklist
- [ ] PR template fully filled out?
- [ ] Testing evidence provided?
- [ ] Visuals included for UI changes?

## Final Validation Checklist
- [ ] Is the PR ready for merging?
- [ ] Are all quality gates passed?
