DRAFT: wording not yet Julian's

# Claude skills

Skills for Claude Code, from [Making AI Practical](https://makingaipractical.com). Each folder is one skill.

| Skill | What it does |
|---|---|
| [discussion](discussion/SKILL.md) | Think something through with Claude before it builds anything. It asks, clarifies and stops at every fork instead of producing. |

## Install

Tell Claude, in a Claude Code session:

> Read the discussion skill at https://github.com/makingaipractical/claude-skills/tree/main/discussion and tell me what it does. Then install it in my personal skills folder.

Read what it tells you before you say yes. A skill is instructions Claude follows, so only install one you have read.

By hand: copy the `discussion` folder into `~/.claude/skills/`, so the file sits at `~/.claude/skills/discussion/SKILL.md`. Claude Code finds it at the start of the next session.

## Use

Say "let's discuss", "I'm stuck" or "don't build anything yet". Leave the mode with "OK, let's make it".
