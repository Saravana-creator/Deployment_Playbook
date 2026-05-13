# Changelog Management: Communicating Progress

## Purpose
To ensure that all changes to the application are documented in a human-readable, chronological list, allowing stakeholders and developers to see what has changed, why, and what is coming next.

## Core Principles
1. **Human-Readable**: Changelogs are for people, not machines.
2. **Standardized**: Follow the "Keep a Changelog" and "Conventional Commits" formats.
3. **Semantic Versioning (SemVer)**: Use `Major.Minor.Patch` to communicate the impact of changes.
4. **Grouped Changes**: Categorize changes as Added, Changed, Deprecated, Removed, Fixed, or Security.

## Conventional Commits
Use a structured commit message format to allow for automated changelog generation:
- `feat: add user profile page` (Minor)
- `fix: resolve crash on login` (Patch)
- `feat!: switch to new database provider` (Major / Breaking Change)

## Recommended Structure (CHANGELOG.md)

### [1.2.0] - 2026-05-13
#### Added
- Integration with Stripe for payments.
- Dark mode support for the dashboard.

#### Fixed
- Issue where the search bar was hidden on mobile devices.

#### Security
- Updated `jsonwebtoken` to fix a vulnerability.

## Recommended Tools
- **Standard-Version / Semantic-Release**: For automated versioning and changelog generation based on commits.
- **Husky**: To enforce conventional commit messages on every commit.
- **Release-it**: For manual but guided releases.

## Recommended Practices
- **Never include internal IDs**: Don't put Jira ticket numbers or internal PR IDs in the user-facing changelog.
- **Document Breaking Changes**: Clearly mark any change that requires manual intervention or breaks existing APIs.
- **Update with Every Release**: Don't wait 6 months to write the changelog.

## Common Mistakes
- **Vague Entries**: Writing "Bug fixes" or "Minor updates" (Be specific!).
- **Listing Commits directly**: A changelog should be a summary, not a raw list of 50 commit messages.
- **Ignoring Security Fixes**: Failing to highlight critical security updates.

## AI Assistant Instructions
- Automatically suggest a "Changelog Entry" for every major feature or fix.
- Enforce the use of **Conventional Commits** in all suggested commit messages.
- Suggest "Automated Release" tools like `Semantic-Release` for production projects.

## Real-World Failure Cases
- **Failure**: A company releases a "Breaking Change" that renames a critical API endpoint. Because they didn't mention it in the changelog, 1000 customers' integrations break simultaneously.
- **Fix**: Use `feat!:` or a dedicated "Breaking Changes" section to highlight high-impact updates.

## Best Practices Checklist
- [ ] Conventional Commits used?
- [ ] Semantic Versioning followed?
- [ ] Breaking changes highlighted?

## Final Validation Checklist
- [ ] Is the changelog accurate and easy to read?
- [ ] Does it provide value to the end-user/stakeholder?
