# Ask an Outside Model

With this skill, Claude hands a piece of your work to another AI model, hosted in the EU, and
shows you that model's answer next to its own. Each call is paid from your own account with one
of two providers, usually a fraction of a cent.

The first time you use it, Claude reads this file and helps you with what is missing. Just say:
**"Set up ask-an-outside-model."** You never need a terminal.

## What you need: an account, credit and a key

| | LLMBase | Melious |
|---|---|---|
| Site | [llmbase.ai](https://llmbase.ai) | [melious.ai](https://melious.ai) |
| Credit | Prepaid in US dollars, from $5 | Prepaid in euros; credits do not expire |
| Pay by | Card, Apple Pay or Google Pay | Card |
| Where the key is | *Dashboard → API Keys* | *Account → API keys → Create API key*, and tick the permissions **inference.chat** and **inference.models** |

Add a few euros or dollars of credit, then create an API key and copy it. It is shown only once,
so keep the tab open until the key is saved.

## Your key

Claude opens a page in your browser. Choose LLMBase or Melious, paste your key and press
*Save and check*. When the page says **Saved and checked**, close it and go back to Claude.

You can keep a key for each provider: saving a Melious key keeps your LLMBase key. The key you
saved last is used, unless you tell Claude to use the other provider.

The keys are kept in a file on your computer that only you can read. Never paste it into the chat
with Claude: the page is there so the key never goes through the chat.

## What it costs

There is no subscription: each call is paid from your prepaid credit. A typical call costs a
fraction of a cent. Ask Claude **"What models can I use?"** to see the price of a typical call
for each model. A very long answer from the dearest model can reach about half a euro, so Claude
asks you before more than ten calls in a row or a very long text.

## What to hand to another model

A second opinion on a plan, a different voice or style for a text, a draft from a cheaper model,
the same brief to three models side by side. Claude shows the other model's answer exactly as it
came, before it says anything about it. Which model to try first: `Models.md` in this folder.
Why these two providers, and what they do with your text: the course page *Privacy and plans*.

## If something goes wrong

- **Your Mac asks to install developer tools.** Say *Install*. The skill needs Python, which
  comes with them.
- **"refused the key"**: the key was copied wrong or deleted. Make a new one and say
  "Set up my key" again.
- **"the key lacks the permission"**: the key was made without the permissions it needs. Make a
  new key with *inference.chat* and *inference.models* ticked and say "Set up my key" again.
- **"no credit left"**: top up on the provider's site.
- Anything else: Claude tells you what went wrong in one sentence. Ask it what to do.

## Sources

- LLMBase: [OpenAI compatibility](https://llmbase.ai/docs/openai-compatibility/),
  [billing](https://llmbase.ai/docs/inference/billing/), [home page](https://llmbase.ai/)
  ("Prepaid credit from $5"). Read 1 Dec 2026.
- Melious: [quickstart](https://melious.ai/docs/get-started/quickstart),
  [authentication](https://melious.ai/docs/concepts/authentication),
  [pricing](https://melious.ai/pricing), [auto top-up](https://melious.ai/docs/concepts/auto-top-up).
  Read 1 Dec 2026.
