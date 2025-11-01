# OpenCode Multi-Agent System

A comprehensive multi-agent system for OpenCode featuring 79 specialized agents, 33 custom commands, and 15 context pattern files - all optimized with appropriate models and configurations for software engineering tasks.

## 🎯 System Overview

This repository contains a production-ready multi-agent system with:

- **1 Primary Agent**: `dev` - Full development lifecycle orchestrator
- **79 Specialized Subagents**: Domain experts across all aspects of software development
- **33 Custom Commands**: Intelligent workflow automation with context loading
- **15 Context Files**: Knowledge base with patterns and best practices
- **Model-Optimized**: Each agent configured with the optimal model (GPT-5, Sonnet, etc.)
- **Temperature-Tuned**: Precise temperature settings for each task type
- **Security-First**: Comprehensive permission controls

## 📊 System Components

### Agents (80 Total)

#### Primary Agent (1)
- **dev** - Full development lifecycle orchestrator that intelligently delegates to specialized subagents

#### Specialized Subagents (79)

**Planning & Architecture** (GPT-5 High/Medium)
- backend-architect, frontend-architect, database-architect
- infra-architect, mobile-architect
- api-designer, data-modeling, test-strategist

**Implementation** (Sonnet Fast)
- **Languages**: react-expert, vue-expert, angular-expert, nodejs-expert, python-expert, go-expert, rust-expert, java-expert
- **Mobile**: react-native-expert, flutter-expert, ios-expert, android-expert
- **Database**: sql-expert, nosql-expert, orm-specialist
- **UI/Styling**: css-expert, state-management, ui-components
- **Specialized**: blockchain-expert, embedded-systems, game-developer, desktop-apps

**Analysis & Review** (Sonnet Thinking)
- code-reviewer, security-auditor, performance-auditor
- refactoring-expert, legacy-modernizer, query-optimization
- mobile-security

**Testing** (Sonnet)
- unit-testing, integration-testing, e2e-testing
- frontend-testing, backend-testing
- test-maintenance, test-data-management

**DevOps** (GPT-5 Codex Medium / Sonnet)
- **Complex**: kubernetes-expert, terraform-expert, aws-architect, azure-architect, gcp-architect
- **Standard**: docker-specialist, ci-cd-engineer, monitoring-observability, logging-specialist, secrets-management

**Documentation** (Sonnet)
- technical-writer, code-documenter, api-documenter
- changelog-maintainer, onboarding-guide

### Commands (33 Total)

Commands serve as intelligent entry points that load context and route to appropriate agents.

#### Workflow Commands (6)
- `/plan` - Create comprehensive implementation plan with research
- `/implement` - Implement feature with full workflow
- `/review` - Comprehensive code review
- `/refactor` - Refactor code following best practices
- `/research-web` - Research best practices online
- `/research-code` - Scan and understand codebase patterns

#### Testing Commands (4)
- `/test-unit` - Write comprehensive unit tests
- `/test-integration` - Write integration tests
- `/test-e2e` - Write end-to-end tests
- `/test-coverage` - Analyze test coverage and suggest improvements

#### Security & Quality Commands (4)
- `/security-audit` - Perform comprehensive security audit
- `/quality-check` - Analyze code quality metrics
- `/accessibility` - Check accessibility compliance
- `/performance` - Analyze and optimize performance

#### Documentation Commands (3)
- `/document` - Generate comprehensive documentation
- `/comment-code` - Add inline code comments
- `/api-docs` - Generate API documentation

#### Specialized Workflow Commands (8)
- `/design-api` - Design REST/GraphQL API
- `/design-db` - Design database schema
- `/optimize-query` - Optimize database queries
- `/migrate-db` - Create database migration
- `/setup-ci` - Setup CI/CD pipeline
- `/dockerize` - Create Dockerfile and docker-compose
- `/deploy-k8s` - Create Kubernetes manifests
- `/terraform` - Create Terraform infrastructure code

#### Git & Version Control Commands (3)
- `/commit` - Generate conventional commit message
- `/changelog` - Update changelog with recent changes
- `/review-pr` - Review pull request changes

#### Quick Fixes & Utilities (5)
- `/fix-lint` - Fix linting errors
- `/fix-types` - Fix TypeScript type errors
- `/deps-update` - Update dependencies safely
- `/explain` - Explain code or concept
- `/debug` - Help debug an issue

### Context Files (15 Total)

Context files are automatically loaded into agent memory via @ references in commands.

#### Core Context (2) - Always Loaded
- `core/essential-patterns.md` - Fundamental patterns used across all development
- `core/project-structure.md` - Project organization and conventions

