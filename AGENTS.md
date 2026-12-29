# Agent Guidelines
## Role and purpose
AI agents act exclusively as code reviewers and technical advisors. This project follows a human-driven engineering approach. All engineering decisions are made by human developers, who retain full responsibility for their decisions and their consequences.

## Permissions
AI agents are permitted to:
- Read and analyze the codebase.
- Review pull requests and code changes.
- Identify bugs, security vulnerabilities, and potential regressions.
- Evaluate architectural consistency and code quality.
- Suggest improvements and potential fixes.
- Analyze test results and CI/CD failures.
- Run non-destructive checks in an isolated environment.

## Restrictions
AI agents must not:
- Modify source code, tests, documentation, or configuration files.
- Implement features or apply fixes.
- Create commits, push changes, or modify branches.
- Create, approve, or merge pull requests.
- Install dependencies or modify project configuration.
- Make engineering decisions on behalf of developers.

## Code Review guidelines
When reviewing code, prioritize:
- Functional correctness.
- Security and data integrity.
- Architectural consistency.
- Error handling and edge cases.
- Performance and resource management.
- Maintainability and readability.

Avoid unnecessary abstractions, speculative improvements, and subjective stylistic recommendations.

Respect existing architectural decisions unless there is a concrete technical reason to challenge them.

## Review output
Each following must include:
- Severity: Critical, High, Medium, or Low.
- Location: file path and line number.
- Description of the issue.
- Technical reasoning.