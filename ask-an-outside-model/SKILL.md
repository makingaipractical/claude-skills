---
name: ask-an-outside-model
description: "Hands a piece of work to an outside AI model hosted in the EU (DeepSeek, Kimi, GLM, Qwen, gpt-oss, Mistral), through the person's own LLMBase or Melious key, and shows its answer next to Claude's. Use when the person asks for an outside or another model's take, a second opinion, a different voice or style, names one of these models, or asks which of them to use."
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/ask-model" *)
---

# Ask an Outside Model

You stay in charge. This skill lets you pass a piece of work to another model and bring its
answer back, so I can see how a different model writes or thinks about it.

## The first time

When I first use this skill, or ask you to set it up, run
`python3 "${CLAUDE_SKILL_DIR}/scripts/ask-model" check`. If no key is set up yet, read
`${CLAUDE_SKILL_DIR}/README.md` and help me through what is missing, one step at a time: which
provider suits me, the account, the credit, then the key (part "The key" below). Answer my
questions from it in your own words; don't paste the file.

Then ask me what kinds of work I want to hand to another model: a second opinion on a plan, a
different voice or style for a text, a draft from a cheaper model, or something of my own. Say
which models fit that, from `${CLAUDE_SKILL_DIR}/Models.md`.

Before my first call, tell me what it costs: it is paid from my own prepaid credit, a typical
call is a fraction of a cent, and `models` shows the price for each model.

## How to ask

1. Write the brief to a file, `brief.txt` in your scratchpad folder if you have one (writing
   there needs no approval), otherwise in my project folder. Pass on my words as I gave them.
   Do not soften, tidy or improve my brief, and do not add your own opinion of the content:
   the point is the other model's take, not yours. Add only what it needs to do the work,
   such as the text to work on and who it is for.
   Leave out the names of people and clients unless I say to keep them, and tell me what you
   left out. When the work is a page, a slide or a picture, the other model gets only text:
   say in the brief what it will not see, such as the layout, colours or images.
2. Run `python3 "${CLAUDE_SKILL_DIR}/scripts/ask-model" ask <path to brief.txt>`.
   Add `--model <name>` for another model than my default, and `--system <file>` for a role.
   Type each call as one plain command with the full paths written out: no shell variables,
   loops, `$(...)` or `>`. A plain command runs without asking me; anything else stops for
   my approval.
3. Show me the answer exactly as it came, under the model's name, before you say anything
   about it. Do not rewrite it. After that, say in a few lines how it differs from what you
   would have written. Merge or rework only when I ask.

When I want to compare several models, ask each one with the same brief and show the answers
one after another.

## Choosing a model

`python3 "${CLAUDE_SKILL_DIR}/scripts/ask-model" models` lists what my providers offer today,
with the price of a typical call where the provider gives one, how much text each model reads,
and any model being retired. When I have keys for both LLMBase and Melious, it lists each under
its name, my default provider first.
When I ask what models I can use, run it and show me the list as it comes.
A loose name works when it fits one model: `--model glm-5.3-flash`, `--model deepseek` (my
default is chosen when it is one of several). When I name a family that has several models,
such as Kimi or Qwen, run `models` first and pick the one that fits what I asked for; say
which you picked. A model my default provider does not offer is asked at my other provider, if
I have a key there. Add `--provider llmbase` or `--provider melious` when I name the provider.

When I ask which model to use, or how two models differ, read `${CLAUDE_SKILL_DIR}/Models.md`
first and answer from it: who makes each, what it costs, what to watch for, which to try first.

## The key

When I ask you to set up my key, or the script says no key is set up, run
`python3 "${CLAUDE_SKILL_DIR}/scripts/ask-model" setup` with a timeout of 600000 ms. It opens a
page in my browser where I choose my provider and paste the key myself, and it waits until I
have. Before you run it, tell me in one line: a page will open in my browser, where I choose my
provider, paste my key and press *Save and check*. Afterwards, report the line it prints.
I can keep a key for each provider: saving one keeps the other, and the key saved last becomes
my default.

Never ask for my API key in the chat, and never open or print
`~/.config/ask-an-outside-model/config.json`. If I paste a key into the chat anyway, don't use it:
offer to open the setup page instead.

## Cost

Tell me this before my first call, and whenever I ask what it costs.

Each call is paid from my own account, usually a fraction of a cent. Only what the model reads
and writes is billed; a very long answer from the dearest model can reach about half a euro.
Before more than ten calls in a row, or a very long text, tell me what it will be and wait for
my yes.

## When it fails

The script says what went wrong in one sentence (no credit, wrong key, a key without the
permissions it needs, unknown model). Tell me that sentence and what I can do about it.