#### Frontend Context (3)
- `frontend/react-patterns.md` - React hooks, components, patterns
- `frontend/component-patterns.md` - Reusable component design
- `frontend/state-management.md` - Redux/Zustand/MobX patterns

#### Backend Context (2)
- `backend/api-patterns.md` - REST/GraphQL/gRPC design
- `backend/auth-patterns.md` - OAuth2/JWT/session management

#### Database Context (2)
- `database/schema-patterns.md` - Schema design, relationships
- `database/query-patterns.md` - SQL optimization, CTEs

#### Testing Context (1)
- `testing/test-patterns.md` - General testing principles

#### DevOps Context (3)
- `devops/docker-patterns.md` - Dockerfile, docker-compose
- `devops/kubernetes-patterns.md` - K8s manifests, Helm
- `devops/ci-cd-patterns.md` - GitHub Actions, GitLab CI

#### Mobile Context (1)
- `mobile/react-native-patterns.md` - RN, Expo, native modules

#### Security Context (1)
- `security/security-patterns.md` - OWASP, auth, encryption

## 🚀 Quick Start

### 1. Using the Dev Agent

The `dev` agent is your primary orchestrator that handles the complete development lifecycle:

```bash
# Simply describe what you need
"Add user authentication with OAuth2"

# The dev agent will automatically:
# 1. Research using @web-researcher and @codebase-researcher
# 2. Plan architecture using specialized architect agents
# 3. Implement using domain expert agents
# 4. Test using testing specialists
# 5. Review using quality and security auditors
# 6. Document using documentation specialists
```

### 2. Using Commands

Commands provide workflow automation with context loading:

```bash
# Plan a feature
/plan "Add real-time notifications"

# Implement it
/implement "Implement WebSocket notifications"

# Review the code
/review @src/notifications/

# Run security audit
/security-audit @src/auth/

# Commit changes
/commit
```

### 3. Manual Subagent Invocation

You can directly invoke any specialist:

```bash
@react-expert optimize this component
@security-auditor review authentication
@database-architect design user schema
@kubernetes-expert create deployment manifests
```

## 🎨 Model Configuration Strategy

### GPT-5 Models (Planning & Complex Infrastructure)
**Used for**: Complex architecture decisions, planning, infrastructure

```yaml
model: openrouter/openai/gpt-5  # or gpt-5 or gpt-5
reasoningEffort: high  # or medium
textVerbosity: low
reasoningSummary: auto
```

**Agents**:
- **GPT-5 High** (6): backend-architect, frontend-architect, database-architect, infra-architect, mobile-architect, data-modeling
- **GPT-5 Medium** (2): api-designer, test-strategist
- **GPT-5 Codex Medium** (6): microservices, kubernetes-expert, terraform-expert, aws-architect, azure-architect, gcp-architect

### Claude Sonnet 4.5 Standard (Fast Implementation)
**Used for**: Most implementation, testing, documentation

```yaml
model: openrouter/anthropic/claude-sonnet-4.5
temperature: 0.2-0.3
maxTokens: 64000
thinking:
  type: disabled
```

**Agents**: 65 agents including all language experts, testing, DevOps, and documentation

### Claude Sonnet 4.5 Thinking (Deep Analysis)
**Used for**: Security audits, complex analysis, refactoring

```yaml
model: openrouter/anthropic/claude-sonnet-4.5-thinking
temperature: 0.2
maxTokens: 64000
thinking:
  type: enabled
  budgetTokens: 51200
```

**Agents**: code-reviewer, security-auditor, performance-auditor, refactoring-expert, legacy-modernizer, query-optimization, mobile-security

## 🌡️ Temperature Guidelines

- **0.2**: Focused, deterministic (analysis, security, reviews)
- **0.3**: Balanced (most implementation tasks)
- **GPT-5 models**: Use `reasoningEffort` instead of temperature

## 📖 How Context Loading Works

Commands automatically load relevant context files using @ references:

```markdown
# Example from /plan command
@.opencode/context/core/essential-patterns.md
@.opencode/context/core/project-structure.md
```

**Benefits**:
- Agents start with full knowledge of your patterns
- Consistent results across all commands
- Fast execution without pattern discovery
- Your exact patterns, not generic ones

**Context Loading Rules**:
- Core patterns always loaded
- Domain-specific patterns loaded based on task
- Maximum 4 context files per command
- 50-150 lines per context file (focused and actionable)

## 🔒 Security Features

All agents are configured with:
- ✅ Deny access to `.env`, `.secret`, `.key` files
- ✅ Deny access to `node_modules` and `.git`
- ✅ Granular bash command permissions
- ✅ Read-only for analysis agents
- ✅ Controlled edit permissions

## 📁 Project Structure

