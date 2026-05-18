---
name: interactive-setup-tutorial
description: Use when a user wants to learn how to set up or improve their Claude environment using Superpowers - covers file structure, skills, MCPs, memory, MD files, agents, sub-agents, and the co-work workflow
---

# Interactive Setup Tutorial

Walk the user through building out a complete Claude environment with Superpowers, step by step. This is a dialogue — ask one question at a time, confirm understanding before moving on, and tailor advice to what the user already has set up.

## How to Run This Tutorial

**Announce:** "I'm running the interactive-setup-tutorial to guide you through your Claude setup."

**Pace:** One topic per exchange. Don't dump everything at once.

**Adapt:** At each section, ask what the user already has before teaching it. Skip what they've mastered. Go deep on what's unclear.

**Goal:** By the end, the user has a working, layered Claude setup and understands when each piece fires.

---

## Tutorial Flow

Work through each module in order. Each module has an **Orientation check**, **Core teaching**, and **Hands-on checkpoint**.

---

### MODULE 1 — The File Structure

**Orientation check (ask first):**
> "Do you have a `CLAUDE.md` in your project root yet? And do you know what it does?"

**Teach:**

Claude reads instruction files at session start, in priority order:

```
~/.claude/CLAUDE.md          ← global: always loaded
<project-root>/CLAUDE.md     ← project: loaded for this repo
<subdir>/CLAUDE.md           ← local: loaded when working in that folder
```

`CLAUDE.md` is your persistent memory. Anything Claude should always know about your project, preferences, or constraints lives here. It overrides defaults.

Multi-agent platforms also read:
- `AGENTS.md` — same role as `CLAUDE.md` but for OpenAI Codex / multi-agent runners
- `GEMINI.md` — same role for Gemini CLI

**Rule of thumb:**
- Project conventions, toolchain, test commands → `CLAUDE.md`
- Team agreements, style guides → `CLAUDE.md`
- Things that change how Claude behaves globally → `~/.claude/CLAUDE.md`

**Checkpoint:**
> "Want to open your `CLAUDE.md` right now and add the most important thing Claude always forgets about your project? I'll help you write it."

---

### MODULE 2 — Skills

**Orientation check:**
> "Have you seen skills auto-trigger in your sessions? For example, has Claude ever stepped back before writing code and asked you what you're really trying to build?"

**Teach:**

Skills are reusable instruction files that shape Claude's behavior at key moments. They live in:

```
~/.claude/skills/           ← personal skills (just for you)
<plugin>/skills/            ← plugin skills (like Superpowers)
```

Each skill has a `SKILL.md` with a YAML frontmatter `description` field — that's how Claude decides when to load it.

**The core Superpowers skills and when they fire:**

| Skill | When it fires |
|---|---|
| `brainstorming` | Before any creative work — explores intent before code |
| `writing-plans` | After design is approved — creates an implementation plan |
| `subagent-driven-development` | Executing a plan with independent tasks |
| `dispatching-parallel-agents` | 2+ independent problems at the same time |
| `test-driven-development` | Any implementation task — enforces red/green TDD |
| `systematic-debugging` | When something is broken and root cause is unclear |
| `verification-before-completion` | Before marking any task done |
| `finishing-a-development-branch` | After implementation, before merge/PR |
| `requesting-code-review` | Triggering a structured code review |
| `writing-skills` | When creating or editing a skill |

**Key insight:** Skills are NOT just documentation. They override default behavior. The `brainstorming` skill prevents Claude from jumping straight to code. The `test-driven-development` skill enforces TDD even under pressure.

**Checkpoint:**
> "Which of those skills sounds most useful for how you work right now? Want me to walk through how it actually shapes a real session?"

---

### MODULE 3 — MCPs (Model Context Protocol servers)

**Orientation check:**
> "Are you using any MCPs right now? Things like GitHub, Slack, filesystem access, databases, or custom tools?"

**Teach:**

