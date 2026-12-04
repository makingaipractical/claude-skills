# Claude skills

Skills for Claude Code, from [Making AI Practical](https://makingaipractical.com). Each folder is one skill.

| Skill | What it does |
|---|---|
| [discussion](discussion/SKILL.md) | Think something through with Claude before it builds anything. |
| [ask-an-outside-model](ask-an-outside-model/SKILL.md) | Hand a piece of work to an outside AI model hosted in the EU, with your own LLMBase or Melious key, and see its answer next to Claude's. |

## Install

Tell Claude, in a Claude Code session, the line for the skill you want:

> Read the discussion skill at https://github.com/makingaipractical/claude-skills/tree/main/discussion and tell me what it does. Then install it in my personal skills folder.

> Read the ask-an-outside-model skill and its script at https://github.com/makingaipractical/claude-skills/tree/main/ask-an-outside-model and tell me what it does. Then install it in my personal skills folder.

Read what it tells you before you say yes. A skill is instructions Claude follows, so only install one you have read.

By hand: copy the skill's folder into `~/.claude/skills/`, so its file sits at `~/.claude/skills/<skill>/SKILL.md`. Claude Code finds it at the start of the next session.

## Use

**discussion:** say "let's discuss", "I'm stuck" or "don't build anything yet". Leave the mode with "OK, let's make it".

**ask-an-outside-model:** say "set up ask-an-outside-model" the first time. You need your own key from LLMBase or Melious; each call is paid from your own credit, usually a fraction of a cent.

## Contact

info@makingaipractical.com
