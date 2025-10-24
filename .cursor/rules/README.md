# Cursor Rules for Agents From Scratch

This directory contains Cursor rules that help the AI assistant understand the structure, patterns, and conventions used in this repository.

## Rule Files

### Always Applied Rules

These rules are automatically applied to every request:

#### 📋 [project-architecture.mdc](project-architecture.mdc)

**Purpose**: Understanding the overall project structure and organization

**Covers**:

-   Progressive complexity pattern (5 agent implementations)
-   Directory structure and key files
-   Module organization (tools, schemas, prompts, utils)
-   Environment setup requirements
-   Import patterns and dependencies

**When to reference**: Understanding where code lives, how implementations progress, project layout

---

#### 🔄 [langgraph-patterns.mdc](langgraph-patterns.mdc)

**Purpose**: LangGraph-specific patterns and best practices

**Covers**:

-   State management (MessagesState, TypedDict patterns)
-   Node patterns (router, agent, tool execution)
-   Edge patterns (conditional routing)
-   Graph construction and compilation
-   Human-in-the-loop (HITL) patterns
-   Memory patterns with LangGraph Store
-   Configuration and invocation patterns

**When to reference**: Building or modifying LangGraph agents, understanding control flow

---

### File-Specific Rules

These rules are automatically applied when working with specific file types:

#### 🐍 [code-style.mdc](code-style.mdc)

**Applies to**: `*.py` files

**Covers**:

-   Ruff linting configuration
-   Google-style docstrings
-   Import organization (stdlib → third-party → local)
-   Type annotations
-   Pydantic models
-   Naming conventions
-   LangGraph node/routing function patterns
-   Tool implementation patterns
-   Error handling
-   Prompt construction

**When to reference**: Writing or modifying Python code, ensuring code quality

---

#### 🧪 [testing-conventions.mdc](testing-conventions.mdc)

**Applies to**: `tests/*.py`, `**/test_*.py`

**Covers**:

-   Test structure and organization
-   Running tests (agents, notebooks)
-   Test data and email datasets
-   Testing tool usage and classification
-   LangSmith integration for evaluation
-   Pytest fixtures
-   Dataset-based evaluation
-   Testing HITL and memory features
-   Test isolation patterns

**When to reference**: Writing tests, debugging test failures, running evaluations

---

#### 🛠️ [tool-development.mdc](tool-development.mdc)

**Applies to**: `src/email_assistant/tools/**/*.py`

**Covers**:

-   Tool directory structure (default vs gmail)
-   Tool definition with `@tool` decorator
-   Docstring requirements for tools
-   Tool registration patterns
-   Mock tools for development
-   Production Gmail tools
-   Tool prompt templates
-   Special tools (Done, Question)
-   Interface consistency between mock/production
-   Tool testing and error handling

**When to reference**: Creating new tools, modifying existing tools, Gmail integration

---

#### 🤖 [agent-implementations.mdc](agent-implementations.mdc)

**Applies to**: `src/email_assistant/email_assistant*.py`

**Covers**:

-   File naming conventions
-   Standard file structure
-   Two-stage architecture (triage → agent)
-   Feature-specific patterns (basic, HITL, memory, Gmail)
-   Prompt selection
-   State management
-   Tool node implementation
-   Routing logic
-   Graph visualization
-   Testing implementations
-   Common patterns and anti-patterns
-   Migration between versions

**When to reference**: Building new agent implementations, adding features to existing agents

---

#### 📓 [notebooks.mdc](notebooks.mdc)

**Applies to**: `notebooks/*.ipynb`

**Covers**:

-   Notebook structure (overview → setup → implementation → testing → summary)
-   Organization of 5 primary notebooks
-   Development practices (imports, environment setup, explanations)
-   Visualization techniques
-   Example execution
-   Image and diagram usage
-   LangGraph Studio integration
-   Markdown formatting
-   Best practices for educational notebooks
-   Connection to source code

**When to reference**: Creating or modifying notebooks, understanding notebook organization

---

## How Rules Are Applied

### Automatic Application

1. **Always Applied**: `project-architecture.mdc` and `langgraph-patterns.mdc` are applied to every request
2. **Glob-Based**: Rules with `globs` are applied when working with matching file patterns
3. **Description-Based**: Rules with descriptions can be fetched when relevant to the task

### Manual Application

You can manually reference any rule by mentioning it or the concepts it covers in your request.

## Creating New Rules

To create additional rules:

```markdown
---
alwaysApply: true  # OR
globs: *.ext       # OR
description: "Description for semantic matching"
---

# Rule Title

Content goes here...
```

See the [Cursor Rules Instructions](../README.md) for full documentation.

## Rule Maintenance

When updating the codebase:

1. **New features**: Update relevant rules (e.g., new tool → update `tool-development.mdc`)
2. **New patterns**: Add to `langgraph-patterns.mdc` or `agent-implementations.mdc`
3. **Structure changes**: Update `project-architecture.mdc`
4. **New conventions**: Update `code-style.mdc` or `testing-conventions.mdc`

## Quick Reference

| Task                            | Primary Rules                                         |
| ------------------------------- | ----------------------------------------------------- |
| Understanding project structure | `project-architecture.mdc`                            |
| Building an agent               | `langgraph-patterns.mdc`, `agent-implementations.mdc` |
| Creating tools                  | `tool-development.mdc`, `code-style.mdc`              |
| Writing tests                   | `testing-conventions.mdc`                             |
| Working with notebooks          | `notebooks.mdc`                                       |
| Code quality                    | `code-style.mdc`                                      |
| LangGraph patterns              | `langgraph-patterns.mdc`                              |

## Benefits

These rules help the AI assistant:

✅ Navigate the codebase effectively  
✅ Understand LangGraph patterns and best practices  
✅ Write code that follows project conventions  
✅ Create tests that match existing patterns  
✅ Build agents with proper progressive complexity  
✅ Maintain consistency across implementations  
✅ Reference the right files and patterns  
✅ Understand the educational structure of the repository

## Questions?

If rules need updates or clarification, modify the relevant `.mdc` file following the Cursor Rules format.
