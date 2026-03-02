# Agent Definitions

A set of specialized, composable AI agent definitions for orchestrating software development workflows. Originally designed for [GitHub Copilot's agent mode](https://docs.github.com/en/copilot/using-github-copilot/using-copilot-coding-agent), these definitions use a straightforward Markdown-with-YAML-frontmatter format that can be adapted to other agent frameworks (Claude Code, Cursor, etc.).

## Agents

| Agent | Purpose |
|---|---|
| **Orchestrator** | Coordinates the full development workflow by delegating to specialized agents |
| **Task Manager** | Manages project planning, roadmap maintenance, and task lifecycle |
| **Developer** | Implements tasks from the roadmap by writing and modifying code |
| **Tester** | Validates implementations through unit and integration tests |
| **Hygiene** | Runs lint, type-check, build, and dependency checks in a fix-until-clean loop |
| **Committer** | Prepares conventional commits with clear messages; never pushes automatically |
| **Architect** | Captures and maintains architectural knowledge via ADRs and design docs |
| **Auditor** | Performs comprehensive project audits across architecture, security, testing, and more |

## Workflow

The agents follow a strict development loop:

```
Orchestrator
  ├─ Task Manager ─── select/create task
  ├─ Developer ─────── implement
  ├─ Tester ─────────── validate
  ├─ Hygiene ────────── pre-commit checks (fix → check → repeat)
  └─ Committer ──────── stage, commit, update task
      └─ STOP ── user reviews and pushes manually
```

For planning and quality work:

```
Architect ──→ Task Manager ──→ Developer   (new features)
Auditor ────→ Task Manager ──→ Developer   (remediation)
```

## File Format

Each agent is defined in a `.agent.md` file with YAML frontmatter:

```yaml
---
name: Developer
description: Implement tasks from the roadmap by writing and modifying code
agents: []                    # sub-agents this agent can delegate to
user-invokable: true          # whether a user can invoke directly
handoffs:
  - label: Ready for Testing
    agent: tester
    prompt: The implementation is complete. Please validate this with appropriate tests.
    send: false
---

# Developer

System prompt / instructions in Markdown below the frontmatter...
```

**Key fields:**

- `name` / `description` — identity and purpose
- `agents` — list of agent names this agent can delegate to
- `user-invokable` — whether the agent can be invoked directly by the user
- `handoffs` — transitions to other agents with a label, target agent, prompt, and `send` flag

## Storage Model

All agents persist state to Markdown files — no ephemeral memory:

```
documentation/
├── tasks.md                          # master roadmap
├── tasks/{id}.md                     # individual task files
├── architecture/
│   ├── overview.md                   # high-level summary
│   ├── principles.md                 # evolving design principles
│   └── decisions/{id}-{name}.md      # ADRs
└── audit/audit-{YYYY-MM-DD}/         # timestamped audit reports
```

## Design Principles

- **Markdown as state** — all task, architecture, and audit data lives in version-controlled Markdown
- **Strict sequencing** — develop → test → hygiene → commit; no skipping steps
- **Zero-tolerance hygiene** — the hygiene agent loops until there are zero type errors, lint issues, and failing tests
- **No automatic push** — the committer stages and commits but never pushes; the user retains final control
- **Task-driven development** — every code change traces back to a task file
- **Explicit handoffs** — each agent declares when it's done and which agent should take over

## Adapting to Other Frameworks

These definitions are Copilot agent-mode files, but the core content — the system prompts, workflow rules, and storage conventions — is framework-agnostic. The Markdown body of each file (the actual instructions) transfers directly to any framework; only the frontmatter and file location need to change.

### Claude Code

Claude Code has its own agent system. The file format is similar (Markdown + YAML frontmatter) but the location, frontmatter fields, and delegation model differ:

| | Copilot | Claude Code |
|---|---|---|
| Location | `.github/agents/` | `.claude/agents/` |
| File naming | `name.agent.md` | `name.md` |
| Delegation | explicit `handoffs` array | automatic, based on `description` field |
| Tool access | implicit | explicit allowlist via `tools` field |
| Model selection | n/a | `model` field (`sonnet`, `opus`, `haiku`) |

**Frontmatter conversion** — replace Copilot fields with Claude Code equivalents:

```yaml
# Copilot                              # Claude Code
---                                     ---
name: Developer                         name: developer
description: Implement tasks...         description: Implement tasks...
agents: []                              tools: Read, Edit, Write, Glob, Grep, Bash
user-invokable: true                    model: sonnet
handoffs:                               # (no handoffs field — Claude delegates
  - label: Ready for Testing            #  automatically based on description,
    agent: tester                       #  or the user invokes agents explicitly)
    prompt: ...
    send: false
---                                     ---
```

**Key differences to be aware of:**

- **No handoff chaining.** Copilot agents declare explicit transitions (`handoffs`). Claude Code doesn't have this — it delegates to sub-agents based on the `description` field, or the user invokes them by name. Multi-step workflows (developer → tester → hygiene → committer) should either live as instructions in a single orchestrating prompt (e.g. `CLAUDE.md`) or be driven by the user invoking each agent in turn.
- **Tool allowlisting.** Claude Code agents default to no tools unless you specify them. Add a `tools` field listing what the agent needs (e.g. `tools: Read, Edit, Write, Glob, Grep, Bash`).
- **Additional fields.** Claude Code supports `maxTurns`, `memory`, `permissionMode`, `mcpServers`, `hooks`, `background`, and `isolation` — none of which have Copilot equivalents. These are optional and can be added as needed.

### Cursor

Use the system prompt content (the Markdown body, ignoring frontmatter) in `.cursorrules` or project-level agent configuration.

### Custom Agents

Parse the YAML frontmatter programmatically and use the Markdown body as the system prompt. The schema is intentionally simple to make this straightforward.

## Installation

### Copilot

Copy `.github/agents/` into the root of your repository:

```
your-repo/
└── .github/
    └── agents/
        ├── orchestrator.agent.md
        ├── task_manager.agent.md
        ├── developer.agent.md
        ├── tester.agent.md
        ├── hygiene.agent.md
        ├── committer.agent.md
        ├── architect.agent.md
        └── auditor.agent.md
```

Then invoke agents via Copilot Chat (e.g. `@orchestrator`).

### Claude Code

Convert the frontmatter (see above) and place the files in `.claude/agents/`:

```
your-repo/
└── .claude/
    └── agents/
        ├── orchestrator.md
        ├── task-manager.md
        ├── developer.md
        ├── tester.md
        ├── hygiene.md
        ├── committer.md
        ├── architect.md
        └── auditor.md
```

Agents are then available automatically — Claude will delegate based on the task, or you can invoke them explicitly.

## License

MIT
