# skill set

Each skill gives a coding agent instructions for a specific task. The instructions
in `SKILL.md` may link to other files, so copy the whole skill directory.

## Using a skill

For example, to install `debug-third-party` in Claude Code, run

```bash
mkdir -p ~/.claude/skills
cp -r skills/debug-third-party ~/.claude/skills/
```

For other agents, use their skills directory. Agents with skill support can
choose a skill by matching its description to your task.

If your agent doesn't support skills, point it to the skill's `SKILL.md` file
or paste the contents into your prompt.
