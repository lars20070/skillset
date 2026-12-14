# skills

Drop-in skills for coding agents: instructions and reference material an agent loads only when the task calls for them.

A *skill* is a directory of plain Markdown holding one job's worth of expertise written down once so an agent follows a checked procedure instead of improvising. Each one is self-contained; take the ones you want and ignore the rest.

## Using a skill

Copy the whole directory — the instructions link to their siblings by relative path and break without them.

```bash
cp -r skills/myskill ~/.claude/skills/myskill
```

Agents with built-in skill support pick it up from there and choose it by matching the task against the `description` in its frontmatter, so you never name it. `~/.claude/skills/` is where Claude Code looks; substitute your agent's own directory. Any other agent takes the skill as context — point it at `skills/myskill/SKILL.md`, or paste the file in, when you start the task.
