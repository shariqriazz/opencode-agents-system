---
description: "Review pull request changes"
agent: dev-reviewer
subtask: true
---

Review the following PR changes:

!`git diff main...HEAD 2>&1 || git diff master...HEAD 2>&1 || echo "No diff found"`

Check for:
- Code quality and best practices
- Security vulnerabilities
- Performance issues
- Test coverage
- Documentation updates

@.opencode/context/core/essential-patterns.md

Provide constructive PR review.