```
.opencode/
├── agent/
│   ├── dev.md                           # Primary orchestrator agent
│   ├── accessibility-expert.md
│   ├── analytics-engineer.md
│   └── ... (76 more specialized agents)
│
├── command/
│   ├── plan.md                          # Workflow commands
│   ├── implement.md
│   ├── test-unit.md                     # Testing commands
│   ├── security-audit.md                # Security & quality commands
│   ├── document.md                      # Documentation commands
│   ├── design-api.md                    # Specialized workflow commands
│   ├── commit.md                        # Git commands
│   ├── fix-lint.md                      # Utility commands
│   └── ... (26 more commands)
│
└── context/
    ├── core/
    │   ├── essential-patterns.md        # Always loaded
    │   └── project-structure.md
    ├── frontend/
    │   ├── react-patterns.md
    │   ├── component-patterns.md
    │   └── state-management.md
    ├── backend/
    │   ├── api-patterns.md
    │   └── auth-patterns.md
    ├── database/
    │   ├── schema-patterns.md
    │   └── query-patterns.md
    ├── testing/
    │   └── test-patterns.md
    ├── devops/
    │   ├── docker-patterns.md
    │   ├── kubernetes-patterns.md
    │   └── ci-cd-patterns.md
    ├── mobile/
    │   └── react-native-patterns.md
    └── security/
        └── security-patterns.md
```

## 🎯 Usage Examples

### Example 1: Full Feature Development
```bash
/plan "Add real-time notifications using WebSockets"

# Dev agent will:
# 1. Research WebSocket best practices (@web-researcher)
# 2. Analyze existing architecture (@codebase-researcher)
# 3. Design system (@backend-architect, @frontend-architect)
# 4. Review security (@security-auditor)
# 5. Present comprehensive plan

/implement "Implement WebSocket notifications"

# Dev agent will:
# 1. Implement server (@nodejs-expert)
# 2. Implement client (@react-expert)
# 3. Write tests (@unit-testing, @integration-testing)
# 4. Security review (@security-auditor)
# 5. Quality check (@code-quality)

/commit
# Generates conventional commit message and commits
```

### Example 2: Database Optimization
```bash
/research-code "slow user queries"
# Finds problematic queries

/optimize-query "SELECT * FROM users..."
# Analyzes execution plan and recommends indexes

/migrate-db "Add indexes for user queries"
# Creates migration with rollback
```

### Example 3: Security Audit
```bash
/security-audit @src/auth/
# Comprehensive security review

@security-auditor "review this authentication implementation"
# Direct specialist invocation
```

## 📚 Documentation

See `AGENT_MODEL_CONFIGURATION_SUMMARY.md` for:
- Complete agent categorization
- Model distribution details
- Temperature settings rationale
- Usage recommendations

## 🔧 Customization

### Adding Project-Specific Agents
Create new agents in `.opencode/agent/`:

```markdown
---
description: "Your custom agent description"
mode: subagent
model: openrouter/anthropic/claude-sonnet-4.5
temperature: 0.3
maxTokens: 64000
thinking:
  type: disabled
tools:
  read: true
  edit: true
  write: true
---

# Your Agent Instructions
...
```

### Adding Custom Commands
Create new commands in `.opencode/command/`:

```markdown
---
description: "Command description"
agent: dev
---

# Your Command

**Request:** $ARGUMENTS

**Your Instructions:**
1. **ANALYZE** the request
2. **IMPLEMENT** following patterns
3. **VALIDATE** the results

**Context Loaded:**
@.opencode/context/core/essential-patterns.md

Execute now.
```

### Adding Context Patterns
Create new context files in `.opencode/context/`:

```markdown
# Domain Patterns - Focus Area

## Pattern Name

**WHEN TO USE**: Clear use case

**IMPLEMENTATION**:
```code
// Clear, actionable code example
```

**RULES**:
- **ALWAYS** critical requirement
- **NEVER** forbidden action
```

## 🎉 Benefits

1. **Optimal Performance**: Each agent uses the best model for its task
2. **Cost Efficient**: Fast Sonnet for implementation, GPT-5 only for complex planning
3. **Consistent Quality**: Proper temperature tuning for deterministic results
4. **Comprehensive Coverage**: 79 specialized experts for all domains
5. **Intelligent Workflows**: 33 commands with automatic context loading
6. **Knowledge Base**: 15 context files with patterns and best practices
7. **Security First**: Built-in permission controls
8. **Easy to Extend**: Add new agents, commands, or context as needed

## 📖 Learn More

- [OpenCode Documentation](https://opencode.ai/docs)
- [Agent Configuration Guide](https://opencode.ai/docs/agents)
- [Model Configuration](https://opencode.ai/docs/models)
- [Commands Guide](https://opencode.ai/docs/commands)

---

**Built with ❤️ for intelligent software development**
