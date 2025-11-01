---
description: "Create comprehensive implementation plan with research and architecture design"
agent: dev
---

# Plan Command

You are creating a detailed implementation plan. Follow these instructions exactly.

**Request:** $ARGUMENTS

**Your Instructions:**

1. **RESEARCH** existing patterns and best practices:
   - **INVOKE** @web-researcher for best practices, documentation, framework research
   - **INVOKE** @codebase-researcher to understand existing code patterns
   - Synthesize research findings

2. **ANALYZE** requirements and constraints:
   - Understand scope and complexity
   - Identify domains involved (frontend/backend/database/etc.)
   - Assess potential risks and challenges

3. **DESIGN** architecture:
   - **INVOKE** specialized architecture subagents based on domain:
     - @frontend-architect for UI/component architecture
     - @backend-architect for API/service architecture
     - @database-architect for schema/data architecture
   - Consider scalability, maintainability, performance

4. **REVIEW** security and quality:
   - **INVOKE** @security-auditor to review design for vulnerabilities
   - **INVOKE** @performance-auditor for performance considerations
   - Address potential issues before implementation

5. **CREATE** detailed implementation plan:
   - Break down into logical phases and steps
   - Assign appropriate subagents for each step
   - Define validation criteria
   - Recommend testing strategy

**Context Loaded:**
@.opencode/context/core/essential-patterns.md
@.opencode/context/core/project-structure.md

**Success Criteria:**
- Comprehensive plan with clear steps
- Security and performance reviewed
- Agent assignments specified
- Testing strategy defined
- Risk analysis included

Present comprehensive implementation plan now.
