# Spec-Driven Development with Spec Kit

## What is it?

Spec Kit is GitHub's open-source toolkit that adds structure to AI-assisted coding. Instead of prompting and hoping, you go through phases where each step produces a document that the next step consumes. You review at every checkpoint. The agent does the writing.

It's not an AI agent — it's a workflow layer that sits on top of agents. It works with Copilot, Claude Code, Gemini CLI, Cursor, and 15+ others.


## Why use it?

- "Add a search feature" → agent guesses wrong, you spend time fixing
- Spec-driven: you define what to build → agent writes the spec → you approve → agent plans → you approve → agent codes from a contract

The spec becomes the source of truth. Code is the output, not the starting point.


## The 5 phases

### 1. Constitution (`/speckit.constitution`)
- Set once per project
- Non-negotiable rules: coding standards, testing requirements, tech constraints
- Every other command references this file
- Lives in `.specify/memory/constitution.md`

### 2. Specify (`/speckit.specify`)
- You describe WHAT you want — features, user stories, acceptance criteria
- No tech stack, no implementation details
- Agent generates a full `spec.md`
- **You review and correct before moving on**

### 3. Plan (`/speckit.plan`)
- You provide HOW — tech stack, architecture, constraints
- Agent reads the spec and produces `plan.md` with design decisions, data models, contracts
- **You review and correct before moving on**

### 4. Tasks (`/speckit.tasks`)
- Agent breaks the plan into ordered, testable steps in `tasks.md`
- Each task is scoped for a single agent session
- **You review and correct before moving on**

### 5. Implement (`/speckit.implement`)
- Agent executes tasks one by one
- Builds code against the spec and plan
- Creates a PR for your final review


## What gets generated

```
your-repo/
  .specify/
    memory/
      constitution.md          ← project principles (set once)
    templates/                 ← spec, plan, tasks templates
    scripts/                   ← helper scripts
  .github/
    prompts/
      specify.prompt.md        ← /specify slash command
      plan.prompt.md           ← /plan slash command
      tasks.prompt.md          ← /tasks slash command
  specs/
    001-health-check/          ← feature 1 artifacts
      spec.md                  ← requirements + acceptance criteria
      plan.md                  ← architecture + design
      research.md              ← research findings
      data-model.md            ← data design
      tasks.md                 ← ordered implementation steps
      contracts/               ← API contracts
    002-search/                ← feature 2 artifacts
      ...
```


## How to set it up

```bash
# New project
uvx --from git+https://github.com/github/spec-kit.git specify init my-project

# Existing repo
specify init . --ai copilot

# Other agents
specify init . --ai claude
specify init . --ai gemini
```


## How corrections flow

- You correct the spec → the plan reads the corrected spec
- You correct the plan → the tasks read the corrected plan
- You correct a task → the implementation follows the corrected task
- One fix at the top cascades through everything downstream

This is the practical version of "feedback loops" — your correction doesn't get lost, it becomes the new source of truth.


## When to use it

- Features that need to be right the first time
- Work that involves multiple files or modules
- Tasks you'll hand off to the coding agent to run autonomously
- Team projects where multiple people need to agree on approach

## When it's overkill

- Quick bug fixes
- One-line changes
- Exploratory prototyping where you want speed over structure


## Sources

- [Spec Kit repository](https://github.com/github/spec-kit)
- [Spec-driven development announcement — GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [Spec-driven development methodology](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [Microsoft Developer Blog — Diving into Spec Kit](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)
