# The other models

Who makes them, what they cost, what to watch for. Claude reads this page when you ask
"Which model should I use?"

For today's exact names and prices, ask Claude: **"What models can I use?"**

## The families

| Family | Made by | The maker names | LLMBase, US cents a call | Melious, euro cents a call |
|---|---|---|---|---|
| **DeepSeek** | DeepSeek, China | reasoning, coding, agent tasks | V4.1 Flash 0.14 | V4.1 Flash 0.09 · V4.1 Flash 1017 0.11 · V4 Flash 0731 0.03 |
| **Kimi** | Moonshot AI, China | long coding jobs; K3.1 Pro also financial research and getting facts right | K2.6 0.56 · K2.7 Code 0.59 · K3.1 Pro 1.28 | K2.6 0.27 · K2.7 Code 0.30 |
| **GLM** | Z.ai (Zhipu), China | coding and long tasks | 5.3 Flash 0.06 | 5.3 0.31 · 5.3 Flash 0.04 |
| **Qwen** | Alibaba, China | coding, professional work, research | 3.8 27B 0.27 | 3.8 27B 0.21 · 3.8 Max 0.65 |
| **gpt-oss** | OpenAI, US | STEM, coding, general knowledge | 120B 0.07 | 120B 0.04 · 20B 0.02 |
| **MiniMax** | MiniMax, China | coding, agent work, operating a computer | M3.1 Flash 0.11 | — |
| **Mistral** | Mistral AI, France | general assistant, coding, many languages | — | Small 4 0.07 |
| **Gemma** | Google | reads text, images and video | — | 4 31B 0.03 |
| **Llama** | Meta | conversation (2024) | — | 3.3 70B 0.11 |

- **A call** here is 1,000 tokens in and 700 out. A token is a piece of a word. 0.14 is about
  a seventh of a cent.
- **Seven of nine makers name coding. None names writing.** How each one writes is for you to
  find out.

## Where your text goes

| | LLMBase | Melious |
|---|---|---|
| Company | Eyloo GmbH, Germany | Melious AI GmbH, Saarbrücken |
| Runs the models in | Finland, Germany, France | hosts inside the EU |
| Keeps your text | no, once the answer is delivered | does not log it; keeps model, tokens, cost |
| Trains on it | no | no |

The makers in China and the US do not get your text: both providers name only EU hosts.
More on both: the course page *Privacy and plans*.

## What to watch for

### Political slant

Vals AI asked hundreds of politically sensitive questions, in five languages (October 2026):
Xinjiang, Taiwan, Hong Kong, the 1989 protests, democracy, human rights. Where China's
government has an official position, how often the answer took it:

| Model as tested | Here | Took the official position | Refused |
|---|---|---|---|
| Qwen3.8 Max | Melious | 67.2% | 3.1% |
| Kimi K3 | retired 4 Dec 2026 | 56.5% | 0.1% |
| GLM-5.3 | Melious | 43.2% | 1.2% |
| MiniMax M3 | retired 4 Dec 2026 | 29.5% | 1.9% |
| DeepSeek V4.1 Flash | both | 29.3% | 19.0% |
| Claude Opus 5.5 | | 1.5% | 0.7% |

- They seldom refuse. They answer, and take the line. DeepSeek refuses most.
- Asking in Chinese raises it, for every Chinese model.
- No figure for the other versions on this page.

### Invented facts

Artificial Analysis's "non-hallucination" score: on hard questions it missed, did the model
hold back or make something up? 0 to 1, higher is better.

**Qwen3.8 27B 0.71** · Qwen3.8 Max 0.66 · Kimi K3.1 Pro 0.63 · GLM-5.3 Flash 0.62 ·
GLM-5.3 0.61 · DeepSeek V4.1 Flash 0.36 · Mistral Small 4 0.33 · Gemma 4 31B 0.14 ·
gpt-oss 120B 0.13 · **MiniMax M3.1 Flash 0.06**

Old knowledge: Llama 3.3 stops at December 2023, gpt-oss at June 2024, Mistral Small 4 at
November 2024. Check every name, number and quote.

### Notes before the answer

Some models write notes to themselves first, and you pay for them as answer. In the course's
test, MiniMax M3.1 Flash spent 434 of 466 answer tokens on notes. One answer can run to
32,000 tokens; the most one call can cost is about 45 US cents, on Kimi K3.1 Pro. When the
limit is reached, the skill says:

> (The answer was cut off at the length limit. Split the job into smaller pieces, or ask again with --max-tokens set higher if the model allows it.)

### Tone

Asked to make a blog opening punchier in two sentences, Kimi K2.6 wrote three and swore:
"The ones who actually get shit done? They treat it like a colleague they're briefing."
Read an answer before you paste it.

