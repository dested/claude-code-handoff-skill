# claude-code-handoff-skill

A [Claude Code](https://claude.com/claude-code) **Agent Skill** that analyzes a
codebase and writes (or refreshes) its **technical handoff documentation** — a deep,
human-readable `README` aimed at a new maintainer, plus the supporting doc set:

- a narrative, technically-dense **README handoff** (what it is, how it's built, how
  the servers/processes actually work, end-to-end flows, conventions, status),
- coordination with a terse **navigation map** (`cliffnotes.md`),
- a **run/scale/deploy runbook** when ops are non-trivial,
- focused **design notes** for cross-cutting concerns and risks (even unbuilt ones),
- an honest, prioritized **next-steps roadmap**.

It's the narrative that *teaches someone the system* — the complement to a dense
index like [claude-code-cliff-notes-skill](https://github.com/dested/claude-code-cliff-notes-skill).

## What's in here

| file | purpose |
| --- | --- |
| `SKILL.md` | The skill itself: the process (analyze first, then write), the doc set, the quality bar, and how to wire it together. |
| `readme-template.md` | The adaptable scaffold for the README handoff doc (14-section spine with guidance comments). |

## Install

**User scope** (available in every project):

```bash
git clone https://github.com/dested/claude-code-handoff-skill ~/.claude/skills/handoff
```

**Project scope** (commit it to one repo, shared with the team):

```bash
git clone https://github.com/dested/claude-code-handoff-skill .claude/skills/handoff
```

The folder name (`handoff`) is the skill name; `SKILL.md` must sit at its root (it
does). Restart Claude Code (or start a new session) so it picks up the skill.

## Use

Once installed, just ask — Claude selects it by description:

> "Write a handoff doc for this project."
> "Document this whole thing for a new maintainer."
> "Make a detailed README and a roadmap."

Or invoke it explicitly:

```
/handoff
```

## Pairs well with

- **[cliffnotes](https://github.com/dested/claude-code-cliff-notes-skill)** — the dense
  navigation map (`cliffnotes.md` / `ui.md`). Handoff is the narrative; cliffnotes is
  the index. This skill defers to it for the exhaustive file map.

## License

MIT
