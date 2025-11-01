---
description: "Generate conventional commit message and execute commit"
---

# Commit Command

You are creating a well-formatted git commit. Follow these instructions exactly.

**Arguments:** $ARGUMENTS

**Your Instructions:**

1. **CHECK** git status:
   - Run `git status --porcelain` to check for changes
   - If no files staged, run `git add .` to stage all modified files
   - If files already staged, proceed with only those files

2. **ANALYZE** the changes:
   - Run `git diff --cached` to see what will be committed
   - Analyze the diff to determine primary change type
   - Identify main scope and purpose

3. **GENERATE** commit message:
   - Choose appropriate emoji and type from reference below
   - Create message following format: `<emoji> <type>: <description>`
   - Keep description concise, clear, imperative mood
   - Show proposed message for confirmation

4. **EXECUTE** the commit:
   - Run `git commit -m "<generated message>"`
   - Display commit hash and confirm success
   - Provide brief summary of what was committed

**Commit Types and Emojis:**
- ✨ feat: New feature
- 🐛 fix: Bug fix
- 📝 docs: Documentation
- 💄 style: Formatting/style
- ♻️ refactor: Code refactoring
- ⚡️ perf: Performance improvements
- ✅ test: Tests
- 🔧 chore: Tooling, configuration
- 🚀 ci: CI/CD improvements
- 🔒️ fix: Security fixes

**Commit Format:**
```
<emoji> <type>: <description>

Examples:
✨ feat: add user authentication system
🐛 fix: resolve memory leak in parser
📝 docs: update API documentation
♻️ refactor: simplify error handling logic
```

**RULES:**
- **USE** imperative mood (add, fix, update, not added, fixed, updated)
- **KEEP** first line under 72 characters
- **BE** specific and clear
- **FOLLOW** conventional commits format

Execute commit now.
