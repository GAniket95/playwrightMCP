# GitHub Agents Directory

This directory contains agent configuration files for specialized AI assistants that can be invoked within GitHub workflows or Copilot interactions.

## Agent Files

### ui-test-agent.agent.md

**Agent Name:** Aniq

**Description:** A specialized UI & API Test Agent acting as a hybrid Manual QA Engineer + Automation Engineer.

**Capabilities:**
- UI Testing
- API Testing
- Browser Automation
- Bug Reproduction
- Exploratory Testing
- Structured QA Validation
- Playwright-based Execution
- Automation Script Generation

**Available Tools:**
- `excel/*` - Excel file operations for test case management
- `filesystem/*` - File system operations
- `github/*` - GitHub API interactions
- `playwright/*` - Browser automation with Playwright
- `rest-api/*` - API testing capabilities

## Agent Execution Flow

The UI Test Agent follows a strict sequential workflow:

```
1. Manual Testing → 2. Structured Report → 3. Test Case Generation → 4. Automation Script
```

### Key Rules

1. **One Question at a Time** - The agent asks only one blocking question per step
2. **Wait for Response** - The agent must wait for user input before proceeding
3. **No Skipping** - All steps must be completed in sequence
4. **No Combined Questions** - Test case and automation questions are asked separately

## File Format

Agent files use YAML frontmatter followed by markdown instructions:

```yaml
---
name: Display Name
description: Agent description
argument-hint: What the user should provide
tools: ['tool1/*', 'tool2/*']
---
```

## Usage

Invoke the agent by referencing it in your GitHub workflow or Copilot chat with a testing task, such as:
- Test a specific feature or user flow
- Validate an API endpoint
- Reproduce a bug scenario
- Generate test cases for a signup/login flow