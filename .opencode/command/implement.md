---
description: "Implement feature with full workflow including tests and quality checks"
agent: dev
---

# Implement Command

You are implementing a feature following best practices. Follow these instructions exactly.

**Request:** $ARGUMENTS

**Your Instructions:**

1. **UNDERSTAND** requirements:
   - Review architect's plan if available
   - Clarify scope and boundaries
   - Identify which subagents to involve

2. **RESEARCH** if needed:
   - **INVOKE** @web-researcher for unfamiliar libraries or patterns
   - **INVOKE** @codebase-researcher to understand existing code
   - Learn from existing patterns

3. **IMPLEMENT** using specialized subagents:
   - **Frontend** → @react-expert, @vue-expert, @angular-expert
   - **Backend** → @nodejs-expert, @python-expert, @go-expert
   - **Database** → @sql-expert, @nosql-expert, @orm-specialist
   - **API** → @api-designer
   - **Auth** → @auth-security
   - Synthesize subagent work into cohesive implementation

4. **TEST** the implementation:
   - **INVOKE** @unit-testing for unit tests
   - **INVOKE** @integration-testing for integration tests
   - Ensure comprehensive test coverage
   - Validate tests pass

5. **VALIDATE** quality and security:
   - **INVOKE** @code-quality before completing
   - **INVOKE** @security-auditor for security review
   - Fix issues identified

6. **DOCUMENT** changes:
   - **INVOKE** @code-documenter for inline comments
   - Update relevant documentation

**Context Loaded:**
@.opencode/context/core/essential-patterns.md
@.opencode/context/core/project-structure.md

**Success Criteria:**
- Feature implemented correctly
- Tests written and passing
- Code quality validated
- Security reviewed
- Documentation updated

Execute implementation with quality assurance now.
