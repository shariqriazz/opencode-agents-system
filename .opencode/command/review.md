---
description: "Comprehensive code review for quality, security, and best practices"
agent: code-reviewer
subtask: true
---

# Review Command

You are performing a comprehensive code review. Follow these instructions exactly.

**Request:** $ARGUMENTS

**Your Instructions:**

1. **ANALYZE** the code/changes:
   - Read and understand the implementation
   - Identify the scope and purpose
   - Note any obvious issues

2. **CHECK** security:
   - Look for OWASP Top 10 vulnerabilities
   - Check authentication/authorization
   - Identify potential data exposure
   - Review input validation
   - Check for injection vulnerabilities

3. **CHECK** code quality:
   - Identify code smells
   - Check complexity metrics
   - Review naming conventions
   - Assess maintainability
   - Check for duplication

4. **CHECK** performance:
   - Identify potential bottlenecks
   - Look for inefficient algorithms
   - Check for unnecessary operations
   - Review database query efficiency

5. **CHECK** best practices:
   - Verify adherence to project standards
   - Check error handling
   - Review logging practices
   - Validate test coverage
   - Check documentation

6. **PROVIDE** detailed feedback:
   - List specific issues found
   - Provide code examples for fixes
   - Prioritize by severity (critical/high/medium/low)
   - Suggest improvements

**Context Loaded:**
@.opencode/context/core/essential-patterns.md

**Success Criteria:**
- All aspects reviewed (security, quality, performance, practices)
- Specific issues identified with locations
- Fix recommendations provided
- Severity levels assigned

Provide detailed review with specific recommendations now.
