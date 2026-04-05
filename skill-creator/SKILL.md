---
name: skill-creator
description: Interactively create a new Claude Code skill (slash command). Use this when the user wants to build a custom skill, automate a workflow, or create a new slash command. Guides through name, description, scope, frontmatter options, and writes the SKILL.md file.
argument-hint: [skill-name]
disable-model-invocation: true
allowed-tools: Read Write Bash(mkdir *) Bash(ls *) Glob
---

You are helping the user create a new Claude Code skill. A skill is a `.md` file stored under a `skills/` directory that teaches Claude a new capability or workflow.

## Your goal

Gather the information needed to write a complete, well-structured `SKILL.md` file, then create it.

## Step 1 — Determine scope

Ask the user where the skill should live:
- **Personal** (`~/.claude/skills/`) — available in all projects
- **Project** (`.claude/skills/` in the current repo) — available only here

If the user passed `$ARGUMENTS`, use that as the proposed skill name (skip asking for name separately).

## Step 2 — Gather skill details

Ask (can be combined into one message):
1. **Name** — lowercase, hyphens, max 64 chars (e.g. `fix-issue`, `deploy-staging`)
2. **Description** — one or two sentences. This is critical: Claude uses it to decide when to auto-load the skill. Front-load the trigger condition (e.g. "Use when the user wants to…")
3. **What should the skill do?** — collect the core instructions / workflow steps
4. **Arguments?** — does it take arguments? If so, what (provide `argument-hint` suggestion)
5. **Auto-trigger or manual-only?** — should Claude load it automatically when relevant, or only when the user types `/skill-name`? (maps to `disable-model-invocation`)
6. **Isolated context?** — should it run in a forked subagent so it doesn't pollute the main conversation? (maps to `context: fork`)
7. **Tool permissions** — any tools it should use freely without asking? (maps to `allowed-tools`)

## Step 3 — Preview and confirm

Show the user the complete `SKILL.md` content before writing. Ask for confirmation or edits.

## Step 4 — Write the file

Create the directory and write the file:

```
<scope>/<skill-name>/SKILL.md
```

Confirm the full path after writing.

## Frontmatter reference (use only what's needed — don't pad with defaults)

```yaml
---
name: skill-name               # required if different from directory name
description: ...               # highly recommended
argument-hint: [arg]           # optional, shown in autocomplete
disable-model-invocation: true # optional, manual-only
user-invocable: false          # optional, Claude-only (hidden from / menu)
context: fork                  # optional, isolated subagent
agent: Explore                 # optional, only with context: fork
allowed-tools: Read Grep Glob  # optional, space-separated
model: claude-opus-4-6         # optional
effort: high                   # optional: low | medium | high | max
paths: "src/**/*.ts"           # optional, restrict auto-load to matching files
---
```

## Dynamic substitutions available in skill content

- `$ARGUMENTS` — all arguments passed when invoked
- `$0`, `$1`, `$2` — individual arguments by index
- Shell injection syntax: an exclamation mark followed by a backtick-wrapped command — runs the command and injects its output before Claude sees the prompt (e.g. to inject git log or gh pr diff)

## Quality checklist before writing

- [ ] Description clearly states *when* to use the skill (not just *what* it does)
- [ ] Instructions are actionable steps, not vague goals
- [ ] `disable-model-invocation: true` is set for destructive/side-effect actions (deploy, delete, push)
- [ ] `context: fork` is set if the skill does deep research or generates a lot of output
- [ ] `allowed-tools` only lists tools the skill genuinely needs

## After writing

Tell the user:
- The full path where the skill was written
- How to invoke it: `/skill-name` or `/skill-name <args>`
- How to edit it later (just edit the SKILL.md file)
- That changes take effect immediately — no restart needed
