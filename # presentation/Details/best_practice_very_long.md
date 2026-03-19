# GitHub Copilot Best Practices

A practical guide to getting the most out of Copilot — from your first instruction file to a fully controlled agent workflow.

## 1. Start with instructions — they're the highest-value, lowest-effort control

Your first action in any repo should be creating `.github/copilot-instructions.md`. This single file shapes every Copilot interaction — chat, agent mode, code review — across your entire team.

**Keep it short.** 15–30 lines is the sweet spot. Long instruction files dilute the important rules. If it's longer than a page, split it into scoped `.instructions.md` files.

**Be specific.** "Write clean code" does nothing. "Use constructor injection, never field injection with @Autowired" changes behavior immediately. Every rule should be testable — ask the agent to violate it and see if it complies.

**Include build and test commands.** The coding agent needs to know how to verify its own work:

```markdown
## Build & test
- Build: `mvn clean package -DskipTests`
- Test: `mvn test`
- Lint: `mvn spotless:check`
- Run locally: `mvn spring-boot:run -Dspring-boot.run.profiles=local`
```

**Reference key files.** Point Copilot to the patterns you want it to follow:

```markdown
## Key patterns
- Error handling: see `src/main/java/com/demo/exception/GlobalExceptionHandler.java`
- API responses: always use the wrapper in `com.demo.dto.ApiResponse<T>`
- See our architecture decisions in [ADR docs](docs/adr/)
```

**Don't duplicate what scoped files handle.** Put global rules (stack, naming, testing framework) in `copilot-instructions.md`. Put layer-specific rules (API conventions, service patterns, test structure) in scoped `.instructions.md` files with `applyTo` globs.


## 2. Scope your instructions to avoid noise

Copilot merges all applicable instructions. If every rule is global, the agent gets a wall of text regardless of what it's working on. Scoped instructions keep the context relevant.

Good scoping pattern:

```
.github/
  copilot-instructions.md                    → stack, naming, build commands
  instructions/
    api.instructions.md        applyTo: "src/**/controller/**"
    service.instructions.md    applyTo: "src/**/service/**"
    tests.instructions.md      applyTo: "**/*Test.java"
    frontend.instructions.md   applyTo: "src/main/resources/static/**"
```

Each file stays short and focused. The agent only sees what's relevant to the file it's editing.


## 3. Write good prompts — treat them like specs, not wishes

When using Copilot Chat or agent mode, the quality of your prompt determines the quality of the output.

**Bad prompt:**
> "Add a search feature"

**Good prompt:**
> "Add a GET /api/v1/recipes/search endpoint that accepts a `q` query parameter, searches in title and description fields using case-insensitive LIKE, returns paginated results using the same format as the list endpoint, and returns an empty list (not 404) when nothing matches."

**Use Plan mode for complex tasks.** The agent analyzes your request, asks clarifying questions, and builds a plan before writing code. Review and correct the plan before the agent starts — this prevents wasted effort.

**Break large tasks into smaller ones.** Don't ask "build the entire user authentication system." Instead: "Create the User entity and repository", then "Add the login endpoint", then "Add JWT token generation", then "Write tests for the auth flow."


## 4. Create prompt files for repeating workflows

If you type the same kind of prompt more than twice, save it as a `.prompt.md` file:

```markdown
---
mode: agent
description: "Create a new REST endpoint following our conventions"
---

Read the project conventions from #file:.github/copilot-instructions.md
Read the API patterns from #file:.github/instructions/api.instructions.md

Create a new endpoint based on the description I provide.
Follow the existing patterns in src/main/java/com/demo/controller/.
Include: DTO records, service interface + impl, controller, and a test.
Run `mvn test` after implementation to verify.
```

Now any team member types `/new-endpoint` and gets the same structured workflow.


## 5. Use custom agents for specialized roles

Don't ask one general-purpose assistant to do everything. Create focused agents with clear boundaries:

- **@test-agent** — writes tests, never touches source code
- **@security-agent** — reviews for vulnerabilities, never edits files
- **@docs-agent** — maintains documentation, never modifies code
- **@refactor-agent** — simplifies code, always runs tests after changes

The power is in the constraints. An agent that can do everything will eventually do something you didn't want. An agent with explicit tool restrictions and behavioral boundaries stays in its lane.

**Set the model per agent.** Use a powerful model for planning and architecture, a faster one for routine tasks:

```yaml
# planner — needs deep reasoning
model: claude-opus-4.6

# test-agent — routine generation
model: claude-sonnet-4.6
```


## 6. Protect what matters with hooks

Instructions are advice — the agent usually follows them but can drift. Hooks are enforcement — deterministic shell commands that fire regardless.

**Start with two hooks:**

1. A `preToolUse` hook that blocks edits to protected files (migrations, config, CI/CD)
2. A `postToolUse` hook that auto-formats every file the agent edits

