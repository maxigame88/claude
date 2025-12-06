# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

**Repository**: `maxigame88/claude`
**Description**: Claude project repository
**Status**: Initial setup phase

## Repository Structure

```
claude/
├── README.md          # Project overview and documentation
├── CLAUDE.md          # AI assistant guidelines (this file)
└── .git/              # Git version control
```

## Development Guidelines

### Git Workflow

1. **Branch Naming**: Use descriptive branch names following the pattern:
   - `feature/<description>` for new features
   - `fix/<description>` for bug fixes
   - `docs/<description>` for documentation changes
   - `refactor/<description>` for code refactoring

2. **Commit Messages**: Write clear, descriptive commit messages:
   - Use present tense ("Add feature" not "Added feature")
   - Keep the first line under 72 characters
   - Include context in the body when necessary

3. **Pull Requests**:
   - Provide clear descriptions of changes
   - Reference any related issues
   - Ensure all tests pass before requesting review

### Code Style

When code is added to this repository, follow these conventions:

- Use consistent indentation (spaces preferred, typically 2 or 4 based on language)
- Write self-documenting code with meaningful variable/function names
- Add comments only when logic isn't self-evident
- Keep functions focused and single-purpose

### File Organization

- Keep related files grouped together
- Use clear, descriptive file and directory names
- Place configuration files in the repository root
- Organize source code in a `src/` directory (when applicable)

## For AI Assistants

### Key Principles

1. **Read Before Modifying**: Always read existing files before making changes
2. **Minimal Changes**: Make only the changes necessary to complete the task
3. **Preserve Style**: Match existing code style and conventions
4. **No Over-Engineering**: Keep solutions simple and focused
5. **Security First**: Never introduce security vulnerabilities

### Task Approach

1. Understand the request fully before starting
2. Explore relevant files and context
3. Plan the implementation approach
4. Make changes incrementally
5. Verify changes work correctly
6. Commit with clear messages

### What to Avoid

- Adding unnecessary dependencies
- Creating files that aren't needed
- Making changes outside the scope of the request
- Guessing at implementation details without investigation
- Ignoring existing patterns and conventions

## Testing

When tests are added to this project:

- Run all tests before committing changes
- Ensure new functionality has appropriate test coverage
- Fix any broken tests before proceeding

## Building and Running

Instructions will be added as the project develops.

## Dependencies

Dependencies will be documented as they are added to the project.

## Configuration

Configuration details will be documented as the project develops.

---

*This file should be updated as the project evolves to reflect current practices and structure.*
