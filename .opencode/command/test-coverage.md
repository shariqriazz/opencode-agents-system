---
description: "Analyze test coverage and suggest improvements"
agent: test-strategist
subtask: true
---

Analyze test coverage for $ARGUMENTS:

!`npm test -- --coverage 2>&1 || true`

**Your Instructions:**
1. **ANALYZE** coverage report
2. **IDENTIFY** untested critical paths
3. **PRIORITIZE** testing needs
4. **RECOMMEND** specific tests to write

Provide actionable testing recommendations.
