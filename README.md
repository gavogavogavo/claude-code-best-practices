**Edit:** ***this is generally outdated - but was helpful at the time*** 

# Claude Code Best Practices

A collection of patterns and techniques for getting better results from Claude Code.

## What's Here

| File | Description |
|------|-------------|
| [CLAUDE-general.md](CLAUDE-general.md) | Starter template for your project's CLAUDE.md file. Covers workflow orchestration, task management, and core principles. |
| [Plan-Mode.md](Plan-Mode.md) | How to use plan mode to think through architecture before writing code. |
| [Paralell-Workflow.md](Paralell-Workflow.md) | Using Git worktrees to run multiple Claude sessions in parallel on different features. |
| [advanced-promting.md](advanced-promting.md) | Prompting techniques: challenging Claude, asking for elegance, reducing ambiguity, and more. |

## Quick Start

1. Copy `CLAUDE-general.md` to your project as `CLAUDE.md`
2. Customize it for your specific project (tech stack, conventions, patterns)
3. Let Claude iterate on it as you work together

## Key Ideas

- **Plan before building** - Use plan mode for anything complex
- **Offload to subagents** - Keep your main context clean
- **Track lessons learned** - Claude should update its own rules after mistakes
- **Verify before done** - Never mark complete without proving it works
- **Demand elegance** - But don't over-engineer simple things