Add more only when you find gaps that instructions can't cover. Don't over-engineer — hooks add complexity.


## 7. Use skills for complex, repeatable procedures

If a task involves multiple steps, templates, scripts, and examples, package it as a skill rather than cramming it into an instruction file.

Good candidates for skills:
- Creating database migrations (naming conventions + templates + validation script)
- Scaffolding new microservices (boilerplate + config + test setup)
- Debugging CI failures (log analysis steps + common fixes)
- Deploying to a specific environment (checklists + scripts)

Skills load progressively — Copilot only loads them when relevant, so they don't bloat the context window.


## 8. Set up the coding agent's environment

For the autonomous coding agent running on GitHub.com, configure `copilot-setup-steps.yml` to pre-install dependencies. Without it, the agent wastes time discovering and installing tools through trial and error.

```yaml
name: "Copilot Setup Steps"
on:
  workflow_dispatch:
  push:
    paths:
      - .github/workflows/copilot-setup-steps.yml

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
      - run: mvn dependency:go-offline -q
```

This ensures the agent has Java 21 and all Maven dependencies cached before it starts coding.


## 9. Review everything — trust but verify

Copilot is powerful but not infallible. Always:

- **Review PRs from the coding agent** before merging. The agent creates draft PRs for a reason.
- **Run tests.** If the agent says tests pass, verify it. Check the CI logs.
- **Check the audit trail.** If you have a postToolUse logging hook, review what the agent did — especially for unfamiliar repos.
- **Don't accept code you don't understand.** Ask Copilot Chat to explain it if needed.

Branch protections, required reviews, and CI checks apply to agent PRs just like human PRs. Don't lower the bar because the code came from an AI.


## 10. Improve continuously — the feedback loop

Every correction you make should become permanent:

| What happened | What to do |
|---|---|
| Agent uses wrong pattern | Add the correct pattern to instructions |
| Agent edits a file it shouldn't | Add a preToolUse hook to block it |
| Agent forgets a project convention | Let Copilot Memory capture it, or add it to AGENTS.md |
| Agent produces unformatted code | Add a postToolUse formatter hook |
| Agent generates insecure code | Create a @security-agent with review-only permissions |
| Same multi-step prompt every time | Save it as a .prompt.md file |
| Complex procedure repeated often | Package it as a skill with templates and scripts |

The system gets better because the files around the model improve, not the model itself. Treat your instruction files, hooks, and skills as living infrastructure — version-controlled, reviewed in PRs, and iterated over time.


## 11. Know what works where

Not every feature works in every environment. Plan accordingly:

| Feature | VS Code | JetBrains | GitHub.com | CLI |
|---|---|---|---|---|
| copilot-instructions.md | Yes | Yes | Yes | Yes |
| Scoped .instructions.md | Yes | Yes | Yes | Yes |
| AGENTS.md | Yes | Yes | Yes | Yes |
| Custom agents (.agent.md) | Yes | Yes | Yes | Yes |
| Agent Skills (SKILL.md) | Yes | Preview | Yes | Yes |
| Prompt files (.prompt.md) | Yes | Yes | No | No |
| Hooks | Preview | Preview | Yes | Yes |
| Copilot Memory | Yes | Via GitHub | Yes | Yes |
| Model in agent frontmatter | Yes | Yes | N/A | Not yet |

If your team uses JetBrains, rely on repo-level files (instructions, agents, AGENTS.md) as your foundation — they work everywhere. Add IDE-specific features (prompt files, hooks) as the support matures.


## 12. Don't overcomplicate it

The single biggest mistake is trying to adopt everything at once. Start here:

**Week 1:** Create `copilot-instructions.md` with your stack, naming conventions, and build commands. That alone will improve every interaction.

**Week 2:** Add 2-3 scoped `.instructions.md` files for your main code layers.

**Week 3:** Add one custom agent for your most common specialized task (usually testing).

**Week 4:** Add two hooks — one to protect sensitive files, one to auto-format.

**After that:** Add prompt files, skills, and Spec Kit as you find needs for them. Let the gaps guide you, not a checklist.


## Sources

- [Best practices for using GitHub Copilot — GitHub Docs](https://docs.github.com/en/copilot/get-started/best-practices)
- [Best practices for using Copilot to work on tasks — GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/best-practices-for-using-copilot-to-work-on-tasks)
- [Best practices for GitHub Copilot CLI — GitHub Docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices)
- [How to maximize Copilot's agentic capabilities — GitHub Blog](https://github.blog/ai-and-ml/github-copilot/how-to-maximize-github-copilots-agentic-capabilities/)
- [Adding custom instructions — GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)
- [About agent skills — GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [About hooks — GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-hooks)
- [Building an agentic memory system — GitHub Blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- [Awesome Copilot community collection](https://github.com/github/awesome-copilot)