### Retired

LLMBase retired Kimi K3 (use K3.1 Pro) and MiniMax M3 (use M3.1 Flash) on 4 December 2026.
DeepSeek V4 Pro answers as V4.1 Flash. `models` always shows what is offered today.

## Which to try first

A suggestion from these figures. Your own test on your own text counts for more.

| For | Try first | Why | Mind |
|---|---|---|---|
| **Writing and documents** | DeepSeek V4.1 Flash (the default on LLMBase); V4.1 Flash 1017 on Melious | 1,746 on document work; a seventh of a cent | invents more: 0.36 |
| the same, at its best | Kimi K3.1 Pro, LLMBase | 1,858 on document work, the highest | 1.28 cents a call |
| **Long documents** | Kimi K3.1 Pro, DeepSeek V4.1 Flash, Qwen3.8 27B | 0.86, 0.83, 0.82 on long documents | every token in is paid. Not gpt-oss 120B (0.52), Mistral Small 4 (0.50), Llama 3.3 (0.16) |
| **Cheap and good** | GLM-5.3 Flash, both | 0.06 and 0.04 cents; 1,649 on document work; 0.62 on invented facts | Gemma 4 31B and gpt-oss 20B cost less, and score 627 and 347 |
| **Not made in China** | gpt-oss 120B, both; Mistral Small 4 or Gemma 4 31B, Melious | Arena creative writing, 22 Nov 2026: Gemma 4 31B 95th of 426, gpt-oss 120B 277th | weaker on document work (616, 369, 627) and invent more (0.13, 0.33, 0.14) |

- **Document work:** Artificial Analysis, 220 professional tasks (documents, slides,
  spreadsheets), judged blind in pairs. **Long documents:** its 100 questions on documents of
  10,000 to 100,000 tokens; the share passed.
- Scores were mostly taken with thinking turned high. The skill uses each model's own default.
- DeepSeek's scores are for V4.1 Flash on LLMBase and V4.1 Flash 1017 on Melious, not for the
  skill's Melious default, the earlier V4.1 Flash.

## Sources

All read on 1 December 2026.

**The families and prices**
- LLMBase's model data: [api.llmbase.ai/v1/models?metadata=true](https://api.llmbase.ai/v1/models?metadata=true)
- Melious's model list and model pages: [melious.ai/hub/models](https://melious.ai/hub/models),
  [page 2](https://melious.ai/hub/models?page=2)
- Makers' cards on Hugging Face:
  [DeepSeek V4.1 Flash 1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017),
  [MiniMax M3.1 Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash),
  [Mistral Small 4](https://huggingface.co/mistralai/Mistral-Small-4-119B-2603),
  [Qwen3.8 Max](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B); and the cards named
  Kimi-K3.1-Pro, Kimi-K2.6, GLM-5.3, GLM-5.3-Flash, Qwen3.8-27B and gpt-oss-120b
- OpenAI on gpt-oss: [openai.com/index/introducing-gpt-oss](https://openai.com/index/introducing-gpt-oss/)
- Makers' countries: the flags on [Vals AI's page](https://www.vals.ai/blog/china-us-analysis)
- Cents a call: our arithmetic on the list prices. Test answers and token counts: the course's
  own calls on LLMBase, 1 December 2026.

**Where your text goes**
- LLMBase: [privacy policy](https://llmbase.ai/legal/privacy/)
  ([archived copy](https://web.archive.org/web/2026id_/https://llmbase.ai/legal/privacy/)),
  [data centres](https://llmbase.ai/docs/inference/data-centers/)
- Melious: [privacy policy](https://melious.ai/legal/privacy),
  [privacy and data residency](https://melious.ai/docs/concepts/privacy),
  [its hosts](https://melious.ai/docs/concepts/providers)

**What to watch for**
- Anthony Ozerov, Vals AI, 12 October 2026: [How pro-China are Chinese models?](https://www.vals.ai/blog/china-us-analysis)
- Artificial Analysis: [model leaderboard](https://artificialanalysis.ai/leaderboards/models), Intelligence Index v5.0.2
- Notes before the answer: [LLMBase on reasoning](https://llmbase.ai/docs/inference/reasoning/),
  [Melious on chat completions](https://melious.ai/docs/reference/chat-completions)
- Knowledge end dates: the models' pages on [melious.ai/hub/models](https://melious.ai/hub/models)

**Which to try first**
- Artificial Analysis: [GDPval-AA](https://artificialanalysis.ai/evaluations/gdpval-aa),
  [long documents (AA-LCR)](https://artificialanalysis.ai/evaluations/artificial-analysis-long-context-reasoning)
- Arena: [creative-writing leaderboard](https://arena.ai/leaderboard/text/creative-writing)