MCPs give Claude tools that extend beyond the built-in file/bash toolset. They're configured in `~/.claude/settings.json` (global) or `.claude/settings.json` (project).

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "..." }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/your/path"]
    }
  }
}
```

**When to add an MCP:**
- You keep asking Claude to do something it can't reach natively (GitHub PRs, Slack, databases)
- You want Claude to read/write files outside the project (filesystem MCP)
- You have internal APIs or tools Claude should be able to call

**Checkpoint:**
> "What's one thing you wish Claude could do in your sessions that it currently can't reach? There may already be an MCP for it."

---

### MODULE 4 — Memory

**Orientation check:**
> "When you start a new Claude session, does it remember your preferences, project context, or past decisions? Or do you re-explain everything each time?"

**Teach:**

Claude has no persistent memory across sessions by default. Your tools for memory are:

**1. `CLAUDE.md` — your always-on context**
Put things here that Claude must always know:
- What the project does (1-2 sentences)
- Toolchain and commands (`npm test`, `cargo build`, etc.)
- Code style preferences
- Things Claude keeps getting wrong

**2. Spec docs — design decisions**
After brainstorming, the design doc lives in `docs/superpowers/specs/`. It's a record of what you decided and why. Reference it in future sessions.

**3. Session memory via conversation**
Within a session, Claude holds the full conversation. You can say "remember we decided X" and it holds for that session.

**4. `/memory` (if enabled)**
Claude Code has a `/memory` command that can add to your `~/.claude/CLAUDE.md` on the fly during a session.

**Practical pattern:**
At the end of a good session, ask:
> "What should we add to CLAUDE.md so the next session starts with this context?"

**Checkpoint:**
> "Let's look at your current `CLAUDE.md` together. What's missing that you have to re-explain every session?"

---

### MODULE 5 — Agents and Sub-Agents

**Orientation check:**
> "Have you ever seen Claude launch a sub-agent to handle a task in parallel? Or dispatch multiple agents at once?"

**Teach:**

In Superpowers, Claude acts as an **orchestrator** — it dispatches focused sub-agents to do implementation work, then reviews their output. You stay at the steering level.

**Why sub-agents:**
- Fresh context per task (no confusion from accumulated session history)
- Parallel execution (3 independent tasks → 3 agents at once)
- Spec compliance and code quality review on every task
- You don't lose your orchestration context

**The dispatching pattern:**

```
You (orchestrator)
├── Implementer subagent   → writes code, runs tests, commits
├── Spec reviewer subagent → confirms output matches spec
└── Code quality reviewer  → checks quality, patterns, hygiene
```

This is the `subagent-driven-development` skill. It runs the whole loop automatically.

**Dispatching parallel agents** (`dispatching-parallel-agents` skill):

When you have 2+ truly independent problems (different test files, different subsystems), Claude dispatches one agent per problem and runs them concurrently. Each gets:
- Specific scope (one file or subsystem)
- Clear goal
- Constraints (don't touch other code)
- Expected output format

**Checkpoint:**
> "Think about the last time you had 3+ things that needed fixing. Were they independent? That's the parallel agents sweet spot."

---

### MODULE 6 — The Co-Work Workflow (Putting It All Together)

**Orientation check:**
> "Have you ever run a full brainstorm → plan → implementation cycle with Claude? Or does each session feel like starting from scratch?"

**Teach:**

The complete Superpowers workflow is a pipeline. Each skill hands off to the next:

```
1. BRAINSTORMING
   Claude explores intent, asks clarifying questions one at a time,
   proposes 2-3 approaches, presents a design in sections,
   writes a spec doc.
                    ↓
2. WRITING PLANS
   Converts the spec into a step-by-step implementation plan
   detailed enough for a junior engineer with no context.
   Uses TDD. Includes testing strategy.
                    ↓
3. SUBAGENT-DRIVEN DEVELOPMENT
   Dispatches one implementer subagent per task.
   Spec reviewer confirms output matches spec.
   Code quality reviewer approves before moving on.
   Runs continuously until all tasks complete.
                    ↓
4. FINISHING THE BRANCH
   Verifies tests pass. Presents merge/PR/cleanup options.
   Cleans up worktrees. Closes the loop.
```

**Your role in co-work:**
- You answer clarifying questions during brainstorming (one at a time)
- You approve the spec before implementation starts
- You approve the plan before agents launch
- You stay at the steering wheel — the agents do the driving

**When to invoke each stage manually:**
- Starting something new → say "let's brainstorm X" → `brainstorming` fires
- Plan already exists → say "execute the plan" → `subagent-driven-development` fires
- Something is broken → say "debug this" → `systematic-debugging` fires
- Branch ready → say "finish this branch" → `finishing-a-development-branch` fires

**Checkpoint:**
> "Want to try a mini-run right now? Pick something small you want to build or fix, and say 'let's brainstorm [it]'. I'll walk you through how the pipeline actually feels."

---

### MODULE 7 — Git Worktrees (Bonus: Parallel Sessions)

**Orientation check:**
> "Do you ever run multiple Claude sessions on the same repo simultaneously?"

**Teach:**

The `using-git-worktrees` skill enables parallel development without branch conflicts. Each agent works in its own worktree — an isolated checkout of the repo on a separate branch. Changes don't collide. You can review each worktree's output independently.

When `subagent-driven-development` runs, it checks for a worktree first. If you want full isolation, the `using-git-worktrees` skill handles setup automatically.

**Checkpoint:**
> "If you want I can walk you through setting up a worktree for your current work."

---

## Tutorial Completion

Once all modules are covered:

1. **Summarize what was set up** — list what's now in place (`CLAUDE.md`, skills installed, MCPs configured, etc.)
2. **Identify the one most impactful next step** — usually either: fill in `CLAUDE.md` properly, or run a full brainstorm-to-implementation cycle on something real
3. **Offer to write a personal setup skill** — if the user has project-specific patterns they want codified, offer to help create a `~/.claude/skills/` skill for them

> "You're set up. The fastest way to see this in action is to pick a real feature and say 'let's brainstorm [it]'. The whole pipeline will kick in automatically."

---

## Quick Reference

| What you want | What to say / do |
|---|---|
| Claude to understand your project | Fill in `CLAUDE.md` |
| Prevent jumping straight to code | Superpowers `brainstorming` skill auto-triggers |
| Run TDD automatically | Superpowers `test-driven-development` auto-triggers in subagents |
| Execute a plan hands-free | "Execute the plan" → `subagent-driven-development` |
| Fix multiple independent things fast | "Fix these" → `dispatching-parallel-agents` |
| Give Claude a new tool | Add an MCP to `.claude/settings.json` |
| Save a decision for future sessions | Add to `CLAUDE.md` or commit a spec doc |
| Create a reusable behavior pattern | Write a skill in `~/.claude/skills/` |
| Close out a branch properly | "Finish this branch" → `finishing-a-development-branch` |
