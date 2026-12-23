# AI Token Cost Guide

A plain-language guide to what you pay for when you ask an AI a question. It explains tokens, LLM calls, sessions, context windows, tool calls, and agents, then works through cost examples and ways to spend less.

*Last updated: December 2026. Prices and plans change often, so treat dollar amounts as examples and check the provider's pricing page before you budget. All prices are in US dollars.*

## Contents

1. [The short version](#the-short-version)
2. [Key terms](#key-terms)
3. [What an LLM can and can't do](#what-an-llm-can-and-cant-do)
4. [Tokens](#tokens)
5. [Input tokens vs. output tokens](#input-tokens-vs-output-tokens)
6. [What an LLM call is](#what-an-llm-call-is)
7. [Sessions: why long conversations cost more](#sessions-why-long-conversations-cost-more)
8. [The context window](#the-context-window)
9. [How tool calls work](#how-tool-calls-work)
10. [Agents: one request, many calls](#agents-one-request-many-calls)
11. [Worked examples](#worked-examples)
12. [Other things that change the price](#other-things-that-change-the-price)
13. [Subscriptions vs. paying per token](#subscriptions-vs-paying-per-token)
14. [How to spend less](#how-to-spend-less)
15. [Sources](#sources)

## The short version

**You pay for tokens, not questions.** A token is a chunk of text, about ¾ of an English word. Each time an AI responds, you pay for the tokens it reads (input) and the tokens it writes (output):

```text
Cost of one LLM call = (input tokens × input price) + (output tokens × output price)
Cost of one request  = the total of every LLM call it took to finish
```

Prices are quoted per million tokens. At $2 per million input tokens, 10,000 input tokens cost 2 cents.

**Typical costs** on a mid-priced model ($2 per million input tokens and $10 per million output tokens):

- **A quick question:** about 1 cent.
- **A conversation with 50 back-and-forth turns:** about $3 without caching, mostly from re-sending the history on every turn.
- **An agent task, like fixing a bug in 25 steps:** about $0.60 with caching, or $3 without.

See [Worked examples](#worked-examples) for the math.

Three things surprise most people:

1. **The model has no memory.** On every turn, the app re-sends the whole conversation, and you pay for all of it again.
2. **Your question is a small part of the input.** Hidden instructions, tool descriptions, files, and earlier messages usually outweigh it.
3. **One request can mean many calls.** When an AI uses tools or works as an agent, it calls the model again after every step.

| What drives cost | Why | How big the effect is | How to control it |
|---|---|---|---|
| **Model choice** | Bigger models cost more per token | About 80× between the cheapest and priciest current Claude and GPT models | Use the smallest model that does the job well |
| **Output length** | Output tokens cost more than input tokens | About 5× the input price on most current models | Ask for short, focused answers |
| **Reasoning ("thinking")** | Hidden reasoning is billed as output | Can reach tens of thousands of tokens per request | Use lower reasoning effort for easy tasks |
| **Conversation length** | The whole history is re-sent every turn | Each turn costs more than the last | Start a new session for each new topic |
| **Files, pasted text, tool results** | They become input and stay in the history | One large file can add thousands of tokens to every later call | Share only what's needed |
| **Enabled tools** | Tool descriptions are sent on every call, even if unused | Hundreds of tokens per tool. In one test, 58 tools took about 55,000 tokens | Turn off tools and MCP servers you aren't using |
| **Number of LLM calls** | Tools and agents call the model repeatedly | 1 call for a chat reply. Often dozens for an agent task | Use chat for simple questions. Give agents focused tasks |
| **Prompt caching** | Recently processed input gets a discount | Cached input costs 2.5–10% of the normal price at Anthropic and OpenAI | Keep the start of a session unchanged, and don't switch models mid-session |
| **Batch processing** | Providers discount work that can wait | 50% off at Anthropic and OpenAI | Use batch processing for bulk jobs that can wait |

## Key terms

- **LLM (large language model):** The AI model itself, such as GPT, Claude, or Gemini. It reads text and predicts what comes next.
- **Token:** The unit LLMs read, write, and bill by: a word, part of a word, or a punctuation mark.
- **Prompt:** Everything sent to the model on a call, not just your question.
- **System prompt:** Hidden instructions an app sends on every call to set the model's behavior. You usually can't see it, but you pay for it.
- **Input tokens:** Tokens the model reads on a call.
- **Output tokens:** Tokens the model writes on a call, including hidden reasoning.
- **Reasoning (thinking) tokens:** Output tokens a model writes to work through a problem before it answers. They're billed as output even when you can't see them.
- **LLM call:** One round trip to the model: send input, get output. Also called a request or API call.
- **Session:** A conversation, chat, or thread. The app stores the history and re-sends it with each new call. The model stores nothing.
- **Context:** Everything the model can see on a call.
- **Context window:** The most tokens a model can handle in one call, counting input and output.
- **Tool:** An action an app can take for the model, like searching the web, reading a file, or running code.
- **Tool call:** A structured request the model writes asking the app to run a tool.
- **MCP (Model Context Protocol):** A standard way to plug tools into AI apps. Each MCP server adds tools, and each tool adds tokens.
- **Agent:** An app that runs a model in a loop and lets it call tools until a task is done.
- **Prompt caching:** A discount on input that starts the same way as input the provider processed recently.
- **Compaction:** Summarizing old conversation history to free up room in the context window.
- **Knowledge cutoff:** The date the model's training data ends.
- **Hallucination:** A confident answer that's wrong.
- **MTok:** One million tokens. API prices are usually quoted per MTok.
- **AI credits:** GitHub Copilot's billing unit since June 2026. One credit is $0.01 of token usage.

## What an LLM can and can't do

An LLM is trained on huge amounts of text to predict the next token. When it answers, it writes one token at a time, each based on everything before it. Writing, reasoning, and coding all come from this one skill.

| An LLM can | An LLM can't, on its own |
|---|---|
| Write, summarize, rewrite, and translate text | **Remember past conversations.** Every call starts fresh. Apps simulate memory by re-sending history or saved notes |
| Answer questions and explain ideas, using what it learned in training | **Know recent events.** It knows nothing after its knowledge cutoff unless you or a tool supply it |
| Write, explain, and review code | **Take actions.** It can't browse, open files, or run code. It can only write text, including requests for the app to do those things |
| Work through multi-step problems | **Guarantee accuracy.** It can state false things confidently |
| Pull structured data out of messy text | **Count or calculate exactly.** It sees tokens, not letters or digits, so it can miscount letters or slip on arithmetic without a calculator tool |
| Pick which tool to use and what to send it | **See anything outside its context.** If it isn't in the input on that call, the model doesn't know it |
| Follow instructions on format, tone, and length | **Learn from you.** Correcting it doesn't change the model. The correction lasts only while it's in the conversation |
| | **Give the same answer every time.** Each token is picked with some randomness, so answers vary |

**Why this matters for cost:** The workarounds for these limits, like re-sending history, adding search results, attaching files, and calling tools, all add tokens.

## Tokens

- **What they are:** Text is split into tokens before the model sees it. Common words are usually one token. Long or rare words, names, numbers, and code are often split into several. Spaces and punctuation count too.
- **Rule of thumb for English:** 1 token ≈ 4 characters ≈ ¾ of a word, so 100 tokens ≈ 75 words.

| Content | About this many tokens |
|---|---|
| A short sentence (15 words) | 20 |
| A page of text (500 words) | 650–700 |
| 1,000 words | 1,300–1,400 |
| A 300-page book (90,000 words) | 120,000 |
| A 1000 × 1000-pixel image (current Claude models) | 1,300 |
| A 1920 × 1080 screenshot (current Claude models) | 2,700 |
| A PDF page (Claude) | 1,500–3,000 for the text, plus up to about 1,600 for the page image |

- **Some languages take more tokens.** In one study, the same text translated into different languages took up to 15× as many tokens, so the same message can cost more in some languages.
- **Each model family splits text its own way,** so the same text can be a different number of tokens on different models. Anthropic says Claude models from version 4.7 on produce about 30% more tokens for the same text than earlier Claude models. Compare the total cost of a job, not just the price per token.
- **Tokens explain some odd mistakes.** A model sees chunks, not letters, so it can miscount the letters in a word.

Sources: [OpenAI tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens), [Anthropic vision](https://platform.claude.com/docs/en/build-with-claude/vision), [Anthropic PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Petrov 2023](https://arxiv.org/abs/2305.15425).

## Input tokens vs. output tokens

**Input tokens** are everything the model reads on a call:

- The app's system prompt
- Descriptions of every enabled tool
- Custom instructions and saved "memories"
- The whole conversation so far, including the model's earlier answers
- Attached files, images, and pasted text
- Tool results, like search results, file contents, and command output
- Your new message

**Output tokens** are everything the model writes on a call:

- The visible answer
- Tool calls
- Hidden reasoning

| | Input tokens | Output tokens |
|---|---|---|
| **Price per token** | Lower | Higher: about 5× the input price on most current models |
| **Why** | The model processes all the input at once, in parallel | The model writes one token at a time, and each one takes another pass through the model. This uses the hardware less efficiently |
| **What sets the amount** | The app, your files, and the conversation history | The model, limited by your instructions, the output limit, and reasoning settings |
| **Usually the bigger cost in** | Long chats, file-heavy questions, and agent tasks | Short questions with long answers, and heavy reasoning |

**Bottom line:** Output costs more per token, but input usually costs more in total, because it's re-sent on every call.

Sources: [Patel 2024](https://doi.org/10.1109/ISCA59077.2024.00019), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI pricing](https://developers.openai.com/api/docs/pricing).

## What an LLM call is

An LLM call is one round trip to the model, and it's the unit you're billed by:

1. **The app assembles the input:** system prompt, tool descriptions, conversation history, files, and your message.
2. **The model reads it all and writes output** one token at a time, until it's done or hits its output limit.
3. **The output is an answer, a tool call, or both.**
4. **The call ends, and the model keeps nothing.** Anything the next call needs has to be sent again.
5. **You're billed for that call's input and output tokens.**

```text
INPUT   system prompt + tool descriptions + instructions + history + files + your message
   │
   ▼
 [LLM]
   │
   ▼
OUTPUT  reasoning + answer and/or tool calls
```

In a plain chat, one question is usually one call. When the model uses tools or works as an agent, one question can take dozens of calls.

## Sessions: why long conversations cost more

- **The app remembers the conversation, not the model.** LLM APIs are stateless: on every turn, the app re-sends the entire history so the model can pick up where it left off.
- **You pay for the history every time.** Even when OpenAI keeps a conversation on its servers for you, all earlier input tokens are billed again as input on each new call.
- **Each turn costs more than the last.** Turn 20 re-sends the system prompt and turns 1–19.
- **Total cost grows faster than the number of turns.** Once history makes up most of the input, doubling a conversation's length roughly quadruples its total input tokens.
- **Caching softens this, but only for a while.** Re-sent history can be billed at the cheaper cached rate if your next message comes before the cache expires, which by default takes 5 to 30 minutes, depending on the provider. Come back tomorrow and you pay full price again.
- **When the history won't fit,** apps drop the oldest messages, summarize them (compaction), or ask you to start over. Summarizing takes another LLM call, and details can be lost.
- **"Memory" features** save notes about you and add them to future sessions, so they're input tokens on every call.

**Example:** A chat app with a 2,000-token system prompt. Each question is 200 tokens and each answer is 800 tokens, at $2 per million input tokens and $10 per million output tokens, with no caching:

| | Turn 1 | Turn 10 | Turn 20 | Turn 50 |
|---|---|---|---|---|
| Input tokens sent this turn | 2,200 | 11,200 | 21,200 | 51,200 |
| Cost of this turn | $0.012 | $0.030 | $0.050 | $0.110 |
| Total cost so far | $0.012 | $0.21 | $0.63 | $3.07 |

Asking the same 50 questions in 50 new sessions would cost about $0.62, a fifth as much.

**Bottom line:** Start a new session when you switch topics. If you need continuity, carry over a short summary instead of the whole conversation.

Sources: [Anthropic Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages), [OpenAI conversation state](https://developers.openai.com/api/docs/guides/conversation-state), [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching).

## The context window

- **What it is:** The most tokens a model can handle in one call, counting input, reasoning, and output. It's the model's working memory for that call.
- **Typical size:** Current flagship models from Anthropic, OpenAI, and Google handle about 1 million tokens, roughly 750,000 words or 1,500 pages.
- **Output has its own limit:** 128,000 tokens per call on current Claude and GPT models.
- **If you go over:** The call fails, or the app trims the input and older messages drop out of what the model can see.

**What fills it:**

| Item | Typical size |
|---|---|
| App instructions (system prompt) | Hundreds to many thousands of tokens |
| Tool descriptions | Hundreds of tokens per tool. In one Anthropic test, 58 tools from 5 MCP servers took about 55,000 tokens |
| Custom instructions and memories | Hundreds to a few thousand tokens |
| Each turn of conversation | Hundreds to a few thousand tokens |
| A source file, web page, or long document | Thousands to tens of thousands of tokens |
| Reasoning | Hundreds to tens of thousands of tokens per call |

**Bigger isn't free:**

- **Cost:** Everything in the context is billed on every call. Filling a 1-million-token window at $2 per million tokens costs $2 per call, before any output.
- **Quality:** Models get worse at using information as the context grows. They use information at the start or end of a long input best and miss more in the middle. Even on simple tasks, they get less reliable as input grows. Anthropic calls context "a finite resource with diminishing marginal returns."
- **Speed:** More input means a longer wait before the answer starts.
- **Surcharges:** Some models charge a higher rate for the whole request once the input passes a threshold. GPT-6.x models charge 2× for input and 1.5× for output above 272,000 tokens. Claude Haiku 5.5 charges 5× above 100,000 tokens. Claude Opus 5.6 and Sonnet 5.6 charge the same rate at any length.

**Bottom line:** Treat the context window as a budget, not a goal. Give the model what it needs and nothing more.

Sources: [Liu 2024](https://doi.org/10.1162/tacl_a_00638), [Hong 2025](https://research.trychroma.com/context-rot), [Anthropic 2025b](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), [Anthropic 2025c](https://www.anthropic.com/engineering/advanced-tool-use), [Anthropic models](https://platform.claude.com/docs/en/models/overview), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI models](https://developers.openai.com/api/docs/models), [OpenAI pricing](https://developers.openai.com/api/docs/pricing).

## How tool calls work

A model can only write text, so it can't search, read files, or run code itself. Instead, it writes a tool call: a structured request like `get_weather(city="Chicago")`. The app runs the tool and sends the result back in a new LLM call.

**Example:** You ask "What's the weather in Chicago?" with a weather tool turned on.

1. **Call 1.** Input: system prompt + tool descriptions + your question. Output: a tool call, `get_weather(city="Chicago")`.
2. **The app runs the tool.** This uses no LLM tokens, though some tools have their own fees.
3. **Call 2.** Input: everything from call 1 + the tool call + the result. Output: "It's 28°F and snowing in Chicago."

One question took two calls, and everything from call 1 was sent twice.

**Where tool costs come from:**

- **Tool descriptions:** Each enabled tool's name, description, and inputs are sent on every call, whether or not the model uses the tool.
- **Hidden tool instructions:** Providers may add their own instructions when tools are turned on. Anthropic adds about 285 tokens on its newest models and about 500–700 on older ones.
- **Tool results:** They become input and stay in the history for the rest of the session. In one Anthropic example, passing a 2-hour meeting transcript from one tool to another through the model added about 50,000 tokens.
- **Round trips:** Each tool call leads to another LLM call that re-sends the whole context.
- **Tool fees:** Some built-in tools cost extra. Web search is $10 per 1,000 searches at Anthropic and OpenAI, plus tokens for the results. Google Cloud gives 5,000 free searches a month, then charges $14 per 1,000. Code-running tools may charge for computing time.

**Ways to cut tool costs:**

- **Parallel tool calls:** Models can request several tools in one call, which saves round trips.
- **Tool search:** Some apps load a tool's full description only when the model needs it. In Anthropic's test, this cut tool descriptions from about 77,000 tokens to about 8,700.
- **Focused results:** Tools that return short, filtered results cost less than tools that dump whole files or pages.

Sources: [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [Google Cloud pricing](https://cloud.google.com/model-garden/pricing), [Anthropic 2025c](https://www.anthropic.com/engineering/advanced-tool-use), [Anthropic 2025d](https://www.anthropic.com/engineering/code-execution-with-mcp).

## Agents: one request, many calls

An agent is a model running in a loop: call the model, run the tools it asks for, send back the results, and repeat until the task is done. Coding assistants in agent mode, "deep research" features, and computer-use tools all work this way.

- **Many calls per request:** A chat reply is usually 1 call. An agent task often takes dozens.
- **Growing context:** Each step adds tool results and output, and the whole history is re-sent on the next call.
- **Input dominates:** In the [agent example](#worked-examples) below, input tokens outnumber output tokens 56 to 1.
- **More tokens than chat:** Anthropic found that its agents used about 4× as many tokens as chat, and its multi-agent systems about 15× as many.
- **Caching makes agents affordable:** Most of each call's input repeats the previous call, so it's billed at the cached rate.
- **Subagents:** Some agents hand subtasks to helper agents that start with a fresh context. This keeps the main context small, but the helpers make their own calls.
- **Compaction:** Long sessions get summarized to free up room. That costs a call and can lose details.
- **Real-world cost:** Across enterprise deployments, Anthropic reports that its Claude Code coding agent averages about $13 per developer per active day ($150–250 a month), and stays under $30 per active day for 90% of users.

Sources: [Anthropic 2025a](https://www.anthropic.com/engineering/multi-agent-research-system), [Claude Code costs](https://code.claude.com/docs/en/costs).

## Worked examples

These examples use a mid-priced model at $2 per million input tokens and $10 per million output tokens, the list price of both Claude Sonnet 5.6 and GPT-6.2 Sol. With caching, reading cached input costs $0.10 per million tokens and writing to the cache costs $2.50 per million.

| Scenario | LLM calls | Input tokens | Output tokens | Cost | Cost with caching |
|---|---|---|---|---|---|
| Quick question in a new chat | 1 | 2,200 | 800 | $0.012 | — |
| 20 questions, each in a new chat | 20 | 44,000 | 16,000 | $0.25 | — |
| The same 20 questions in one chat | 20 | 234,000 | 16,000 | $0.63 | $0.23 |
| Summarize a 300-page book | 1 | 120,000 | 2,000 | $0.26 | — |
| Agent fixes a bug | 25 | 1,400,000 | 25,000 | $3.05 | $0.61 |

**Assumptions:**

- **Chats:** A 2,000-token system prompt, 200-token questions, and 800-token answers. "With caching" assumes each message arrives before the cache expires.
- **Agent:** Starts with 20,000 tokens of instructions and tool descriptions. Each step adds about 3,000 tokens (tool results plus the model's output), and each call writes about 1,000 tokens, including reasoning. By the last call, the input is 92,000 tokens.

**What the examples show:**

- **A single question is cheap.** Costs add up through repetition, in long sessions and many-step agents.
- **History is the hidden cost.** The 20-question chat sends more than 5× as much input as 20 separate chats.
- **Agents are input-heavy, and caching makes them affordable.** Caching cut the agent task's cost by 80%.

**The same agent task on different models:**

| Model tier (examples) | Price per million tokens (input / output) | Without caching | With caching |
|---|---|---|---|
| Small (Claude Haiku 5.5, GPT-6 Luna) | $0.10 / $0.50 | $0.15 | $0.04 |
| Mid (Claude Sonnet 5.6, GPT-6.2 Sol) | $2 / $10 | $3.05 | $0.61 |
| Large (Claude Opus 5.6) | $4 / $20 | $6.10 | $1.22 |
| Top (GPT-6.3 Astra) | $8 / $40 | $12.20 | $2.44 |

**A real example:** Anthropic's Claude Code documentation shows a session on Claude Sonnet 4.6 that used 1,200 regular input tokens, 50,000 cache-write tokens, 940,000 cache-read tokens, and 5,300 output tokens, for $0.55. About 95% of the input came from the cache, and input outnumbered output almost 190 to 1. Without caching, the same tokens would have cost about $3.

Sources: [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [Claude Code costs](https://code.claude.com/docs/en/costs).

## Other things that change the price

**Model prices** (per million tokens, standard speed, December 2026):

| Tier | Example models | Input | Cached input | Output |
|---|---|---|---|---|
| Small and fast | Claude Haiku 5.5, GPT-6 Luna | $0.10 | $0.01 | $0.50 |
| Mid | Claude Sonnet 5.6, GPT-6.2 Sol | $2 | $0.10 | $10 |
| Large | Claude Opus 5.6 | $4 | $0.20 | $20 |
| Top | Claude Fable 5.2, GPT-6.3 Astra | $8 | $0.20–$0.40 | $40 |

Google's Gemini models are in the same range. On Google Cloud, for example, Gemini 4 Neon costs $3 per million input tokens and $15 per million output tokens.

- **Reasoning effort:** Many models let you choose how hard they think, such as low, medium, or high. Reasoning tokens are billed as output whether or not you see them, and they take up room in the context window. Some models keep earlier reasoning in the conversation, so it's billed again as input on later turns.
- **Prompt caching:**
  - **How it works:** The provider saves the processed start of your input. If the next call starts with exactly the same tokens, that part is billed at the cached rate.
  - **Price:** Cached input costs 2.5–10% of the normal input price at Anthropic and 5–10% at OpenAI. Google takes 75–95% off automatically.
  - **Cache writes:** Anthropic, and OpenAI's newest models, charge 25% extra the first time input is cached, and more for longer-lasting caches. Anthropic's 5-minute cache pays for itself after one reuse.
  - **Lifetime:** By default, about 5 minutes at Anthropic (renewed each time the cache is used) or 30 minutes on OpenAI's newest models. Longer options cost more to write.
  - **Minimums:** Short prompts, under about 500–4,000 tokens depending on the model, aren't cached.
  - **What breaks it:** Changing anything early in the input, like editing an earlier message or changing tools, instructions, or reasoning settings. Switching models and long pauses also reset it.
- **Batch processing:** Jobs that don't need an instant answer cost 50% less at Anthropic and OpenAI. Results come back later instead of in real time.
- **Speed and location:** Fast modes cost about twice the standard rate. Keeping processing in one country or region adds about 10%.
- **Long inputs, images, and tool fees:** See [The context window](#the-context-window), [Tokens](#tokens), and [How tool calls work](#how-tool-calls-work).
- **Cheaper per token isn't always cheaper per task.** A stronger model may finish in fewer steps or need fewer retries. Test models on your real tasks.
- **Wasted work still costs.** Wrong answers, retries, and agent runs that go nowhere are all billed.

Sources: [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [Anthropic thinking pricing](https://platform.claude.com/docs/en/build-with-claude/thinking/pricing), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), [OpenAI reasoning](https://developers.openai.com/api/docs/guides/reasoning), [Google Cloud pricing](https://cloud.google.com/model-garden/pricing), [Google Cloud context caching](https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching).

## Subscriptions vs. paying per token

| | Pay per token (API) | Chat app subscription | GitHub Copilot |
|---|---|---|---|
| **Examples** | Anthropic, OpenAI, and Google APIs | ChatGPT, Claude, and Gemini apps | Copilot in VS Code, on GitHub, and in the CLI |
| **What you pay** | For exactly the tokens you use | A flat monthly fee | A monthly plan that includes AI credits, plus optional extra usage |
| **Limits** | Spending and rate limits | Usage caps that reset over hours, days, or weeks | Monthly credit allowance, then a budget |
| **What uses it up faster** | More tokens and pricier models | Bigger models, long chats, big files, higher reasoning, agent features | More tokens and pricier models |

**Chat app subscriptions** (monthly, US):

- **ChatGPT:** Go $8, Plus $20, Pro $100–$500.
- **Claude:** Pro $20, Max $100, Ultra $200.
- **Google AI:** Plus $4.99, Pro $19.99, Ultra $99.99–$199.99.

These plans have usage limits instead of per-token bills, but tokens still drive the limits. OpenAI, Anthropic, and Google all say usage depends on things like the model, reasoning level, features, and conversation length. Claude, for example, has limits that reset every 5 hours, plus weekly limits.

### GitHub Copilot

- **Copilot has billed by tokens since June 1, 2026.** It used to count "premium requests" per prompt, no matter how much work followed. GitHub's reason for switching: "a quick chat question and a multi-hour autonomous coding session can cost the user the same amount."
- **How it works now:** Every interaction uses input, output, and cached tokens, priced at each model's listed API rate and converted to AI credits. 1 credit = $0.01.
- **What uses credits:** Copilot Chat (including agent mode), Copilot CLI, the cloud agent, Spaces, Spark, and third-party coding agents. Code review uses credits plus GitHub Actions minutes.
- **What's free:** Code completions and next edit suggestions are unlimited on paid plans.

| Plan | Price per month | AI credits per month |
|---|---|---|
| Free | $0 | A limited allowance (amount not published). Auto model selection only |
| Pro | $10 | 1,500 |
| Pro+ | $39 | 7,000 |
| Max | $100 | 20,000 |
| Business | $19 per user | 1,900 per user, pooled across the organization |
| Enterprise | $39 per user | 3,900 per user, pooled across the enterprise |

- **Allowances:** Individual plans include base credits equal to the price ($10 = 1,000 credits) plus a "flex" amount GitHub can change. Credits reset at midnight UTC on the 1st of each month and don't roll over.
- **Running out:** Individuals can upgrade, set a budget to pay for more, or wait for the reset. On Business and Enterprise, extra usage is on by default unless an admin turns it off.
- **Discount:** Auto model selection takes 10% off model costs on paid plans.
- **What 1,500 credits ($15) buys:** The 25-step agent task in the [worked examples](#worked-examples), with caching, roughly 400 times on a small model, 25 times on a mid-tier model, or 6 times on GPT-6.3 Astra.
- **Exception:** Some annual Pro and Pro+ plans keep premium-request billing until they expire.

Sources: [GitHub 2026](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/), [Copilot billing for individuals](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing), [Copilot billing for organizations](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing), [Copilot models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing), [ChatGPT pricing](https://chatgpt.com/pricing), [ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers), [Claude pricing](https://claude.com/pricing), [Claude usage limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), [Google AI plans](https://gemini.google/subscriptions/), [Gemini usage limits](https://support.google.com/gemini/answer/16275805).

## How to spend less

1. **Pick the right model.** Start with a smaller, cheaper model for simple tasks, and move up only if the results aren't good enough.
2. **Start a new session for each new topic.** Carry over a short summary if you need context.
3. **Be specific the first time.** A clear request with the details the model needs avoids retries and back-and-forth.
4. **Share only what's needed.** Attach the relevant file or section, not the whole folder.
5. **Turn off tools and MCP servers you aren't using.** Their descriptions cost tokens on every call.
6. **Ask for the length you want.** "Answer in 3 bullets" costs less than an open-ended question.
7. **Match reasoning effort to the task.** Save high effort for hard problems.
8. **Group related questions in one message.** One message with three questions re-sends the history once instead of three times.
9. **Let caching work.** Keep working while the cache is warm, don't edit early messages, and avoid switching models or changing tools mid-session.
10. **Use batch processing for bulk jobs that can wait.**
11. **Set budgets and watch usage.** Use spending limits and usage dashboards. In Copilot, a $0 budget with "Stop usage when budget limit is reached" blocks charges beyond your plan, and session limits can cap spending on agent tasks.

## Sources

All web pages were accessed December 21, 2026.

- **Anthropic 2025a:** Anthropic. How we built our multi-agent research system. Anthropic Engineering. June 13, 2025. https://www.anthropic.com/engineering/multi-agent-research-system
- **Anthropic 2025b:** Anthropic. Effective context engineering for AI agents. Anthropic Engineering. September 29, 2025. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Anthropic 2025c:** Anthropic. Introducing advanced tool use on the Claude Developer Platform. Anthropic Engineering. November 24, 2025. https://www.anthropic.com/engineering/advanced-tool-use
- **Anthropic 2025d:** Anthropic. Code execution with MCP: building more efficient agents. Anthropic Engineering. November 4, 2025. https://www.anthropic.com/engineering/code-execution-with-mcp
- **Anthropic Messages API:** Anthropic. Using the Messages API. Claude Developer Platform docs. https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- **Anthropic models:** Anthropic. Models overview. Claude Developer Platform docs. https://platform.claude.com/docs/en/models/overview
- **Anthropic PDF support:** Anthropic. PDF support. Claude Developer Platform docs. https://platform.claude.com/docs/en/build-with-claude/pdf-support
- **Anthropic pricing:** Anthropic. Pricing. Claude Developer Platform docs. https://platform.claude.com/docs/en/about-claude/pricing
- **Anthropic prompt caching:** Anthropic. Prompt caching. Claude Developer Platform docs. https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- **Anthropic thinking pricing:** Anthropic. Thinking pricing. Claude Developer Platform docs. https://platform.claude.com/docs/en/build-with-claude/thinking/pricing
- **Anthropic vision:** Anthropic. Vision. Claude Developer Platform docs. https://platform.claude.com/docs/en/build-with-claude/vision
- **ChatGPT pricing:** OpenAI. ChatGPT pricing. https://chatgpt.com/pricing
- **ChatGPT Pro tiers:** OpenAI Help Center. About ChatGPT Pro tiers. https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers
- **Claude Code costs:** Anthropic. Manage costs effectively. Claude Code docs. https://code.claude.com/docs/en/costs
- **Claude pricing:** Anthropic. Claude pricing. https://claude.com/pricing
- **Claude usage limits:** Anthropic Help Center. How do usage and length limits work? https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work
- **Copilot billing for individuals:** GitHub Docs. Usage-based billing for individuals. https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing
- **Copilot billing for organizations:** GitHub Docs. Usage-based billing for organizations and enterprises. https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing
- **Copilot models and pricing:** GitHub Docs. Models and pricing for GitHub Copilot. https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing
- **Gemini usage limits:** Google. Gemini Apps limits and feature availability. Gemini Apps Help. https://support.google.com/gemini/answer/16275805
- **GitHub 2026:** Rodriguez M. GitHub Copilot is moving to usage-based billing. GitHub Blog. April 27, 2026. https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/
- **Google AI plans:** Google. Google AI subscriptions. https://gemini.google/subscriptions/
- **Google Cloud context caching:** Google Cloud. Context caching overview. Gemini platform docs. https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching
- **Google Cloud pricing:** Google Cloud. Gemini platform pricing. https://cloud.google.com/model-garden/pricing
- **Hong 2025:** Hong K, Troynikov A, Huber J. Context rot: how increasing input tokens impacts LLM performance. Chroma technical report. July 14, 2025. https://research.trychroma.com/context-rot
- **Liu 2024:** Liu NF, Lin K, Hewitt J, Paranjape A, Bevilacqua M, Petroni F, Liang P. Lost in the middle: how language models use long contexts. *Trans Assoc Comput Linguist*. 2024;12:157–173. https://doi.org/10.1162/tacl_a_00638
- **OpenAI conversation state:** OpenAI. Conversation state. OpenAI API docs. https://developers.openai.com/api/docs/guides/conversation-state
- **OpenAI models:** OpenAI. Models. OpenAI API docs. https://developers.openai.com/api/docs/models
- **OpenAI pricing:** OpenAI. Pricing. OpenAI API docs. https://developers.openai.com/api/docs/pricing
- **OpenAI prompt caching:** OpenAI. Prompt caching. OpenAI API docs. https://developers.openai.com/api/docs/guides/prompt-caching
- **OpenAI reasoning:** OpenAI. Reasoning models. OpenAI API docs. https://developers.openai.com/api/docs/guides/reasoning
- **OpenAI tokens:** OpenAI Help Center. Understanding and counting tokens. https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens
- **Patel 2024:** Patel P, Choukse E, Zhang C, Shah A, Goiri Í, Maleki S, Bianchini R. Splitwise: efficient generative LLM inference using phase splitting. In: *2024 ACM/IEEE 51st Annual International Symposium on Computer Architecture (ISCA)*. 2024:118–132. https://doi.org/10.1109/ISCA59077.2024.00019
- **Petrov 2023:** Petrov A, La Malfa E, Torr PHS, Bibi A. Language model tokenizers introduce unfairness between languages. *Advances in Neural Information Processing Systems 36 (NeurIPS 2023)*. https://arxiv.org/abs/2305.15425
