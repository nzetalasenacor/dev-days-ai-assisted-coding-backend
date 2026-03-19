# GitHub Copilot Best Practices

## 1. Start with copilot-instructions.md

- Create `.github/copilot-instructions.md` as your first action in any repo
- Keep it 15–30 lines — long files dilute important rules
- Be specific: "use constructor injection" works, "write clean code" doesn't
- Include build, test, and lint commands so the agent can verify its own work
- Reference key files the agent should follow as patterns
- Test your rules: ask the agent to violate one — if it complies, rewrite the rule


## 2. Scope instructions to reduce noise

- Put global rules in `copilot-instructions.md`
- Put layer-specific rules in `.github/instructions/*.instructions.md` with `applyTo` globs
- Each scoped file should be short and focused on one concern
- The agent only loads scoped files when working on matching files — less noise, better results


## 3. Write prompts like specs, not wishes

- Be specific: include endpoints, field names, status codes, validation rules
- Use Plan mode for complex tasks — review the plan before the agent codes
- Break large tasks into small, focused requests
- One task per prompt keeps the agent focused


## 4. Save repeating prompts as prompt files

- Store in `.github/prompts/*.prompt.md`
- They appear as `/slash-commands` in Copilot Chat
- Reference context files with `#file:path/to/file.md`
- The whole team shares the same prompts through version control


## 5. Create focused agents with clear boundaries

- One agent per role: @test-agent, @security-agent, @docs-agent
- Be explicit about what the agent CANNOT do — boundaries matter more than capabilities
- Restrict tools: a reviewer doesn't need `edit_file`
- Set the `model` property per agent — powerful models for planning, fast ones for routine tasks


## 6. Use skills for complex repeatable procedures

- Package multi-step workflows as folders in `.github/skills/`
- Include templates, scripts, and examples alongside the SKILL.md
- Skills load progressively — they don't bloat the context window
- Good candidates: migrations, scaffolding, CI debugging, deployment checklists


## 7. Protect what matters with hooks

- Start with just two hooks: block protected files (preToolUse) + auto-format after edits (postToolUse)
- Instructions are advice, hooks are enforcement — use hooks when drift is dangerous
- Add audit logging (postToolUse) if compliance matters
- Don't over-engineer — add hooks only when instructions fail


## 8. Set up the coding agent environment

- Create `copilot-setup-steps.yml` to pre-install dependencies
- Without it, the agent wastes time discovering tools through trial and error
- Include language runtime, package manager cache, and any system dependencies


## 9. Review everything

- The coding agent creates draft PRs — always review before merging
- Verify tests actually pass in CI, don't just trust the agent's claim
- Branch protections and required reviews apply to agent PRs like human PRs
- Don't accept code you don't understand — ask Copilot to explain it


## 10. Improve continuously

- Agent uses wrong pattern → update instructions
- Agent edits a protected file → add a preToolUse hook
- Agent repeats the same mistake → let Memory capture the convention, or add it to AGENTS.md
- Same prompt typed every time → save as a .prompt.md
- Complex procedure done often → package as a skill


## 11. Don't overcomplicate it

- Week 1: create `copilot-instructions.md`
- Week 2: add scoped `.instructions.md` files
- Week 3: add one custom agent for your most common task
- Week 4: add two hooks — protect files + auto-format
- After that: add prompt files, skills, and Spec Kit as gaps emerge
- Let the gaps guide you, not a checklist


## Sources

- [Best practices — GitHub Docs](https://docs.github.com/en/copilot/get-started/best-practices)
- [Best practices for tasks — GitHub Docs](https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/best-practices-for-using-copilot-to-work-on-tasks)
- [CLI best practices — GitHub Docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices)
- [Maximize agentic capabilities — GitHub Blog](https://github.blog/ai-and-ml/github-copilot/how-to-maximize-github-copilots-agentic-capabilities/)
- [Custom instructions — GitHub Docs](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)
- [Agent skills — GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Hooks — GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-hooks)
- [Copilot Memory — GitHub Blog](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- [Awesome Copilot](https://github.com/github/awesome-copilot)
