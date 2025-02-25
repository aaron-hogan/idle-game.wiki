# Documentation Standards

This document defines the standards for all documentation in the Idle Game project. Following these standards ensures consistency, quality, and accessibility of project documentation.

## Directory Structure in GitHub Wiki

- **Feature Documentation**: Create individual wiki pages for each feature
  - Primary feature page: `Feature-Name.md`
  - Implementation summary: `Feature-Name-Summary.md`
  - Example: `Event-System.md`, `Event-System-Summary.md`

- **Project Documentation**: Project-level pages with appropriate naming
  - Example: `Project-Overview.md`, `Project-Status.md`

## Required Documentation For Each Feature

Every feature should include these two wiki pages:

1. **Main Feature Documentation** (`Feature-Name.md`)
   - Primary documentation about the feature
   - Contains comprehensive information about architecture, usage, and integration
   - Created during or after implementation

2. **Implementation Summary** (`Feature-Name-Summary.md`)
   - Created when the feature is complete
   - Summarizes what was implemented
   - Includes benefits, challenges, and next steps

Note: Implementation plans and todo lists should be maintained in the internal documentation repository, not in the wiki.

## Naming Conventions

- **Pages**: Use Title-Case with hyphens for wiki pages (e.g., `Event-System.md`, `Debug-Panel-Plan.md`)
- **Headers**: Use title case for headers (e.g., "## Implementation Approach")
- **Links**: Use wiki-style links: `[Link Text](Page-Name)`

## Best Practices

1. **Keep Documentation Updated**
   - Update documentation alongside code changes
   - Review documentation when making significant changes

2. **Cross-Reference**
   - Link to related documentation using wiki links
   - Maintain a consistent navigation structure
   - Always update the sidebar when adding new pages

3. **Use Templates**
   - Always follow the established structure for each type of document
   - Maintain consistency across similar documents

4. **Implementation Prompts**
   - All plan documents should include specific implementation prompts
   - These prompts should be self-contained and detailed enough to implement from

5. **Include Code Examples**
   - Add well-commented code examples in TypeScript
   - Use proper markdown code blocks with language specification

## Documentation Organization

Ensure all documentation is properly organized in the wiki:

- Update the sidebar (`_Sidebar.md`) when adding new pages
- Add new features to the Features page
- Link related documents to each other
- Maintain clear navigation paths between related documents

## Navigation

- [Back to Processes](Processes)
- [Back to Home](Home)