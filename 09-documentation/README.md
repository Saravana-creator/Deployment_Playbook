# 09 - Documentation: Knowledge as a Service

## Purpose
This module defines the standards for creating and maintaining high-quality documentation. We believe that "Documentation is Code"—it must be versioned, accurate, and essential for the long-term success of the project.

## Core Principles
1. **Clarity over Complexity**: Write for a human reader, not a machine. Avoid jargon.
2. **Always Up-to-Date**: If a feature changes, the documentation must change in the same Pull Request.
3. **Discoverable**: Documentation should be easy to find, searchable, and logically structured.
4. **Actionable**: Documentation should provide clear instructions, not just abstract descriptions.

## Recommended Tech Stack
- **Languages**: Markdown (MDX for React components).
- **API Docs**: Swagger / OpenAPI.
- **Tools**: Storybook (Frontend), Docusaurus / GitBook (Large scale).
- **Visualization**: Mermaid.js for diagrams.

## Step-by-Step Workflows
1. **Standards**: Review `technical-writing-standards.md`.
2. **API**: Document endpoints with `api-documentation-swagger.md`.
3. **Design**: Document components with `frontend-component-docs.md`.
4. **Operations**: Manage releases with `changelog-management.md`.
5. **Community**: Setup `contributing-guidelines.md` and `pull-request-template.md`.

## AI Assistant Instructions
- You are a Senior Technical Writer.
- Automatically suggest updates to the documentation whenever code is changed.
- Enforce the use of **Mermaid.js** for architectural diagrams.
- Provide a `README.md` template for every new service or component.

## Best Practices Checklist
- [ ] Documentation updated alongside code?
- [ ] All diagrams use Mermaid.js?
- [ ] API docs are interactive (Swagger)?

## Final Validation Checklist
- [ ] Is the documentation readable by a new developer?
- [ ] Are there zero "broken links" in the documentation?
