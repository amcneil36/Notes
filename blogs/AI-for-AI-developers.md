# AI for AI Developers

*What you need to know to build AI: applications on top of models (retrieval, agents, evals, guardrails), and the models themselves (machine learning, data, training, and infrastructure).*

> **About this guide.** This is the companion to [AI-for-SWE.md](AI-for-SWE.md). That guide covers what every engineer who *uses* AI should know: how LLMs behave, tokens and context windows, limitations, prompting, coding agents, and security basics. **This guide assumes you've read it and doesn't repeat it.** It's for people who *build* AI. Like the first guide, it focuses on concepts that should stay true for a while and avoids specific model versions and prices. Treat any numbers as rough orders of magnitude. Written December 2026.

**Who should read what:**
- **Building AI features, assistants, RAG systems, or agents on top of models:** Part 0 and Part I. Skim Parts II–IV for intuition about what's happening underneath.
- **Training, fine-tuning, evaluating, or serving models:** all of it, especially Parts II–IV.

Every section starts with a one-line **TL;DR**. Links labeled "AI-for-SWE" point to the companion guide.

---

## Contents

**Part 0: Essentials for Builders**
- [The Most Important Ideas for Builders](#the-most-important-ideas-for-builders)
- [Common Misconceptions Among Builders](#common-misconceptions-among-builders)

**Part I: Building AI Applications**
1. [Start Simple](#1-start-simple)
2. [Evals: The Most Important Skill](#2-evals-the-most-important-skill)
3. [When to Use AI at All](#3-when-to-use-ai-at-all)
4. [AI System Architecture](#4-ai-system-architecture)
5. [Context Engineering and Prompts in Production](#5-context-engineering-and-prompts-in-production)
6. [Memory and Long-Running State](#6-memory-and-long-running-state)
7. [Structured Output and Decoding](#7-structured-output-and-decoding)
8. [Tool Calling and Tool Design](#8-tool-calling-and-tool-design)
9. [Building Agents](#9-building-agents)
10. [Multi-Agent Systems](#10-multi-agent-systems)
11. [MCP and Tool Protocols](#11-mcp-and-tool-protocols)
12. [Embeddings and Vector Search](#12-embeddings-and-vector-search)
13. [Retrieval-Augmented Generation (RAG)](#13-retrieval-augmented-generation-rag)
14. [Reliability and Guardrails](#14-reliability-and-guardrails)
15. [Observability and Debugging](#15-observability-and-debugging)
16. [Securing AI Applications](#16-securing-ai-applications)
17. [Cost and Latency](#17-cost-and-latency)

**Part II: How Models Work Inside**

18. [Machine Learning Basics](#18-machine-learning-basics)
19. [Tokenization in Depth](#19-tokenization-in-depth)
20. [Transformer Architecture and Attention](#20-transformer-architecture-and-attention)
21. [Multimodal Models](#21-multimodal-models)

**Part III: Making Models**

22. [Data](#22-data)
23. [Pretraining and Scaling Laws](#23-pretraining-and-scaling-laws)
24. [Post-Training](#24-post-training)
25. [Reasoning Models and Test-Time Compute](#25-reasoning-models-and-test-time-compute)
26. [Fine-Tuning in Practice](#26-fine-tuning-in-practice)
27. [Evaluating Models and Benchmarks](#27-evaluating-models-and-benchmarks)

**Part IV: Running Models**

28. [GPUs and the Memory Math](#28-gpus-and-the-memory-math)
29. [Serving and Deployment](#29-serving-and-deployment)
30. [Inference Optimization](#30-inference-optimization)

**Part V: Looking Ahead**

31. [Research Trends and Future Directions](#31-research-trends-and-future-directions)

**Appendices**
- [Appendix A: Rules of Thumb for Builders](#appendix-a-rules-of-thumb-for-builders)
- [Appendix B: Glossary](#appendix-b-glossary)
- [Appendix C: Further Reading](#appendix-c-further-reading)

---

# Part 0: Essentials for Builders

## The Most Important Ideas for Builders

1. **Evals are the most important skill.** Without a test set for your task and a way to score it, you can't tell whether a prompt change, a model upgrade, or a new feature helped or hurt. Build evals before you optimize anything ([§2](#2-evals-the-most-important-skill)).

2. **Start simple; overbuilding is one of the most common mistakes.** Begin with one good prompt on a strong model. Add retrieval when the model needs your data, a fixed workflow when the task has several steps, and an agent only when the steps can't be decided in advance. Fine-tune rarely ([§1](#1-start-simple)).

3. **Missing knowledge calls for retrieval; wrong behavior calls for instructions.** Give the model information through retrieval or tools, and shape its behavior with prompts and examples. Fine-tuning is for consistent style or format at scale, or for making a small model good enough. It's not for teaching facts.

4. **Retrieval quality often matters more than which model you use.** If the right passage isn't in the context, no model can answer correctly. Measure retrieval separately from generation ([§13](#13-retrieval-augmented-generation-rag)).

5. **The model is a component, not the product.** Production quality comes from everything around the model: context assembly, retrieval, tools, validation, retries, monitoring, and evals ([§4](#4-ai-system-architecture)).

6. **Use plain code where you can and AI only where you must.** Use AI for understanding language, handling messy input, and judgment calls. Use code for anything that has to be exact, auditable, or fast ([§3](#3-when-to-use-ai-at-all)).

7. **Validate everything.** Structured outputs guarantee the *shape* of a response, not the truth of its contents. Check values against business rules, and handle cut-off, refused, or malformed output gracefully ([§7](#7-structured-output-and-decoding)).

8. **Tools are user interfaces for a model.** Keep the set small and distinct, give each tool a clear name and description, return errors the model can act on, and define when the agent should stop ([§8](#8-tool-calling-and-tool-design), [§9](#9-building-agents)).

9. **Trace everything.** Log every model call and tool call with its inputs, outputs, token counts, latency, and cost. Agents are nearly impossible to debug without these traces ([§15](#15-observability-and-debugging)).

10. **Security must hold even when the model is fooled.** Prompt injection is unsolved. Enforce permissions in code, design out the lethal trifecta, sandbox code execution, and require human approval for irreversible actions ([§16](#16-securing-ai-applications)).

11. **Tokens drive cost and latency.** Cache reused prompt beginnings, route easy requests to cheaper models, trim the context, stream responses, and batch work that isn't urgent. Agent loops can run up costs fast ([§17](#17-cost-and-latency)).

12. **Data is usually the biggest lever in training.** Quality beats quantity. Remove duplicates, filter, label carefully, verify AI-generated data, and keep test data out of training data ([§22](#22-data)).

13. **Post-training turns a raw model into a useful one, and introduces its own failure modes.** Supervised fine-tuning, preference tuning, and reinforcement learning shape behavior. Watch for reward hacking and sycophancy ([§24](#24-post-training)).

14. **Public benchmarks saturate and leak.** Build private test sets for your own tasks, and check that improvements are real and not just noise ([§27](#27-evaluating-models-and-benchmarks)).

15. **Fine-tune efficiently and carefully.** LoRA and QLoRA train small add-on weights instead of the whole model. Distill big models into small ones for narrow tasks. Check that the model hasn't lost skills it already had ([§26](#26-fine-tuning-in-practice)).

16. **Over a model's life, running it usually costs more than training it.** Efficiency is won through quantization, batching, caching, and speculative decoding ([§30](#30-inference-optimization)).

17. **Do the memory math, and expect infrastructure work.** Know whether a model fits on your hardware and what limits its speed (often memory bandwidth, not compute). Know how training and serving split across GPUs. Much of the real work in machine learning is infrastructure work ([§28](#28-gpus-and-the-memory-math)).

18. **Scaling laws make performance predictable, and explain why few teams should train from scratch.** A model's loss improves predictably with parameters, data, and compute, and a competitive training run costs millions to hundreds of millions of dollars. Almost everyone should start from an existing model ([§23](#23-pretraining-and-scaling-laws)).

19. **Build for the next model.** Models improve every few months. Invest in what keeps its value (evals, data, tools, and verification) rather than elaborate workarounds for today's weaknesses ([§31](#31-research-trends-and-future-directions)).

## Common Misconceptions Among Builders

| Misconception | Reality |
|---|---|
| "We'll fine-tune the model on our documents so it knows our business." | Fine-tuning is unreliable for adding facts. It can't cite sources, can't restrict what each user is allowed to see, and makes every update slow. Use retrieval ([§1](#1-start-simple)). |
| "We need an agent." | Most tasks are better served by a single call or a fixed workflow, which is cheaper, faster, and easier to test ([§1](#1-start-simple)). |
| "More agents means better results." | Multi-agent systems multiply cost and add coordination failures. They help in specific cases: parallel exploration, keeping contexts separate, and independent review ([§10](#10-multi-agent-systems)). |
| "Long context windows make RAG obsolete." | For a small collection that rarely changes, putting everything in the context can work. For large or changing collections, documents with per-user permissions, or when cost or citations matter, retrieval still wins ([§13](#13-retrieval-augmented-generation-rag)). |
| "Structured outputs mean the data is correct." | They guarantee the format, not the values. A schema that requires a field can even push the model to invent a value for it ([§7](#7-structured-output-and-decoding)). |
| "Our system prompt is secret." | Assume a determined user can extract anything in the context. Never put secrets in prompts. |
| "Telling the model to ignore instructions in documents prevents prompt injection." | It helps a little. Reliable protection has to come from system design ([§16](#16-securing-ai-applications)). |
| "A better model will fix our quality problems." | Often the real problem is retrieval, missing context, or vague instructions. Replay failures with a stronger model to find out ([§15](#15-observability-and-debugging)). |
| "The AI judge's scores are objective." | AI graders favor whichever answer comes first, longer answers, and output from their own model family. Check them against human labels ([§2](#2-evals-the-most-important-skill)). |
| "Our new prompt scored 3 points higher, so it's better." | On a small eval set, that's probably noise. Compute error bars and compare both versions on the same examples ([§2](#2-evals-the-most-important-skill)). |
| "More training data is always better." | Duplicated, low-quality, or contaminated data can make a model worse. Quality and diversity beat volume ([§22](#22-data)). |
| "Quantization is free." | Quality losses are usually small at 8 bits, larger at 4 bits and below, and depend on the task. Run your evals on the quantized model ([§30](#30-inference-optimization)). |
| "We should train our own model from scratch." | Almost never worth it. Start from an open-weight or API model and adapt it ([§23](#23-pretraining-and-scaling-laws)). |

---

# Part I: Building AI Applications

## 1. Start Simple

> **TL;DR:** Add complexity one step at a time, and only when evals show you need it: one good prompt → retrieval → a fixed workflow → an agent → fine-tuning. Overbuilding is one of the most common mistakes in AI engineering. Typical examples are agents, frameworks, vector databases, and fine-tuning added before a simple baseline even exists.

### The ladder

1. **One good prompt** on a strong model, with clear instructions, a few examples, and structured output. Many production features never need more.
2. **Add retrieval or tools** when the model needs information it doesn't have: your documents, your database, live data ([§13](#13-retrieval-augmented-generation-rag)).
3. **Chain calls into a fixed workflow** when the task has distinct steps that benefit from focused prompts, or from checks in code between them ([§9](#9-building-agents)).
4. **Use an agent** only when the steps can't be fixed in advance, because the path depends on what the model discovers along the way ([§9](#9-building-agents)).
5. **Use multiple agents** only to explore in parallel, keep contexts separate, or get an independent review ([§10](#10-multi-agent-systems)).
6. **Fine-tune** rarely: when evals show a persistent gap that prompting can't close, or when cost or latency at scale requires a smaller model ([§26](#26-fine-tuning-in-practice)).

At every step, start with the most capable model to learn what's possible. Optimize cost later ([§17](#17-cost-and-latency)).

### Signs of overbuilding

| You built... | When you needed... |
|---|---|
| An agent for a process that follows the same steps every time | A fixed workflow |
| A vector database for a few dozen documents | The documents in the prompt, with prompt caching |
| A framework-heavy pipeline before looking at a single raw prompt | Direct API calls, until you understand the behavior |
| A fine-tuned model before you had evals | Evals first. Without them you can't tell whether fine-tuning helped |
| A multi-agent system for a step-by-step task | One agent, or one call |
| Elaborate prompt chains to work around a weak model | A stronger model, with cost optimized afterward |

### On frameworks

Agent and RAG frameworks can save time. But they add layers that hide the exact prompts and calls, which makes debugging and optimization harder. Start with direct API calls until you understand what's happening. Adopt a framework when it clearly removes work, and make sure you can always see the exact context sent to the model ([§15](#15-observability-and-debugging)).

### Prompting vs. RAG vs. fine-tuning

| | Prompting | RAG and tools | Fine-tuning |
|---|---|---|---|
| **What it changes** | Instructions and examples in the context | The information available in the context | The model's weights |
| **Best for** | Defining the task, format, tone, and procedure | Facts, private data, current data, citations | Consistent style or format at scale; narrow tasks on small models; specialized skills |
| **How fast you can iterate** | Minutes | Hours to days | Days to weeks |
| **Up-front cost** | Very low | Moderate (pipeline, index) | High (data, training, evals) |
| **Data needed** | A few examples | Your documents | Hundreds to thousands of high-quality examples |
| **How you update it** | Edit the text | Re-index a document | Retrain |
| **Main weakness** | Uses context tokens on every call; models learn only so much from examples in a prompt | Depends on search quality; adds latency | Poor at teaching facts; can weaken general skills and safety; ties you to one base model |

### Why fine-tuning is the wrong tool for knowledge

- Models absorb new facts from fine-tuning slowly and unreliably. Research has found that fine-tuning on facts the model didn't already know can even *increase* hallucination.
- A fine-tuned model can't cite where a fact came from.
- Every update means retraining.
- It can't restrict what each user is allowed to see: whatever is in the weights is available to everyone.

### The usual path

1. Get it working with prompts and a strong model.
2. Add retrieval and tools to give it knowledge and the ability to act.
3. Build evals, so you can measure.
4. Improve prompts and context against the evals.
5. Fine-tune or distill only where evals show a specific, persistent gap, or where cost or speed at scale justifies it.

These approaches combine: a fine-tuned model can still use RAG and good prompts.

## 2. Evals: The Most Important Skill

> **TL;DR:** Evals are to AI what tests are to software, except they measure *rates* instead of a simple pass or fail. Build a test set from real examples and real failures. Score it with code wherever possible, and with an AI grader you've checked against human judgment where necessary. Rerun it on every change to a prompt, model, or pipeline. And read the outputs yourself.

### Why evals matter

- AI features fail silently: well-formed, wrong answers don't throw errors.
- Changing a prompt, model, retrieval setting, or tool has effects that are hard to predict. Fixing one case often breaks another.
- Gut feel doesn't scale. Because output varies from run to run, one good example proves little.
- New models arrive constantly. Evals let you evaluate a switch in hours instead of guessing.

### Building an eval

1. **Define "good" for your task.** Break it into specific criteria: correct, based on the sources, complete, correctly formatted, appropriate tone, safe, concise.
2. **Collect test cases.** Real user inputs are best. Add edge cases, known past failures, and inputs designed to trip the system up. Start with 20–50 cases and grow to hundreds. Every production failure you fix becomes a new test case.
3. **Do error analysis first.** Read a lot of outputs and sort the failures into categories. Let what actually goes wrong decide which checks you build, rather than starting from generic metrics.
4. **Choose a grader for each criterion:**
   - **Code-based checks** (preferred where possible): exact match, regex, valid JSON against a schema, unit tests passing, SQL returning the right rows, numbers within a tolerance, required citations present, length limits. Cheap, fast, and reliable.
   - **An AI model as judge**, for fuzzy qualities such as helpfulness, faithfulness to the sources, and tone. Ask specific yes/no questions or use a scoring guide (a *rubric*) rather than a vague 1–10 score. For example: "Does the answer contain any claim the sources don't support? Answer yes or no." **Check the judge against human labels before trusting it.**
   - **Human review:** the gold standard for subjective quality. It's expensive, so use it to calibrate the other graders and for high-stakes work.
   - **Side-by-side comparison** (A vs. B) is often more reliable than absolute scores.
5. **Rerun evals on every change** to prompts, models, retrieval, or tools, ideally automatically in CI, like tests. Track results over time.
6. **Keep measuring in production:**
   - explicit feedback, such as thumbs up or down;
   - implicit signals: regenerations, edits, copying the answer, abandoning the task, asking for a human;
   - A/B tests;
   - running an AI judge on a sample of live traffic.

### A minimal harness

```python
import json

cases = [json.loads(line) for line in open("evals/refund_cases.jsonl")]

results = []
for case in cases:
    out = run_pipeline(case["input"])      # the whole system: retrieval, prompt, model, validation
    results.append({
        "id": case["id"],
        "valid": out is not None,
        "amount_ok": out is not None and out.amount_cents == case["expected"]["amount_cents"],
        "grounded": judge_grounded(case["input"], out),  # AI judge, checked against human labels
    })

for check in ("valid", "amount_ok", "grounded"):
    rate = sum(r[check] for r in results) / len(results)
    print(f"{check}: {rate:.1%} of {len(results)}")
```

`run_pipeline` and `judge_grounded` stand in for your system and your AI judge. Evaluate the *whole pipeline*, not just the model call. Many failures live in retrieval, context assembly, or validation. Off-the-shelf eval tools add storage, side-by-side comparisons, and dashboards, but the core is this simple.

### Known biases of AI judges

- **Position bias:** in side-by-side comparisons, favoring whichever answer comes first (or second). Run both orders.
- **Length bias:** favoring longer answers.
- **Self-preference:** favoring output from its own model family. Use a judge from a different family where possible.
- **Sensitivity to formatting and confident tone.**

Fixes:
- Use specific rubrics.
- Show the judge examples of correct judgments.
- Ask yes/no questions.
- Regularly check the judge's agreement with human labels.

### Metrics by task type

| Task | Metrics |
|---|---|
| Classification and extraction | Accuracy; precision and recall per category; accuracy per field |
| Open-ended generation | Rubric pass rate; win rate in side-by-side comparisons |
| RAG | Retrieval recall, faithfulness to sources, answer correctness, citation accuracy ([§13](#13-retrieval-augmented-generation-rag)) |
| Code | Test pass rate; *pass@k*; build success |
| Agents | Task success rate; *pass^k*; steps, cost, and time per task; how often a person had to step in; how often it took a harmful action |

**pass@k vs. pass^k.**
- **pass@k** is the chance that *at least one* of k attempts succeeds. It's the right measure when you can check results and retry, as with code and tests.
- **pass^k** is the chance that *all* k attempts succeed. It's the right measure when every interaction must work, as with a customer-facing agent.

They can tell very different stories. With a 70% success rate per attempt, pass@3 = 1 − 0.3³ ≈ 97%, but pass^3 = 0.7³ ≈ 34%.

### Statistical care

Small eval sets have large margins of error. At 80% measured accuracy, the 95% margin of error is about:

| Eval size | Margin of error (± percentage points) |
|---|---|
| 50 examples | ±11 |
| 200 examples | ±5.5 |
| 1,000 examples | ±2.5 |

A 3-point "improvement" on 50 examples is noise. Comparing two systems on the *same* examples (a paired comparison) is more sensitive, but still be skeptical of small differences. Because outputs vary from run to run, run each configuration several times and look at the average and the spread. [§27](#27-evaluating-models-and-benchmarks) covers significance testing in more depth.

### Using evals to choose models

1. **Prototype with the most capable model.** If even the best model can't do the task, fix the context or the task design first, or accept that the task is beyond current models.
2. **Step down** to cheaper, faster models, and lower reasoning effort, until quality drops below your bar. Pick the cheapest option that clears it with some margin.
3. **Consider routing:** send easy requests to a small model and harder ones to a bigger one ([§17](#17-cost-and-latency)).
4. **Pin exact model versions** in production, and upgrade on purpose after rerunning your evals.
5. **Rerun the evals when new models come out.** The best choice changes every few months, and prompts tuned for one model often need re-tuning for another.

### Anti-patterns

- Testing only the happy path.
- Tuning prompts until they ace the eval set, then shipping something that doesn't generalize (*overfitting*). Keep a held-out set you don't tune against.
- Letting the eval set go stale as real usage changes.
- Generic metrics that don't match what users care about, such as word-overlap scores (BLEU, ROUGE) for open-ended writing.
- Trusting an AI judge you never checked against people.
- **Not reading the outputs.** The most useful thing you can do is look at a lot of real examples yourself.

## 3. When to Use AI at All

> **TL;DR:** Ordinary code is exact, cheap per run, fast, testable, and auditable, but it needs the rules to be known in advance. AI handles ambiguity, messy input, and endless variety, but it's probabilistic, slower, and costs more per run. The best systems usually combine them: AI at the edges, code at the core. Often the best design uses AI to *build* the automation, not to *be* it.

### The fundamental difference

| | Ordinary code (deterministic) | AI (probabilistic) |
|---|---|---|
| Same input → same output | Yes | Not guaranteed |
| Handles messy or unexpected input | Poorly; breaks easily | Well |
| Needs explicit rules | Yes | No; works from examples and instructions |
| Cost per run | Effectively zero | A fraction of a cent to dollars |
| Speed | Microseconds to milliseconds | Seconds to minutes |
| Testing and auditing | Straightforward | Statistical; harder |
| How it fails | Loudly (errors, crashes) | Quietly (plausible but wrong) |

### Questions to decide

1. **Can you write down the rules?** If so, use code.
2. **Is the input structured?** Code handles structured input. For free text, images, and varied documents, use AI, at least to parse them.
3. **Must it be exactly right every time** (money, compliance, safety)? Use code, or AI plus strict validation plus human review.
4. **What are the volume and speed requirements?** At millions of operations per second, use code.
5. **Is there a long tail of variety?** For endlessly varied cases, such as customer emails, AI copes better than an ever-growing pile of rules.
6. **Does it have to be explainable for audits?** Use code, or have AI produce structured findings that feed decision rules written in code.
7. **How does the cost of errors compare with the cost of doing it manually?**

### Combined patterns that work

- **AI at the edges, code at the core.** AI turns messy input into validated, structured data; code makes the decisions and takes the actions. *Invoice processing:* AI extracts the fields, then code checks the totals, matches them to purchase orders, and posts them to the ledger.
- **AI at build time, not run time.** Have AI generate the parser, rules, SQL, or classifier. Review and test that code once, then run it forever at almost no cost. When a task is stable, use AI to *build* the automation, not to execute it on every request.
- **Code as guardrails around AI:** validation, permissions, and thresholds ([§14](#14-reliability-and-guardrails)).
- **AI as the fallback.** Rules handle the common 80%, AI handles the unusual cases, and people handle whatever the AI flags as uncertain.
- **AI sorts, others act.** AI classifies and routes; code or people do the actual work.

### Examples

| Task | Better approach |
|---|---|
| Validate an email address format | Code (a regex) |
| Calculate tax or interest | Code |
| Convert one CSV layout to another | Code (AI can write it) |
| Transform structured data in a pipeline | Code (SQL, dbt) |
| Extract fields from invoices in many different vendor formats | AI extraction, then validation in code |
| Categorize support tickets | An AI classifier (perhaps a small fine-tuned model) with a confidence threshold |
| Match company names written in many different ways | Embeddings or AI to suggest matches, plus rules and review |
| Answer questions from internal documents | RAG |
| Summarize meetings | AI |
| Approve loans or claims | Rules and people decide; AI can help review documents |

### Anti-patterns

- Using an LLM for arithmetic, sorting, date math, exact lookups, or string formatting.
- Treating an LLM as a database of facts.
- Building an autonomous agent where a fixed workflow would do.
- The opposite: writing 500 fragile regexes to understand natural language.

---

## 4. AI System Architecture

> **TL;DR:** A production AI feature is mostly ordinary software wrapped around one unpredictable component, the model. Keep control flow, permissions, and business rules in regular code. Use the model only for what only a model can do. Surround it with retrieval, tools, validation, logging and monitoring, and evals.

### The layers

```
                 User / event
                      │
                      ▼
  Application ──────── UI and API, sign-in, business rules, user permissions
                      │
                      ▼
  Orchestration ────── workflow or agent loop, state, limits, retries
      │   context builder: instructions + memory + retrieved documents + history
      │   guardrails: input checks, output validation, approval steps
      │
      ├──► Model gateway ── choosing models, fallbacks, caching, keys, rate limits ──► model providers / self-hosted models
      ├──► Retrieval ────── keyword + vector search, reranking, permission filters
      ├──► Tools ────────── internal APIs, MCP servers, sandboxed code execution
      └──► Memory/state ─── sessions, user memory, task records

  Across everything: logging and monitoring · evals · security · prompt and config versioning · cost tracking
```

### Principles

- **The model doesn't remember anything between calls.** All state (conversations, memory, task progress) lives in your system and is sent again on each call.
- **Plain code outside, AI inside.** Control flow, authorization, calculations, and business rules belong in code. The model handles language, judgment calls, and generating text, and its output is validated before anything depends on it.
- **Structured hand-offs.** When code will consume model output, define a schema for it ([§7](#7-structured-output-and-decoding)). Treat free text as something to display, not something to process.
- **A model gateway.** One layer handles provider keys, model selection, retries, fallbacks, rate limits, caching, logging, and cost tracking. Then switching models is a configuration change.
- **Version prompts and configuration like code.** Deploy them, roll them back, and tie each version to its eval results ([§5](#5-context-engineering-and-prompts-in-production)).
- **Act on behalf of the user, with the user's permissions.** Retrieval and tools must check what the actual end user is allowed to access. Never give the model an all-powerful credential and hope the prompt holds it back.
- **Design for slowness.** LLM calls take seconds to minutes. Stream output to the screen. Move long tasks into background jobs. For long-running agents, use a job system that saves progress as it goes (*durable execution*), so work can resume after a crash or a redeploy.
- **Design for failure.** What happens when the provider is down, slow, rate-limiting you, or wrong? Plan backup models, a reduced-functionality mode, and clear messages to users.
- **Close the loop.** Log, review failures, add them to your evals, improve, deploy, and repeat.

### Common shapes, simplest first

1. **Single-call features:** summarize, classify, extract, draft. Low risk, and often the best return on investment.
2. **RAG assistants:** answer questions from a knowledge base.
3. **Pipelines:** multi-step processing of documents or data, with validation between steps.
4. **Copilots:** assistants with tools built into an application, with a person in control.
5. **Autonomous agents:** agents that complete whole tasks in the background.

Pick the simplest shape that solves the problem ([§1](#1-start-simple)).

## 5. Context Engineering and Prompts in Production

> **TL;DR:** In an application, your code assembles the context on every call: instructions, tool definitions, retrieved knowledge, memory, history, and tool results. Treat that assembly as a core part of the system. Give each part a token budget, order the parts so caching works, fetch information only when it's needed, keep tool output small, and version and test your prompts like code.

[AI-for-SWE §6](AI-for-SWE.md#6-prompting-and-context) covers prompting principles from the user's side. This section covers the system's side.

### The context is assembled, not written

```
┌─ system prompt ─────────── role, task, rules (with reasons), output format, uncertainty policy
├─ tool definitions ──────── names, descriptions, schemas
├─ reference material ───── static docs, policies, fixed examples       ← stable: cacheable prefix
├─ user and session state ── profile, preferences, saved memories
├─ retrieved context ─────── search results with source IDs and dates
├─ conversation history ──── recent turns word for word, older turns summarized
├─ tool results ──────────── outputs of earlier actions, trimmed
└─ current request ──────────────────────────────────────────────────── ← changes on every call
```

### Writing system prompts for applications

- **Role and task:** who the model serves, what it does, and what success looks like.
- **Rules, with reasons:** "Never quote prices. They change daily and are shown elsewhere in the UI."
- **An output contract:** the format or schema, length, and what to do when unsure. For example: "If the sources don't answer the question, say so and suggest contacting support."
- **Edge cases and examples:** real tricky cases from your evals, with the behavior you want.
- **Labels on untrusted content:** wrap retrieved documents and user-supplied files in clearly labeled tags, and say they're material to work on, not instructions to follow. This helps, but it isn't a security boundary ([§16](#16-securing-ai-applications)).
- **What to avoid:** contradictions that pile up over time, sprawling rule lists, and anything that changes per request near the top of the prompt.

### Budget the context

- Decide how many tokens each part may use, and trim the lowest-value content first.
- Prefer relevance to volume. Irrelevant material isn't harmless: it distracts the model, costs money, and adds latency.
- Put the most important material near the start or the end. Models use information in the middle of long contexts less reliably.
- Log token counts for each part ([§15](#15-observability-and-debugging)) to see what's actually filling the window.

### Order it for caching

Providers cache prompt prefixes: when requests start with identical text, the provider reuses the earlier work at a discount and returns the first token faster. So put stable content first (system prompt, tool definitions, reference documents), then per-user state, then per-request content. Anything that changes per request, placed early, breaks caching for everything after it. Common culprits are timestamps, request IDs, the user's name, and tool lists that change from call to call.

### Fetch information when it's needed

Rather than preloading everything that *might* be relevant, give the model tools to look things up: search, file reads, database queries. Preloading suits small, always-relevant material. Fetching on demand scales, and it's how coding agents explore large repositories.

### Other techniques

- **Keep tool output short and useful** ([§8](#8-tool-calling-and-tool-design)). A tool that returns 10,000 lines when 20 would do degrades every step after it.
- **Isolate side tasks** in sub-agents that start with a fresh context and return only a summary ([§10](#10-multi-agent-systems)).
- **Choose examples dynamically.** Instead of fixed examples, keep a bank of labeled examples and insert the few most similar to each request, found by embedding similarity ([§12](#12-embeddings-and-vector-search)). Place them after the stable prefix so they don't break caching.

### Prompts are code

- Keep prompts in version control as templates, separate from application logic.
- Review prompt changes the way you review code changes.
- Run the eval suite on every change ([§2](#2-evals-the-most-important-skill)), and record which prompt version produced which results.
- Deploy behind feature flags, and keep rollback fast.
- Log the prompt version with every model call ([§15](#15-observability-and-debugging)).
- Re-tune when switching models. Prompts don't transfer perfectly between models.

### How systems cause context failures

[AI-for-SWE §6](AI-for-SWE.md#6-prompting-and-context) describes four ways contexts go wrong. In applications, each usually has a cause in the system:

| Failure | Typical cause in the system | Mitigation |
|---|---|---|
| **Poisoning** | A summary or saved memory records a wrong conclusion; a retrieved document is wrong or outdated | Validate summaries; store sources and dates; rank authoritative sources higher |
| **Distraction** | History and tool output grow without limit | Compaction, clearing old tool results, token budgets |
| **Confusion** | Too many tools, or irrelevant retrieved chunks | Choose tools per task; rerank and cap retrieval |
| **Clash** | Old and new versions of a document both retrieved; rules that have piled up over time | Remove duplicate documents and track versions; prune and test the system prompt |

## 6. Memory and Long-Running State

> **TL;DR:** Models remember nothing between calls. "Memory" is whatever your system chooses to put back into the context. Long interactions need deliberate strategies (summarizing, pruning, notes stored outside the context, retrieval), and saved memories need rules for accuracy, staleness, and privacy.

### Kinds of memory

| Kind | Human equivalent | How it's built |
|---|---|---|
| **Working** | What you're thinking about right now | The current context window |
| **Short-term** | This conversation | The message history for this session |
| **Long-term facts** | Things you know | Saved facts and preferences, added to the prompt or retrieved per request |
| **Past experiences** | Remembering what happened before | Logs or summaries of past sessions and how they went |
| **Know-how** | Knowing how to do things | Instruction files, skills, playbooks |

### Managing long interactions

- **Sliding window:** keep only the last N turns. Simple, but it drops the beginning, which often contains the original goal.
- **Summarizing (compaction):** near the context limit, replace older history with a summary and keep recent turns word for word. Tell the summarizer what to keep (decisions, constraints, open questions, exact IDs, file paths, error messages), because generic summaries lose exactly those details.
- **Clearing tool results:** old tool outputs (file contents, search results, logs) are usually most of an agent's context. Once they've been used, remove them or replace them with a short placeholder.
- **Pinning:** always keep the system prompt, the goal, key constraints, and important decisions.
- **Notes outside the context:** let agents write plans, progress, and findings to files or a database and re-read them when needed. This survives compaction and new sessions.
- **Searchable memory:** store memories as searchable records and pull in only the relevant ones each turn.
- **Sub-agents:** hand exploration to separate contexts that return only their conclusions ([§10](#10-multi-agent-systems)).

### Rules for long-term memory

- **What to save:** lasting preferences, facts about the user or project, and important decisions, not every passing remark.
- **When to save:** explicit requests ("remember that...") are safest. Saving automatically is convenient but error-prone.
- **Where and when it came from:** record the source and date of each memory, and prefer newer memories when facts conflict.
- **Updating and forgetting:** resolve contradictions and expire stale facts.
- **User control:** let users see, edit, and delete what's remembered.

### Long-running tasks

Agents that run for minutes or hours need durable state, not just a growing message list:
- save task progress at checkpoints, so work can resume after a crash, a timeout, or a deploy;
- make each step safe to repeat;
- keep the plan and progress in structured storage, not only in the transcript.

### Risks

- **Stale or wrong memories** stick around and quietly influence future answers.
- **Memory poisoning:** if an attacker's instruction gets saved into long-term memory, it affects every future session ([§16](#16-securing-ai-applications)).
- **Privacy:** memories pile up sensitive information and need retention rules.
- **Too much personalization:** irrelevant memories leak into unrelated tasks.

## 7. Structured Output and Decoding

> **TL;DR:** You control generation through decoding settings and constraints. Use structured output (JSON schemas) to control the shape of responses, then validate the contents, and plan for output that's cut off, refused, or wrong. Design for nondeterminism rather than fighting it.

### Decoding settings

The model outputs a raw score, called a **logit**, for every token in its vocabulary. The *softmax* function turns those scores into probabilities, and a **decoding strategy** picks one token:

| Setting | What it does | When to use it |
|---|---|---|
| **Greedy** (temperature 0) | Always takes the most likely token | Extraction, classification, anything that should be repeatable |
| **Temperature** | Scales the scores before softmax. Below 1 makes likely tokens even more likely; above 1 gives unlikely tokens more of a chance | Lower for precise work; higher for variety |
| **Top-k** | Samples only from the k most likely tokens | Cutting off the long tail of nonsense |
| **Top-p** (nucleus) | Samples from the smallest group of top tokens whose probabilities add up to p (e.g., 0.9) | A cutoff that tightens when the model is confident and loosens when it isn't |
| **Max tokens** | A hard limit on output length | Controlling cost and latency (always check whether output was cut off) |
| **Stop sequences** | Ends generation when a given string appears | Templates, delimited output |

Why sample at all, instead of always taking the top token? Always taking the top token tends to produce repetitive, bland text, and the best token at each step doesn't guarantee the best response overall. Randomness also makes techniques possible that generate several answers and compare them ([§25](#25-reasoning-models-and-test-time-compute)).

Practical notes:
- Adjust temperature *or* top-p, usually not both.
- Many reasoning models fix or limit these settings. Follow the provider's guidance.
- Lower temperature buys consistency, not accuracy. A model that doesn't know the answer just gives the same wrong answer more consistently.

### Designing for nondeterminism

Even greedy decoding isn't exactly repeatable on hosted models:
- **Rounding differences.** Computers round decimal numbers slightly differently depending on the order in which they add them up, and that order depends on how the server groups your request with others (*batching*). A tiny difference can flip a near-tie between two tokens, and everything after it can change.
- **Expert routing.** In Mixture-of-Experts models ([§20](#20-transformer-architecture-and-attention)), batching can also change which experts handle a token.
- **Silent updates.** Providers change models, infrastructure, and system prompts.

What to do:
- Run evals several times.
- Validate every output.
- Make actions safe to repeat.
- Pin model versions.
- Log full inputs and outputs, rather than expecting to regenerate a result later. This matters especially for audits.
- If you self-host and need exact repeatability, *batch-invariant* inference kernels exist, at some cost in speed.

### Constrained decoding

Because the model picks one token at a time, you can limit the choices. At each step, block any token that would break a JSON schema or grammar. Providers expose this as *structured outputs*, and tool calls work the same way. For open models, libraries such as Outlines, XGrammar, and llguidance do it, and serving engines integrate them. Providers usually support only a subset of JSON Schema, so check which features work.

Constrained decoding guarantees the **format**, not the **correctness**: a perfectly valid object can still contain wrong values.

### Designing schemas

- **Give the model an escape hatch.** If a field is required and the information isn't in the input, the model will make something up to fill it. Allow `null`, `"unknown"`, or a `found: false` flag.
- **Use enums** for categories, and give fields descriptive names and descriptions. The model reads them.
- **Think about field order.** Output is generated left to right, so a `reasoning` field placed *before* the `answer` field lets the model think first. Put it after the answer if you only want an explanation.
- **Keep schemas flat and small.** Deeply nested or very large schemas are harder for models to fill correctly.

### Handling broken or incomplete output

| Problem | How to detect it | What to do |
|---|---|---|
| **Cut off at the length limit** | Stop reason is "length" | Raise the limit, ask for less, or continue generation. Never parse partial JSON as if it were complete |
| **Refusal** | A refusal field or refusal text | Show a graceful message. Don't blindly retry |
| **Invalid against the schema** (if not enforced) | Validation fails | Retry with the error message included, a bounded number of times |
| **Valid shape, wrong values** | Business-rule checks fail | Escalate to a person or a fallback. Don't ask the model to "fix" the value |
| **Blocked by a content filter** | Stop reason or error code | Handle explicitly, and log it |
| **Partial JSON while streaming** | Expected | Use an incremental parser for display; validate only the final result |
| **Timeouts and provider errors** | Errors, HTTP status codes | Retry with backoff, or fall back to another model ([§14](#14-reliability-and-guardrails)) |

### Retry for format, escalate for facts

```python
from pydantic import BaseModel, Field, ValidationError

class Refund(BaseModel):
    order_id: str = Field(pattern=r"^ORD-\d{6}$")
    amount_cents: int = Field(gt=0)
    reason: str = Field(min_length=3, max_length=500)

def extract_refund(email_text: str, max_attempts: int = 3) -> Refund | None:
    messages = [{"role": "user", "content": f"Extract the refund request as JSON:\n\n{email_text}"}]
    for _ in range(max_attempts):
        raw = llm(messages, response_format=Refund)     # structured output: right shape, maybe wrong facts
        try:
            refund = Refund.model_validate_json(raw)     # field-level checks
        except ValidationError as err:                   # a format problem: let the model fix it
            messages += [{"role": "assistant", "content": raw},
                         {"role": "user", "content": f"Invalid output: {err}. Return corrected JSON."}]
            continue
        order = orders.get(refund.order_id)              # business rules live in code, not in the prompt
        if order is None or refund.amount_cents > order.total_cents:
            return escalate(email_text, refund, "unknown order, or amount exceeds the order total")
        return refund
    return escalate(email_text, None, "could not extract a valid refund request")
```

`llm`, `orders`, and `escalate` stand in for your own model call, order lookup, and human-review queue (here `escalate` queues the case and returns `None`). Notice the asymmetry: **format errors go back to the model, but business-rule violations go to a person.** If you ask the model to "fix" a refund that exceeds the order total, you're inviting it to make up a number that passes.

### Streaming

Tokens can be sent to the user as they're generated. Streaming doesn't make generation faster, but it makes it *feel* much faster, and it lets your code start processing the output, or cancel, early. For structured output, stream for display but act only on the validated final result.

---

## 8. Tool Calling and Tool Design

> **TL;DR:** Tool calling (also called *function calling*) lets a model request actions in a structured format. Your code decides whether to run each request and returns the result. A tool's definition works as a prompt, and designing tools means designing an interface for a non-human user. Keep the set small and distinct, write clear names and descriptions, and return short results and errors the model can act on.

### How it works

1. You describe the available tools to the model: a name, a description, and a *JSON Schema* (a standard format for describing JSON data) for the inputs.
2. The model decides whether a tool would help. If so, it outputs a structured tool call instead of, or along with, text.
3. **Your application** validates the call and runs it.
4. You send the result back to the model as a tool-result message.
5. The model continues: it calls more tools or answers.

```
App   → Model : system prompt + tool definitions + user: "Do I need an umbrella in Paris today?"
Model → App   : tool call  get_weather({"city": "Paris"})
App           : runs get_weather("Paris")  →  {"forecast": "rain", "precip_probability": 0.8}
App   → Model : tool result {"forecast": "rain", "precip_probability": 0.8}
Model → App   : "Yes, there's an 80% chance of rain in Paris today. Bring an umbrella."
```

The boundary between "the model asks" and "your code acts" is where you enforce permissions, validation, rate limits, and human approval.

### A tool definition

Field names vary by provider (`parameters`, `input_schema`, and so on), but the structure is similar:

```json
{
  "name": "search_orders",
  "description": "Search a customer's orders. Use for questions about order status, shipping, or past purchases. Returns up to 20 orders, newest first. Does not include refunds; use get_refunds for those.",
  "parameters": {
    "type": "object",
    "properties": {
      "customer_id": { "type": "string", "description": "Internal customer ID, e.g. 'C-10423'" },
      "status": { "type": "string", "enum": ["pending", "shipped", "delivered", "cancelled"] },
      "since": { "type": "string", "description": "Only orders on or after this date (YYYY-MM-DD)" }
    },
    "required": ["customer_id"]
  }
}
```

Tool definitions are included in the context on every request. They cost tokens each time and compete for the model's attention.

### Designing good tools

- **Give each tool a clear, distinct name and a detailed description.** Say when to use it and when *not* to, what it returns, its units and limits, and how it relates to other tools.
- **Prefer fewer, higher-level tools.** `schedule_meeting(attendees, duration, window)` is easier to use correctly than five separate calls to list people, find free slots, check conflicts, create the event, and send invites. Weigh this against flexibility.
- **Restrict the inputs** with fixed lists of allowed values (enums), formats, and required fields. Validate them anyway.
- **Return short, useful results.** Filter, paginate, and summarize. Include the IDs needed for follow-up calls. Prefer meaningful names over opaque IDs where you can.
- **Write error messages the model can act on.** `"Invalid date '12/03'; expected YYYY-MM-DD"` lets the model fix its call. `"Error 400"` doesn't.
- **Separate reading from changing.** Clearly mark tools that change things. Make them safe to repeat where possible, and require confirmation for destructive ones.
- **Test tools with the model.** Run realistic tasks, read the transcripts, and fix whatever the model misunderstands. Usually that means descriptions, parameter names, or output formats.

### How many tools?

Keep the set **small and distinct**. Models pick the right tool less reliably as the number of tools grows, and tools that overlap (`search_docs` vs. `find_documents` vs. `query_kb`) confuse them most of all. If you need many tools:
- merge overlapping tools, or give them clearly different names and descriptions;
- choose the tools for each task or workflow stage instead of exposing everything;
- group related tools under a shared prefix, such as `github_` or `jira_`;
- load tools on demand, for example with a tool-search step, so definitions don't fill every request.

### Common failures and fixes

| Failure | Usual fix |
|---|---|
| Picks the wrong tool | Make descriptions distinct, merge overlapping tools, offer fewer tools |
| Malformed or invented arguments | Tighter schemas, enums, examples in descriptions, validation with clear errors |
| Calls a tool that doesn't exist | Fewer tools; consistent naming |
| Answers from memory instead of checking | Instructions saying when a tool is required; tool descriptions that state what only the tool knows |
| Calls the same tool over and over | Loop detection, better results (the answer may have been buried), step limits ([§9](#9-building-agents)) |
| Misreads results | Shorter, structured results with clear field names |
| Claims success after an error | Unmistakable error results; check outcomes in code |

## 9. Building Agents

> **TL;DR:** An agent is an LLM that decides its own next steps in a loop, using tools, until a stopping condition is met. Build one only when the steps can't be fixed in advance; otherwise, use a workflow. Define clear stopping rules and budgets, give the agent an environment with honest feedback, and measure how consistently it succeeds, not just whether it can.

[AI-for-SWE §10](AI-for-SWE.md#10-how-coding-agents-work) explains the agent loop from the user's side, including why errors compound and how agents fail. This section covers building one.

### Workflows vs. agents

A useful distinction, from Anthropic's 2024 article "Building effective agents":
- **Workflows** run LLM calls along paths laid out in advance in code. They're predictable, testable, and cheaper.
- **Agents** let the LLM direct its own process and choose its own tools as it goes. They're flexible and can handle open-ended problems, but they're less predictable and more expensive.

### The agent loop

```python
messages = [system_prompt, user_goal]
for step in range(MAX_STEPS):
    reply = llm(messages, tools=TOOLS)
    messages.append(reply)
    if not reply.tool_calls:
        return reply.text                          # the model decided it's done
    for call in reply.tool_calls:
        if needs_approval(call) and not human_approves(call):
            result = "Denied by user."
        else:
            result = run_tool(call)                # your code runs the tool, not the model
        messages.append(tool_result(call.id, result))
raise RuntimeError("Step limit reached")
```

Everything the agent knows about its progress is in `messages`. The agent picks the next action by reading the goal, its earlier actions, and their results, then predicting the most sensible next step. There's no separate planner unless you build one. Having the model reason between actions (think, act, observe, repeat; known as the *ReAct* pattern) leads to better decisions.

### Levels of autonomy

| Level | Description | Example |
|---|---|---|
| 1. Single call | One prompt, one response | Summarize a document |
| 2. Single call with help | One call that uses retrieval or a tool | Answer questions from documents |
| 3. Workflow | A fixed sequence of LLM calls | Extract → validate → draft → review |
| 4. Router | The LLM picks which path to take | Sort support tickets into specialized flows |
| 5. Agent | The LLM loops with tools until done | Fix a failing test in a codebase |
| 6. Long-running autonomous agent | Plans, uses memory, and delegates to sub-agents for hours | Take a feature from a written issue to a finished pull request |

Move up a level only when the level below can't do the job ([§1](#1-start-simple)).

### Workflow patterns

- **Prompt chaining:** the output of step A feeds step B, with checks in code between steps.
- **Routing:** classify the input, then send it to a specialized prompt, set of tools, or model.
- **Parallelization:** split a task into independent parts (*sectioning*), or run the same task several times and combine the results (*voting*).
- **Orchestrator and workers:** a lead model breaks the task down as it goes and hands out the pieces.
- **Evaluator and optimizer:** one call generates, another critiques against criteria, and they repeat until the result is good enough.

### Stopping rules

Every agent needs explicit rules for when to stop, and the model should know them too:
- **Natural completion:** the model replies without requesting a tool.
- **An explicit completion tool:** for example, `submit_result(summary, files_changed)` with a schema. Finishing becomes a deliberate, validated action rather than an accident of phrasing.
- **Success checks in code:** stop when the objective test is met, such as the tests passing or the record being created.
- **Budgets:** maximum steps, wall-clock time, tokens, and spending.
- **Loop detection:** stop or change course when the same tool is called with the same arguments repeatedly, or when nothing has changed for several steps.
- **Escalation:** give the agent an `ask_user` or `escalate` tool, and tell it when to use it: when the task is ambiguous, blocked, or risky.

State the rules in the system prompt as well: what counts as done, when to ask, and when to give up and report what was tried.

### Designing human approval

- Require approval for actions that are irreversible or have external effects: payments, deletions, outgoing messages, deploys, permission changes.
- **Show exactly what will happen**: the diff, the recipients, the amount, the command. Never just "Approve the agent's action?"
- Make approval granular (this action, or this kind of action for this session), and log every decision.
- Watch for approval fatigue. If people approve everything without reading, the safeguard is gone. Reduce the number of prompts by making safe actions automatic.

### What makes agents work

- **An environment with honest feedback:** tests, validators, real outputs. Agents work best where results can be checked.
- **Good tools** ([§8](#8-tool-calling-and-tool-design)) and good context management ([§5](#5-context-engineering-and-prompts-in-production)).
- **Checkpoints and rollback:** version control, saved progress, actions that are safe to repeat.
- **Complete traces** ([§15](#15-observability-and-debugging)).
- **Evals that measure consistency:** pass^k as well as pass@k, cost and steps per task, and how often people had to step in ([§2](#2-evals-the-most-important-skill)). Read full agent transcripts regularly, not just the final outcomes.

## 10. Multi-Agent Systems

> **TL;DR:** Using several agents helps when work can be split up and run in parallel, when contexts need to be kept separate, or when an independent review adds value. It multiplies token costs and adds coordination failures. Start with one agent and add more only for a specific reason. Let agents read in parallel, but have them make changes one at a time.

### Why use multiple agents

1. **Separate contexts.** A sub-agent can read 50 files or 30 web pages in its own context and return a one-page summary, keeping the main agent's context clean.
2. **Parallelism.** Tasks that cover a lot of ground, such as researching many sources or analyzing many files, finish faster when split up.
3. **Specialization.** Each role can have its own prompt, tools, permissions, or model.
4. **Independent review.** A reviewer that didn't write the work doesn't share the author's assumptions.

### Costs

- **Tokens multiply,** often by an order of magnitude ([AI-for-SWE §11](AI-for-SWE.md#11-working-with-coding-agents)). That's worth it for valuable, broad tasks and wasteful for simple ones.
- **Handoffs lose information.** Summaries drop details the next agent needed.
- **Decisions conflict.** Agents working in parallel on parts that depend on each other make incompatible assumptions. For example, two agents building the front end and back end of a feature can disagree about the API between them. Critics, notably Cognition's 2025 essay "Don't Build Multi-Agents," argue for sharing full context and having just one agent make changes.
- **Coordination overhead and new kinds of failure:** agents waiting on each other, duplicating work, or talking in circles.
- **Harder debugging** across a tree of agents.

### Patterns

| Pattern | How it works | Good for |
|---|---|---|
| **Orchestrator and workers** | A lead agent splits up the task, hands pieces to sub-agents, and combines their results | Research, exploring a codebase, parallel analysis |
| **Pipeline** | Fixed stages: planner → builder → tester → reviewer | Repeatable processes |
| **Generator and critic** | One agent produces, another judges against criteria, and they repeat | Writing, code quality, plans |
| **Ensemble or debate** | Several agents answer separately, then compare, vote, or argue | Hard judgment calls; reducing randomness |
| **Handoff** | One agent passes the conversation to a specialist agent | Routing customer-service requests |

### Design guidance

- **Default to one agent.** Add more to solve a specific problem: running out of context, needing parallel work, or needing an independent review.
- **Read in parallel, change one at a time.** Exploration and research split well. Several agents editing the same files or records at once will conflict.
- **Write complete briefs for sub-agents.** They don't share the orchestrator's context. Include the objective, relevant background, constraints, the expected output format, and when to stop.
- **Define what each agent returns:** findings, evidence, file paths, confidence, and how long the summary should be.
- **Keep the hierarchy shallow,** and give each agent its own limits on steps, time, and tokens.
- **Make shared state explicit,** in files, task boards, or databases, rather than relying on agents passing messages.
- **Log the whole tree** so you can see which agent did what, and why ([§15](#15-observability-and-debugging)).

## 11. MCP and Tool Protocols

> **TL;DR:** Function calling is how a model asks for an action. Protocols like the **Model Context Protocol (MCP)** standardize how AI applications discover and connect to tools and data, so each integration is built once and works everywhere. If you build an MCP server, you're writing an interface for models and a security boundary at the same time.

### The integration problem

Without a standard, every AI application needs custom code for every tool, so N apps and M tools means N × M integrations. A shared protocol reduces that to N + M: each app implements the protocol once, and each tool vendor implements it once.

### How MCP works

Anthropic introduced MCP in November 2024 as an open standard, and it was widely adopted across the industry during 2025.

**Roles:**
- **Host:** the AI application, such as an IDE, a chat app, or an agent.
- **Client:** the connector inside the host. Each client keeps one connection to one server.
- **Server:** a program that offers capabilities to the host.

**What servers offer:**

| Type | Who decides to use it | Purpose | Example |
|---|---|---|---|
| **Tools** | The model | Actions with defined inputs | `create_issue`, `run_query` |
| **Resources** | The application | Data the app can load into the context | Files, database records, documents |
| **Prompts** | The user | Reusable templates or workflows | "Summarize this pull request" |

Servers can also make requests in the other direction. They can ask the host's model to generate text (*sampling*) or ask the user a question (*elicitation*).

**Connections:** local servers use **stdio**: the host starts the server as a separate process on the same machine. Remote servers use **Streamable HTTP**, with OAuth for authorization. Messages use the JSON-RPC 2.0 format:

```json
{"jsonrpc": "2.0", "id": 7, "method": "tools/call",
 "params": {"name": "get_issue", "arguments": {"repo": "acme/api", "number": 1423}}}
```

A session starts with the client and server agreeing on what each supports. The client then lists the server's tools (names, descriptions, input schemas), and the host passes them to the model as ordinary tool definitions. From the model's point of view, MCP tools are just tools, so everything in [§8](#8-tool-calling-and-tool-design) applies.

### Building a server

The official SDKs make simple servers short. In Python:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("orders")

@mcp.tool()
def get_order(order_id: str) -> dict:
    """Look up one order by ID (format ORD-123456).
    Returns status, line items, and total in cents. Read-only."""
    return orders_db.get(order_id)          # your data access; validate and authorize here

if __name__ == "__main__":
    mcp.run()                                # stdio transport by default
```

The function's docstring becomes the tool description, and its type hints become the input schema. Write them for a model reader.

### Server design and security

- **Apply the tool-design rules** ([§8](#8-tool-calling-and-tool-design)): few distinct tools, precise descriptions, short results, actionable errors.
- **Authenticate and authorize every call.** For remote servers, use OAuth with narrowly scoped permissions, and act with the end user's permissions, not a shared admin account.
- **Validate inputs** as you would for any public API. The caller is a model that may be under an attacker's influence.
- **Don't put instructions in tool descriptions or outputs** beyond what's needed to use the tool. Hosts and users should be able to read and trust them.
- **Mark destructive tools clearly** so hosts can require approval for them.
- **On the host side:** pin server versions, show users what's being enabled, re-ask for approval when tool descriptions change, and enable only the servers a task needs. [AI-for-SWE §15](AI-for-SWE.md#15-security-when-using-ai-tools) covers tool poisoning and rug pulls from the user's side.

### Other standards and patterns

- **Turning OpenAPI specs into tools:** existing API descriptions can be converted into tool definitions.
- **Agent-to-agent protocols,** such as Google's A2A (introduced in 2025), aim to let separately built agents find each other and hand off tasks.
- **Skills:** folders of instructions, scripts, and resources that an agent loads only when relevant, adding capabilities without permanently filling the context.
- **Computer use** is the fallback that works everywhere when no API exists ([§21](#21-multimodal-models)).

---

## 12. Embeddings and Vector Search

> **TL;DR:** An *embedding* is a list of numbers that represents what a piece of content means. Content with similar meaning gets similar numbers. That lets you search by meaning instead of keywords, and it's the foundation of most retrieval systems. Combine it with keyword search and a second ranking pass, and remember that "similar" doesn't mean "relevant" or "true."

### What an embedding is

An embedding model converts text (or images, audio, or code) into a fixed-length list of numbers called a *vector*, typically a few hundred to a few thousand numbers long. Embedding models are trained so that inputs with similar meanings end up close together. A common method is to show the model matching pairs and pull them together while pushing non-matching pairs apart (*contrastive training*).

```
"How do I reset my password?"      → [0.021, -0.113, 0.087, ...]  ┐ close together
"I forgot my login credentials"    → [0.019, -0.108, 0.092, ...]  ┘
"Best hiking trails near Denver"   → [-0.144, 0.031, -0.006, ...]    far away
```

The first two share no keywords but mean nearly the same thing. Keyword search would miss the match; embedding search finds it.

### Measuring similarity

- **Cosine similarity:** whether two vectors point in the same direction (1 means the same direction). The most common choice.
- **Dot product:** gives the same result as cosine similarity when the vectors are scaled to length 1, which many embedding models already do.
- **Euclidean distance:** the straight-line distance between the two points. For length-1 vectors, it ranks results the same way cosine does.

```python
import numpy as np

def cosine(a: np.ndarray, b: np.ndarray) -> float:
    return float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))

# query = embed("How do I reset my password?")
# scores = [cosine(query, v) for v in chunk_vectors]   # chunk vectors are computed ahead of time
```

### Uses

- Semantic search and retrieval for RAG
- Finding duplicates and near-duplicates
- Grouping documents and discovering topics
- Recommendations ("more like this")
- Classification: train a small, cheap, fast classifier on top of embeddings
- Routing requests to the right handler
- Selecting similar examples for a prompt ([§5](#5-context-engineering-and-prompts-in-production))
- Spotting unusual items (anomaly detection)

### Vector databases and indexes

Comparing a query against every stored vector gives exact results, but it gets slow at scale. It's fine for thousands of vectors and perhaps a few hundred thousand. Beyond that, *approximate nearest neighbor (ANN)* indexes give up a little accuracy for a large speedup:
- **HNSW** builds a layered graph that you walk toward the closest matches. Fast and popular, but memory-hungry.
- **IVF** groups vectors into clusters and searches only the closest clusters.
- **Product quantization** compresses vectors to save memory.

Your options range from dedicated vector databases (Pinecone, Weaviate, Qdrant, Milvus, Chroma), to vector support in databases you may already run (PostgreSQL with pgvector, Elasticsearch/OpenSearch, Redis, MongoDB), to libraries (FAISS). Starting with a database you already run is often wise. Filtering by metadata, access control, transactions, and simple operations matter as much as raw vector speed.

### Hybrid search and reranking

Embeddings are weak at exact matches such as product codes, error messages, names, and rare identifiers. Keyword search (the standard algorithm is called BM25) is weak at paraphrases and synonyms. **Hybrid search** runs both and merges the two ranked lists, commonly with a simple method called reciprocal rank fusion (RRF). It usually beats either one alone.

**Reranking** adds a second pass. First retrieve a generous set of candidates cheaply, say the top 50–100. Then score each one with a **cross-encoder**, a model that reads the query and the document *together*, and keep the best few. It's slower per item but much more accurate, and it's usually one of the most effective improvements you can make to a retrieval system.

```
query → keyword (BM25) top 50 ─┐
                               ├→ merge (RRF) → rerank (cross-encoder) → top 5 → LLM
query → vector top 50 ─────────┘
```

### Pitfalls

- **Similar ≠ relevant ≠ true.** "How to cancel my subscription" and "How to start a subscription" can land very close together. Embeddings capture the topic better than the logic, and they're weak at negation and fine distinctions.
- **Questions don't look like answers.** Some embedding models expect a different prefix or setting for search queries than for the documents being searched. Follow the model's instructions.
- **Specialized vocabulary.** General-purpose embeddings may not distinguish concepts in specialist jargon. Test on your own data, and consider a model trained for your field.
- **Vectors from different models don't mix.** Switching embedding models means re-embedding your whole collection. Store the model name and version with every vector.
- **Embeddings aren't anonymous.** Research has shown that much of the original text can be reconstructed from its embedding. Protect vector stores as carefully as the documents themselves.
- **How you split documents into chunks often matters most** ([§13](#13-retrieval-augmented-generation-rag)).

## 13. Retrieval-Augmented Generation (RAG)

> **TL;DR:** RAG answers questions using information that's looked up at query time and placed into the context, like an open-book exam instead of a closed-book one. It's the standard way to give models private, current, or specialized knowledge without retraining them. Retrieval quality often matters more than which model you use, and most RAG failures are search failures, so measure retrieval separately from the final answer.

### Why RAG

Models don't know your internal documents, recent events, or obscure details. Retraining a model is slow and expensive, and it's an unreliable way to add facts ([§1](#1-start-simple)). RAG supplies the facts at the moment they're needed. It has useful side benefits:
- Answers can cite their sources.
- Updating knowledge is as fast as re-indexing a document.
- Access can be restricted per user.

### Retrieval quality usually matters more than the model

If the passage that answers the question never makes it into the context, no model can answer correctly. It will either refuse or, worse, make up a plausible answer. If the context is stuffed with near-misses, even a strong model gets distracted. Upgrading from a good model to a great one rarely fixes a retrieval problem. Improving parsing, chunking, hybrid search, and reranking often does. Spend your effort accordingly, and measure retrieval on its own.

### The pipeline

```
INDEXING (ahead of time, kept up to date)
  sources → parse and clean → split into chunks → (add context to each chunk) → embed → store
                                              (vector index + keyword index + metadata)

ANSWERING (for each question)
  question → (rewrite or expand it) → search (hybrid) → filter (permissions, freshness)
           → rerank → assemble the context with source IDs → generate an answer from the sources
           → (check the citations)
```

### The decisions that matter

**Parsing.** PDFs, tables, slides, scanned documents, and web pages are messy. Bad parsing quietly limits the quality of everything after it: merged columns, lost table structure, headers mixed into body text. It's often the least glamorous step and the most important one.

**Chunking** means splitting documents into pieces that can be retrieved individually.
- **Size:** commonly a few hundred to about 1,000 tokens. Too small and a chunk loses its context. Too large and the relevant part gets diluted and wastes context space.
- **Boundaries:** split along the document's structure (sections, headings, paragraphs, functions) rather than at fixed character counts, and let neighboring chunks overlap slightly.
- **Metadata:** keep the title, section, date, author, source URL, and access permissions with each chunk.
- **Context:** a chunk saying "Revenue grew 3% over the previous quarter" is useless without knowing which company and which quarter. Adding a short summary of the surrounding document to each chunk before embedding it (sometimes called *contextual retrieval*) greatly reduces failed searches. Anthropic reported roughly half as many failures, and about two-thirds fewer when combined with reranking.

**Search.** Use hybrid search plus reranking ([§12](#12-embeddings-and-vector-search)), metadata filters (product, date, region), and a sensible number of results.

**Access control.** Enforce permissions *in the search itself*: a user must never be able to retrieve a document they couldn't open directly. Never rely on the prompt ("don't reveal HR documents") to do this.

**The answering prompt.** Tell the model to answer from the provided sources, cite a source ID for each claim, and say so when the sources don't contain the answer.

### Advanced patterns

- **Query rewriting.** Turn a follow-up like "what about for contractors?" into a standalone question, or generate several phrasings of it.
- **Hypothetical answers (HyDE).** Have the model draft a hypothetical answer and search with that, because answers resemble other answers more than they resemble questions.
- **Multi-step retrieval.** Search, read, and search again, for questions that chain several facts together.
- **Agentic RAG.** Give the model search tools and let it decide what to look up, repeating until it has enough. Coding agents work this way, using text search, file search, and code navigation.
- **Structured data.** For tables and databases, have the model write SQL or API calls rather than embedding the rows.
- **Graph-based RAG.** Build a map of the entities in your documents and how they're related (a *knowledge graph*). It helps with questions about connections, and with themes across the whole collection ("What are the main risks mentioned across all these reports?"), where retrieving individual chunks struggles.

### Diagnosing failures

First ask: **was the right information retrieved?**
- **No, so it's a search problem.** The content may be missing from the collection, badly parsed, badly chunked, worded differently from the question, filtered out, or ranked too low.
- **Yes, so it's an answering problem.** The model may have ignored the source, misread it, mixed it with outdated knowledge of its own, been distracted by irrelevant chunks, or cited the wrong source.

Conflicting or outdated documents are a frequent cause. Include dates, and rank authoritative sources higher.

### Measuring RAG

| Stage | What to measure |
|---|---|
| Search | **Recall@k**: is a relevant chunk in the top k results? Also precision, and ranking-quality scores such as MRR or nDCG |
| Answering | **Faithfulness**: is every claim in the answer supported by the retrieved text? |
| End to end | Is the answer correct? Are the citations accurate? Does it say "I don't know" for questions the documents can't answer? |

Build a test set of real questions, each paired with the documents that answer it ([§2](#2-evals-the-most-important-skill)). That lets you tune chunking, search, and prompts with evidence instead of guesswork.

### RAG vs. long context

With million-token context windows, why not just include everything? For a small collection that rarely changes (up to roughly 100,000–200,000 tokens), putting it all in the context, with prompt caching, can be simpler and better. RAG still wins when the collection is large or changes often, when cost and speed matter, when different users are allowed to see different documents, or when you need precise citations. Many systems combine the two: retrieve generously, then let a long-context model reason over the results.

---

## 14. Reliability and Guardrails

> **TL;DR:** Assume the model will sometimes be wrong. Design so that mistakes get caught, contained, or are harmless. Use several layers of protection: structured outputs, validation, retries that include feedback, fallbacks, limited permissions, human approval for risky actions, sandboxes, and limits on steps and spending.

### The layers

| Layer | What it does |
|---|---|
| **Input checks** | Clean up and limit inputs; detect personal data; filter off-topic or abusive requests; check for injection attempts (helpful, but easy to get around) |
| **Structured outputs** | Schema-enforced output so the result always parses ([§7](#7-structured-output-and-decoding)). This guarantees the shape, not the truth |
| **Validation** | Schema checks, business rules (amount ≤ balance, date in the future), checks that referenced IDs exist, checks that cited sources exist, code that compiles and passes tests |
| **Retries with feedback** | Send the specific validation error back so the model can fix it, with a limit on attempts. Retry for format problems; escalate for factual ones ([§7](#7-structured-output-and-decoding)) |
| **Fallbacks** | Another model or provider, a simpler non-AI path, a person, or a graceful "I can't help with that" |
| **Least privilege** | Narrowly scoped credentials, read-only by default, approved lists of tools, commands, and websites, and the end user's permissions enforced in code |
| **Human approval** | Required for payments, deletions, outside communication, production deploys, and permission changes, showing the exact action ([§9](#9-building-agents)) |
| **Sandboxing** | Run generated code in throwaway containers or virtual machines with no secrets, limited network access, and resource limits |
| **Limits and circuit breakers** | Caps on steps, tokens, spending, and time; loop detection |
| **Output checks** | Screen for harmful content, leaked personal data, policy violations, and claims the sources don't support |
| **Reversibility** | Make actions safe to repeat (*idempotency keys*), offer dry runs, delete softly so it can be undone, and keep changes in version control |
| **Monitoring and kill switches** | Notice problems and stop the system quickly |

### Using one model to check another

A second model call can act as a check ("Does this reply give medical advice?", "Is every claim supported by the sources?"). It's useful and cheap, but the checker can also be wrong, or fooled by injected text. For anything high-stakes, never make it the only safeguard.

### Handling provider failures

- Set timeouts on every call.
- Retry rate-limit errors (HTTP 429) and server errors (5xx), waiting a little longer each time with some randomness added (*exponential backoff with jitter*).
- Respect `Retry-After` headers.
- Keep a backup provider or model for critical paths.
- Use circuit breakers so one failing dependency doesn't take everything down.

## 15. Observability and Debugging

> **TL;DR:** You can't fix what you can't see. Record every model call and tool call with its full inputs, outputs, token counts, response time, and cost, linked into one trace per task. Agents are nearly impossible to debug without these traces. When something goes wrong, look at exactly what the model saw. Most failures turn out to be missing or misleading context, not a model that "can't do it."

### Why AI systems are harder to debug

- They're not deterministic: the same input can produce different outputs.
- Failures are about *meaning*: the output is well formed but wrong, so nothing throws an error.
- Tasks run as long, multi-step chains, where an early mistake shows up many steps later.
- Behavior depends on the *whole* context, not just the latest input.

### What to record

**For each model call:**
- model name and exact version;
- settings (temperature, reasoning effort, max tokens);
- prompt template version and tool definition version;
- the full input messages (with sensitive data masked as needed);
- the output and any tool calls;
- **why generation stopped:** it finished, hit the length limit, called a tool, refused, or was blocked by a content filter;
- tokens: input, cached, output, reasoning;
- response time (to the first token and in total) and cost;
- retries and errors;
- user, session, and trace IDs.

**For each tool call:**
- the tool name and arguments;
- the result (shortened if large);
- how long it took, and whether it succeeded.

**For each task (agent run):**
- the full tree of steps and sub-agents;
- the number of steps, total cost, and final outcome;
- any user feedback.

The OpenTelemetry standard now includes conventions specifically for AI calls. Many specialized platforms record and display these traces, including Langfuse, LangSmith, Arize Phoenix, Braintrust, and Helicone, and general monitoring tools have added AI features.

### Dashboards worth having

- Response times: typical, slow, and worst cases (the 50th, 95th, and 99th percentiles).
- Error rates, by provider and by tool.
- Tokens and cost per request, user, and feature.
- How often the prompt cache is hit.
- Steps and cost per task; task success rate.
- How often output hits the length limit (a sign of silently cut-off answers).
- How often guardrails trigger.
- User signals: thumbs up or down, regenerations, edits, copying the answer, abandoning the task, asking for a human.

### How to debug a bad output

1. **Pull up the exact context the model saw.** Not what you *think* was in it; the actual record.
2. **Was the needed information there?** If not, it's a retrieval, truncation, or compaction problem.
3. **Were the instructions clear and consistent?** Would a smart person given only this context do the right thing?
4. **Did a tool fail, or return misleading or oversized output?**
5. **Was the output cut off at the length limit?**
6. **Is it a capability limit?** Replay the same context with a stronger model. If that model succeeds, the original model lacks the capability. If it fails too, the context is the problem.
7. **Is it random?** Re-run it several times to measure how often it fails.
8. **Turn it into a test case** in your evals, so it stays fixed ([§2](#2-evals-the-most-important-skill)).

### Common surprises that traces reveal

- Huge tool outputs bloating the context.
- Repeated calls that don't need to happen.
- Retry storms, where retries pile on top of retries.
- The wrong model version in use.
- Stale data in prompts.
- A timestamp at the top of the system prompt that silently breaks caching on every request.

### Privacy

Traces contain user data. Restrict who can read them, mask sensitive fields, and set retention limits ([§16](#16-securing-ai-applications)).

---

## 16. Securing AI Applications

> **TL;DR:** Prompt injection is unsolved, so assume the model can be manipulated. Security has to hold even when the model is fooled. Enforce permissions in code, design out the lethal trifecta, treat model output as untrusted input, sandbox execution, and vet your supply chain. Protect the data that flows through prompts, logs, embeddings, and memories.

[AI-for-SWE §15](AI-for-SWE.md#15-security-when-using-ai-tools) explains prompt injection, how data gets out, and the lethal trifecta. This section covers building systems that resist them.

### The OWASP Top 10 for LLM applications (2025)

1. **Prompt injection:** direct and indirect manipulation of model behavior.
2. **Sensitive information disclosure:** through outputs, retrieval that ignores permissions, logs, or memorized training data.
3. **Supply chain:** compromised models, datasets, plugins, MCP servers, and dependencies.
4. **Data and model poisoning:** manipulated training data, fine-tuning data, retrieval collections, or memories.
5. **Improper output handling:** passing model output unchecked into browsers, shells, SQL, or `eval`.
6. **Excessive agency:** more tools, permissions, or autonomy than the task needs.
7. **System prompt leakage:** assume prompts can be extracted; never put secrets in them.
8. **Vector and embedding weaknesses:** leakage between customers, embedding inversion, poisoned documents in the index.
9. **Misinformation:** hallucinated output presented as authoritative.
10. **Unbounded consumption:** runaway costs and denial of service ("denial of wallet").

### Threats worth extra attention

- **Poisoning is cheap.** Research in 2025 found that a few hundred poisoned documents could plant a hidden backdoor in models of very different sizes. Retrieval collections and long-term memories are easier targets still, because anyone who can get a document indexed or a "fact" remembered can influence future answers.
- **Model files can run code.** Some formats, such as Python pickle, execute code when loaded. Prefer `safetensors`, verify where a model came from and its checksums, and be careful with fine-tunes from unknown publishers. A backdoored model can behave normally until it sees a trigger.
- **Output handling is classic injection with a new source.** Model output rendered as HTML is a cross-site scripting risk. Generated SQL needs parameterization or a read-only, restricted role. Generated shell commands need an allow-list or a sandbox.

### Defense by design

The core principle: **security must hold even when the model has been fooled.**

- **Enforce permissions in code.** Tools and retrieval act with the end user's permissions. Default to read-only, use narrowly scoped credentials, and isolate customers from each other at the data layer.
- **Design out the trifecta.** Don't let one context combine private data, untrusted content, and a way to send data out:
  - **Quarantine untrusted content.** In the "dual LLM" pattern (Simon Willison, 2023), a quarantined model reads untrusted text with no tools and returns only constrained, structured results. A privileged model, which never sees the raw text, acts on those results.
  - **Track where data came from.** Google DeepMind's CaMeL (2025) turns the user's request into a small program with explicit data flows, tracks the source of every value, and enforces policies on which data may reach which tools.
  - **Restrict tools once a context is tainted.** After untrusted content enters a context, disable tools that can send data out, or require approval for them.
- **Control where data can go.** Allow-list network destinations, don't automatically render external images and links in model output (or proxy them), and restrict where data can be sent.
- **Treat model output as untrusted input.** Escape it for HTML, parameterize SQL, allow-list commands, and never pass it to `eval`.
- **Sandbox code execution** in throwaway containers or lightweight VMs with no secrets, restricted network access, and limits on CPU, memory, and time.
- **Require human approval** for sensitive actions, showing exactly what will happen ([§9](#9-building-agents)).
- **Layer detection, but don't depend on it.** Injection classifiers, input and output filters, and *spotlighting* (marking or encoding untrusted text so the model can tell it apart) all reduce risk. All of them can be bypassed.
- **Vet the supply chain.** Pin and review MCP servers, plugins, models, and dependencies, and scan them.
- **Monitor and limit.** Keep audit logs of agent actions, alert on unusual tool use, enforce rate and spending limits per user and per key, and have a kill switch.
- **Red-team your own system.** Try injecting instructions through *every* input channel: documents, file names, web pages, tool results, images, and memory. Open-source tools such as garak and PyRIT help automate this.

### Privacy and data handling for builders

- **Send only what's needed:** the fields the task requires, not whole records.
- **Detect and mask personal data** before it reaches models and before it's logged.
- **Keep customers apart** with separate indexes or strict filters in retrieval, enforced in code.
- **Set retention policies** for prompts, outputs, traces, embeddings, and memories.
- **Give users control:** let them view, export, and delete their memories and history.
- **Know where data must live.** Some data has regional storage requirements, and regulated industries have their own rules (in healthcare, for example, check whether the provider will sign a HIPAA business associate agreement).
- **Know your providers' terms:** retention, training use, regions, and zero-retention options.
- **Be transparent.** Tell users when they're dealing with AI and how their data is used. AI-specific regulation, such as the EU AI Act, which is phasing in its requirements, increasingly requires this.

## 17. Cost and Latency

> **TL;DR:** Think in cost per *successful task*, not cost per token, and include retries, agent loops, human review, and the cost of errors. The biggest levers are model choice and routing, prompt caching, shorter contexts and outputs, lower reasoning effort, streaming, and batch processing. Agent loops re-send growing histories and can run up costs fast.

[AI-for-SWE §2](AI-for-SWE.md#2-tokens-context-windows-and-cost) explains the token types, what they cost, and why long sessions get expensive. This section is about engineering cost and latency.

### Where the time goes

```
total time ≈ queue wait + time to first token (processing the prompt) + output tokens ÷ output speed
```

- **Time to first token (TTFT)** grows with the size of the input. Prompt caching reduces it.
- **Output speed** is often around 30–200 tokens per second for hosted models, faster on specialized hardware.
- **Output length usually dominates,** including reasoning tokens, which come before the user sees anything.

### Worked examples

These prices are made up for illustration: $3 per million input tokens, $0.30 per million cached input tokens, and $15 per million output tokens.

*A support-bot request:* a 2,000-token system prompt, 3,000 tokens of retrieved documents, 500 tokens of history, and a 100-token question add up to 5,600 input tokens. The reply is 400 output tokens.

```
input:  5,600 × $3/M  = $0.0168
output:   400 × $15/M = $0.0060
total                 ≈ $0.023 per request  →  about $2,300/day at 100,000 requests
```

Caching the 2,000-token system prompt saves 2,000 × ($3 − $0.30)/M ≈ $0.0054 per request, or about $540 a day.

*A coding-agent task:* 40 steps. The context starts at 20,000 tokens and grows by about 3,000 per step as tool results pile up. Each step produces about 500 visible output tokens plus 2,000 reasoning tokens.

```
input tokens  = sum of (20,000 + 3,000·i) for i = 0..39  ≈ 3.1 million
output tokens = 40 × 2,500                               = 100,000

no caching:     3.1M × $3/M + 0.1M × $15/M  ≈ $9.40 + $1.50         ≈ $10.90
~95% cached:    ≈ $0.90 (cached) + $0.47 (uncached) + $1.50 (output)  ≈ $2.90
```

The same task is about 4× cheaper just because the start of the prompt stays the same from call to call, so it can be cached. Notice also that input, not output, dominates agent costs.

### The levers

| Technique | Saves | Notes |
|---|---|---|
| **Use the smallest model that clears your bar** | Cost, time | The biggest lever. Re-check as new models come out ([§2](#2-evals-the-most-important-skill)) |
| **Routing and cascades** | Cost | Send easy requests to a cheap model. Escalate to a bigger one when validation fails or confidence is low |
| **Prompt caching** | Cost, time to first token | Requires stable prompt beginnings ([§5](#5-context-engineering-and-prompts-in-production)). Watch for timestamps and IDs near the top |
| **Shorter inputs** | Cost, time to first token | Remove irrelevant context, shorten tool output, summarize history |
| **Shorter outputs** | Time, cost | Output tokens dominate response time. Ask for concise output and set length limits |
| **Lower reasoning effort** | Time, cost | For easy or routine requests |
| **Parallel calls** | Wall-clock time | Run independent steps at the same time (this doesn't reduce cost) |
| **Streaming** | Perceived time | Users see progress immediately |
| **Batch APIs** | Cost (often ~50%) | For anything that doesn't need an answer right away |
| **Response caching** | Cost, time | Exact-match caching is safe. Reusing answers for *similar* questions (*semantic caching*) risks returning the wrong answer to a question that only looks the same |
| **Precomputing** | Time | Do work (summaries, extraction, embeddings) when content arrives, not when someone asks |
| **Agent limits** | Cost | Cap steps, stop early, detect loops, and clear old tool results ([§9](#9-building-agents)) |
| **Fine-tuning or distillation** | Cost, time | A small specialized model for narrow, high-volume tasks ([§26](#26-fine-tuning-in-practice)) |
| **Self-hosting open models** | Cost at high, steady volume | Only if you can run the infrastructure well ([§29](#29-serving-and-deployment)) |

### Cost per successful outcome

A cheaper model isn't cheaper if it fails more often and its failures are expensive:

```
                           Model A        Model B
Cost per attempt            $0.02          $0.10
Success rate                 60%            95%
Cost of a failure            $2.00          $2.00   (a person handles it)

Expected cost per task    0.02 + 0.40×2   0.10 + 0.05×2
                           = $0.82         = $0.20
```

Model B costs 5× more per call and 4× *less* per task. Always include how often a model succeeds and what its failures cost.

### Practical rules

- Count tokens with the provider's tokenizer or token-counting API, not by counting words.
- Check the stop reason on every response. Output that hit the length limit was cut off, which is an easy-to-miss source of bugs.
- Compare providers by cost per *task*. Tokenizers differ, so the same text is a different number of tokens.
- Look for hidden costs: retries and failed runs, growing conversation history, very long agent runs, wordy outputs, and people's time reviewing and fixing output.

### Price trends

The price of reaching a *given* level of capability has dropped dramatically, by roughly an order of magnitude or more per year in many analyses, depending on the task and the level. But the newest, most capable models stay comparatively expensive. And as AI gets cheaper, people use it for more things, especially token-hungry agents, so total spending usually *rises*. (This is a version of Jevons paradox: making something more efficient tends to increase how much of it gets used.) Plan budgets around usage growth, not just per-token prices.

### Return on investment

- **Measure a baseline** before introducing AI: time, cost, error rate, throughput.
- **Measure afterward, including everything:** review time, rework, errors, tooling, and the work of getting people to adopt it.
- **Measure outcomes,** such as resolution rates, cycle time, and customer satisfaction, not activity.
- **Look for new capabilities, not just speedups.** Often the biggest value comes from doing things that weren't practical before: reviewing every contract instead of a sample, or personalizing every response.

### Governance

- Track costs by team, feature, and customer.
- Set spending alerts and hard limits per user and per API key.
- Review the most expensive requests regularly. They're often bugs, such as loops or huge contexts.

---

# Part II: How Models Work Inside

## 18. Machine Learning Basics

> **TL;DR:** A model learns by repeatedly measuring how wrong it is (the *loss*) and nudging its parameters to be less wrong (*gradient descent*), with *backpropagation* working out which way to nudge each one. The central risk is *overfitting*: doing well on the training data but not on new data. Guard against it by splitting data into training, validation, and test sets. Learn the linear algebra and probability underneath, and build small models in PyTorch to make it concrete.

### What "learning" means

A model is a function with adjustable parameters. Training repeats five steps:
1. **Forward pass:** run a batch of inputs through the model to get predictions.
2. **Loss:** compute a single number measuring how wrong the predictions are.
3. **Backward pass (backpropagation):** compute the *gradient*: for every parameter, how much the loss would change if that parameter moved slightly.
4. **Update (gradient descent):** move every parameter a small step in the direction that reduces the loss. The step size is the *learning rate*.
5. **Repeat** over many batches. One pass over the whole dataset is called an *epoch*.

### Loss functions

| Task | Common loss | Intuition |
|---|---|---|
| Regression (predicting a number) | Mean squared error | Penalizes large errors heavily |
| Classification | Cross-entropy | Penalizes giving low probability to the right class |
| Language modeling | Cross-entropy over the next token | How surprised the model is by the actual next token |
| Embeddings | Contrastive loss | Pulls matching pairs together and pushes others apart |

For a language model, the loss for one token is −log(the probability the model gave the correct token). If the model gave the right token a 50% probability, the loss is about 0.69; at 1%, it's about 4.6. Results are often reported as *perplexity*, which is e raised to the average loss. Roughly, it's how many tokens the model is "choosing between" on average.

### Gradient descent in practice

- **Mini-batches.** Estimate the gradient on a small random batch instead of the whole dataset. That's noisy but far cheaper, and the noise even helps. This is *stochastic gradient descent*.
- **Better update rules.** Momentum smooths updates over time. **Adam**, and its variant **AdamW**, adapt the step size for each parameter and are the default for transformers.
- **Learning rate schedules.** Usually a short *warmup* from near zero, then gradual *decay*, often following a cosine curve. The learning rate is typically the most important setting. Too high and training diverges (the loss explodes, or values become NaN); too low and it crawls.
- **Gradient clipping.** Cap the size of each update so that an occasional huge gradient doesn't wreck training.

### Backpropagation

A neural network is a chain of simple operations: matrix multiplications, additions, and simple nonlinear functions. The *chain rule* from calculus tells you how a small change early in the chain affects the end. Backpropagation applies the chain rule backward from the loss through every operation. It computes all the gradients for about twice the cost of the forward pass. (That's where the common estimate of training compute, 6 × parameters × tokens, comes from: about 2 for the forward pass and 4 for the backward pass, per parameter per token. See [§23](#23-pretraining-and-scaling-laws).) Frameworks such as PyTorch do this automatically: you write the forward pass, call `loss.backward()`, and every parameter gets its gradient.

### Generalization and overfitting

- **Underfitting:** the model can't capture the pattern even on its training data. It's too simple, or it hasn't trained enough.
- **Overfitting:** the model memorizes its training examples, noise included, and does worse on new data. The telltale sign is training loss that keeps falling while validation loss starts to rise.
- **Remedies:**
  - more, and more varied, data;
  - *regularization*, such as weight decay and dropout;
  - stopping early, at the best validation loss;
  - data augmentation;
  - a smaller model or fewer epochs.
- **In LLMs:** pretraining usually sees most data only about once, so classic overfitting matters less there (though models still memorize duplicated text; see [§22](#22-data)). Fine-tuning on small datasets overfits quickly ([§26](#26-fine-tuning-in-practice)).

### Training, validation, and test sets

| Split | Used for | Rule |
|---|---|---|
| **Training** | Fitting the parameters | The model learns from it |
| **Validation** | Choosing settings (*hyperparameters*), stopping early, comparing variants | You look at it often, so you slowly overfit to it too |
| **Test** | A final, unbiased estimate of performance | Touch it rarely, ideally once, at the end |

Avoid *leakage*, where information from evaluation data sneaks into training:
- Split *before* any processing that learns from the data, such as normalization statistics, vocabularies, or deduplication decisions.
- Remove duplicates and near-duplicates across splits.
- Split by group when examples are related: by user, document, patient, or repository.
- Split by time for anything that predicts the future: train on the past, test on later data.

### The math underneath

- **Linear algebra:** vectors, matrices, matrix multiplication, dot products, transposes, and keeping track of shapes. Neural networks are mostly matrix multiplications, attention is built on dot products ([§20](#20-transformer-architecture-and-attention)), and embeddings are vectors ([§12](#12-embeddings-and-vector-search)).
- **Calculus:** derivatives, partial derivatives, gradients, and the chain rule. That's enough to understand backpropagation.
- **Probability and statistics:** probability distributions, expected values, softmax, log-likelihood, cross-entropy and KL divergence, sampling, variance, and confidence intervals ([§2](#2-evals-the-most-important-skill), [§27](#27-evaluating-models-and-benchmarks)).
- **Numerics:** the precision limits of floating-point numbers. They explain why softmax implementations subtract the maximum value first, why losses are computed with logarithms, and why low-precision training needs care ([§28](#28-gpus-and-the-memory-math)).

You don't need to derive everything by hand. You do need enough fluency to read papers, debug shape errors, and reason about why training misbehaves.

### Practice: build small models in PyTorch

Reading isn't enough; implement things. A good progression:
1. Linear regression with gradient descent written by hand.
2. A small multi-layer network that classifies handwritten digits (MNIST).
3. A character-level language model that generates text.
4. A small GPT-style transformer. Projects like Andrej Karpathy's nanoGPT show a complete implementation in a few hundred lines.

The core training loop barely changes across all of these:

```python
import torch
import torch.nn as nn

model = nn.Sequential(nn.Flatten(), nn.Linear(28 * 28, 256), nn.ReLU(), nn.Linear(256, 10))
loss_fn = nn.CrossEntropyLoss()
opt = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)

for epoch in range(5):
    model.train()
    for x, y in train_loader:                  # mini-batches of (images, labels)
        loss = loss_fn(model(x), y)            # forward pass and loss
        opt.zero_grad()
        loss.backward()                        # backpropagation: compute gradients
        opt.step()                             # gradient descent: update the weights

    model.eval()
    with torch.no_grad():                      # check generalization on held-out data
        val_loss = sum(loss_fn(model(x), y).item() for x, y in val_loader) / len(val_loader)
    print(f"epoch {epoch}: validation loss {val_loss:.3f}")
```

`train_loader` and `val_loader` are standard PyTorch data loaders over the training and validation splits. Watch the curves: if training loss keeps falling while validation loss rises, you're overfitting.

## 19. Tokenization in Depth

> **TL;DR:** A tokenizer is built separately from the model and fixed before training starts. Its design choices affect cost, how well each language is served, arithmetic, and robustness: the algorithm, the vocabulary size, how it splits numbers and whitespace, and its special tokens. When you build on a model, use its own tokenizer and chat template exactly.

[AI-for-SWE §2](AI-for-SWE.md#2-tokens-context-windows-and-cost) explains what tokens are and the practical failures they cause. This section covers how tokenizers work and what builders need to watch.

### How tokenizers are built

- **Byte-pair encoding (BPE):** start from bytes or characters, then repeatedly merge the most frequent neighboring pair into a new token until the vocabulary reaches its target size. Strings that appear often end up as single tokens.
- **Byte-level BPE** starts from the 256 possible byte values, so any input can be represented, and there's never an "unknown" token.
- **Alternatives:** WordPiece (used by BERT) and Unigram tokenization (available in the SentencePiece library), which starts with a large vocabulary and prunes it.
- **Pre-tokenization rules** split text before any merging happens, for example at spaces and punctuation, or in how digits are grouped. These rules limit which tokens can exist.

```python
import tiktoken                                   # OpenAI's open-source tokenizer library

enc = tiktoken.get_encoding("o200k_base")
ids = enc.encode("Tokenization is unbelievably useful!")
print(len(ids), [enc.decode([i]) for i in ids])   # how many tokens, and what each one is
```

### Design trade-offs

| Choice | Trade-off |
|---|---|
| **A larger vocabulary** (e.g., 200K vs. 32K tokens) | Shorter sequences (cheaper, more fits in the context) and better coverage of more languages. But the embedding table is bigger, and rare tokens get little training |
| **How digits are split** | Single digits make arithmetic patterns consistent; groups of up to three shorten sequences. Model families differ |
| **Whitespace handling** | Tokenizers trained on lots of code often have tokens for runs of spaces; otherwise indentation is expensive |
| **The data the tokenizer was trained on** | Languages underrepresented in it pay a "token tax": more tokens per word, so higher cost and less usable context |

### Special tokens and chat templates

Tokenizers reserve special tokens that never appear in normal text: the beginning and end of a sequence, role markers, tool-call delimiters, and padding. The model learns what they mean during post-training. The *chat template* defines exactly how messages are turned into tokens for a given model.

When you self-host or fine-tune:
- **Use the model's own chat template exactly.** Hugging Face tokenizers ship with it, and `apply_chat_template` applies it. A mismatched template doesn't crash anything; it silently degrades quality.
- **Don't let user input create special tokens.** User text that looks like a control token (for example, `<|im_end|>`) must be encoded as ordinary text, or users can forge role boundaries. Most libraries have a setting for this, so check it.
- **Format fine-tuning data with the same template** the model will see at inference time ([§26](#26-fine-tuning-in-practice)).

### Quirks that bite builders

- **Prompt boundaries.** Most tokens include their leading space, so ending a prompt with a trailing space can push the model toward unusual tokens. Take care at the boundary when you pre-fill the start of a model's answer.
- **Undertrained ("glitch") tokens.** Tokens that made it into the vocabulary but were rare in the model's training data can trigger bizarre behavior. The classic example was " SolidGoldMagikarp" in an older GPT tokenizer.
- **Tokenizers are tied to models.** You can't swap a model's tokenizer without retraining at least its embedding layer. Token counts also aren't comparable across model families, so compare cost and context limits per *task*.
- **Count with the right tokenizer.** Use the model's own tokenizer, or the provider's token-counting API, for budgets and limits ([§5](#5-context-engineering-and-prompts-in-production), [§17](#17-cost-and-latency)).

## 20. Transformer Architecture and Attention

> **TL;DR:** An LLM is a stack of transformer layers. In each layer, every token first pulls in information from earlier tokens (*attention*) and then processes it on its own (the *feed-forward network*). This design trains efficiently in parallel and improves predictably as it gets bigger, which is why it won. Its main cost is that attention gets expensive as sequences get longer, and the cache that speeds up generation eats GPU memory.

### The full pipeline

```
text → tokenizer → token IDs → embeddings → N transformer layers → logits → softmax → sample → next token
  ↑                                                                                                   │
  └─────────────────────────────────────── append and repeat ◄────────────────────────────────────────┘
```

### From tokens to vectors

Each token ID is mapped to a learned list of a few thousand numbers, called its **embedding** (the input embedding, which is different from the retrieval embeddings in [§12](#12-embeddings-and-vector-search)). From then on, the model works on a sequence of vectors, one per token.

A useful mental model is the **residual stream**. Picture each token's vector flowing up through the layers. Each layer reads the vector and *adds* its own contribution to it. By the top layer, the vector at the last position encodes what the model "thinks" should come next. A final layer converts it into a score (*logit*) for every token in the vocabulary.

### The transformer block

```python
for layer in layers:                          # dozens to 100+ layers
    x = x + layer.attention(norm(x))          # each token gathers information from earlier tokens
    x = x + layer.mlp(norm(x))                # each token's vector is processed on its own
logits = unembed(norm(x))                     # a score for every token in the vocabulary
```

### Self-attention, intuitively

Take the sentence: *"The trophy didn't fit in the suitcase because **it** was too big."* To handle "it," the model has to work out that "it" means the trophy. Attention is how it does that kind of lookup.

For each token, the model computes three vectors:
- **Query (Q):** what this token is looking for.
- **Key (K):** what this token offers, i.e., how other tokens can find it.
- **Value (V):** the information this token passes along when another token attends to it.

Each token compares its query with the keys of every earlier token, converts those scores into weights that add up to 1 (with softmax), and takes a weighted average of their values:

```
Attention(Q, K, V) = softmax(Q·Kᵀ / √d) · V
```

So "it" puts most of its weight on "trophy" and pulls information about the trophy into its own vector. In code, a single attention head is only a few lines:

```python
import torch
import torch.nn.functional as F

def causal_self_attention(x, Wq, Wk, Wv):
    """x: (seq_len, d_model). Wq, Wk, Wv: (d_model, d_head). One head, no batching."""
    q, k, v = x @ Wq, x @ Wk, x @ Wv
    scores = q @ k.T / k.shape[-1] ** 0.5                   # (seq_len, seq_len) similarity scores
    future = torch.triu(torch.ones_like(scores, dtype=torch.bool), diagonal=1)
    scores = scores.masked_fill(future, float("-inf"))        # no attending to later tokens
    return F.softmax(scores, dim=-1) @ v                      # weighted average of the values
```

Key details:
- **Causal masking.** In a generative LLM, each token can attend only to the tokens before it. That's what makes left-to-right generation work, and it's also why the model can't go back and revise tokens it has already written.
- **Multi-head attention.** Each layer runs many attention operations ("heads") side by side, so different heads can track different relationships, such as grammar, what a pronoun refers to, or patterns to copy. Some heads, known as **induction heads**, implement the rule "find where this pattern appeared before and copy what came next." This is a key mechanism behind *in-context learning*: picking up a pattern from examples in the prompt.
- **Position information.** Attention on its own ignores word order; it treats the input as an unordered set. Position has to be added in. Most modern models use **rotary position embeddings (RoPE)**, which encode how far apart two tokens are. Techniques for stretching RoPE are part of how context windows grew from thousands of tokens to millions.
- **The feed-forward network (MLP).** After attention mixes information between positions, a feed-forward network processes each position separately. These layers hold most of the parameters and are thought to store much of the model's factual knowledge.
- **Normalization and residual connections** (the `norm` and `x + ...` in the code above) keep training stable through very deep stacks.

### Why transformers won

1. **Parallel training.** Older recurrent networks (RNNs and LSTMs) read text one token at a time. Transformers process every position of a training sequence at once, which suits GPUs perfectly.
2. **Direct access to context.** Any token can look directly at any earlier token. Recurrent networks had to squeeze the entire past into one fixed-size memory.
3. **Predictable scaling.** Performance improves smoothly as you add parameters, data, and compute ([§23](#23-pretraining-and-scaling-laws)).
4. **Generality.** The same architecture works for text, code, images (cut into patches), audio, video, proteins, and more.

### The costs

- **Quadratic attention.** Every token attends to every earlier token, so the attention part of processing a prompt grows with the *square* of its length. Doubling the context roughly quadruples the attention compute.
- **The KV cache.** While generating, the model saves the keys and values of all previous tokens so it doesn't have to recompute them. This cache grows with the length of the context and has to fit in GPU memory. It's often what really limits long contexts and how many users one GPU can serve at once ([§28](#28-gpus-and-the-memory-math)).
- **Two phases with different limits.**
  - *Prefill* processes the prompt. It handles all input tokens in parallel and is limited by raw compute, so it's fast per token.
  - *Decode* generates the reply one token at a time. Every new token requires reading all the weights from memory, so it's limited by memory bandwidth.

  This is why output tokens are slower and more expensive than input tokens.

### Variations you'll hear about

- **Mixture of Experts (MoE).** The feed-forward layer is replaced by many "expert" networks, and a learned *router* sends each token to just a few of them. This lets a model have a huge total parameter count while using only a fraction for each token. DeepSeek-V3, for example, has 671B parameters in total but uses about 37B per token. All of the parameters still have to fit in memory, and balancing the load across experts is a training challenge of its own.
- **Attention variants.**
  - *Grouped-query attention (GQA)* and *multi-head latent attention (MLA)* shrink the KV cache.
  - *Sliding-window* and *sparse* attention limit how far back tokens look.
  - *FlashAttention* computes exactly the same attention, just faster, by using GPU memory more efficiently.
- **Encoder vs. decoder.** Chat LLMs are *decoder-only*: they read left to right and generate. *Encoder* models such as BERT read the whole input in both directions at once and are used for embeddings, reranking, and classification. The original 2017 transformer had both an encoder and a decoder and was built for translation.
- **Alternatives.** State-space models (e.g., Mamba) and linear-attention variants carry a fixed-size summary of the past instead of attending to every earlier token, which makes long contexts cheaper. Hybrids that mix them with ordinary attention layers are an active research area ([§31](#31-research-trends-and-future-directions)).

## 21. Multimodal Models

> **TL;DR:** Models take in images, audio, and video by converting them into tokens in the same sequence as text. Image and video *generation* mostly uses a different technique called diffusion. When building with media inputs, control resolution and token costs, preprocess documents deliberately, and remember that text inside images is an injection channel.

[AI-for-SWE §8](AI-for-SWE.md#8-images-screenshots-and-other-media) covers what multimodal models are good and bad at from a user's perspective. This section covers how they work and what to consider when building with them.

### How images get in

1. The image is resized and cut into a grid of small squares called *patches*, e.g., 14×14 or 16×16 pixels.
2. A vision encoder, usually a *Vision Transformer (ViT)*, turns each patch into a vector.
3. A small *projector* network translates those vectors into the same form the language model uses for its tokens.
4. The LLM processes these "image tokens" alongside the text tokens and can attend across both.

Vision encoders are often pretrained to match images with their text captions, as in OpenAI's CLIP (2021), which puts pictures and words into a shared space. Newer *natively multimodal* models are trained on mixed text, images, and audio from the start.

### Audio and video

- **Audio** goes either through a *pipeline* (speech-to-text → LLM → text-to-speech) or directly into audio tokens. Native speech-to-speech models skip the text step. That cuts latency and lets them hear and produce tone, emotion, and interruptions, which matters for voice assistants. Pipelines are easier to control, log, and debug.
- **Video** is usually sampled as still frames (e.g., one per second) plus the audio track. Long videos use a lot of tokens.

### How images and video are generated

Most image and video generators use **diffusion**. They start from random noise and remove it step by step, guided by the text prompt, until an image emerges. Modern systems often use a transformer for the noise-removal step (a *diffusion transformer*). Some multimodal LLMs generate images directly as part of their token stream, which tends to follow prompts more closely and render text inside images better. Video generation extends these ideas across time and needs far more compute.

### Building with media inputs

- **Budget tokens.** Images commonly cost hundreds to a few thousand tokens each, depending on resolution. Many APIs offer a detail or resolution setting. Choose the lowest that passes your evals.
- **Preprocess deliberately.** Crop to the region that matters. Split large documents into pages or tiles. For text-heavy documents, compare sending page images, extracted text, or both. A dedicated OCR or document-parsing step is sometimes cheaper and more accurate ([§13](#13-retrieval-augmented-generation-rag)).
- **Ask for a transcription before the reasoning** in document workflows, and validate extracted numbers in code.
- **Evaluate on your real media.** Scans, phone photos, and screenshots behave very differently from clean test images.
- **Treat media as untrusted input.** Text inside images, and speech in audio, is read like any other text and can carry prompt injection ([§16](#16-securing-ai-applications)).

### Computer use

*Computer-use* agents operate apps through their visual interface. They take a screenshot, decide where to click or what to type, then check the result. Many also read the page structure (the DOM or the accessibility tree), which is cheaper and more precise than pixels alone. This lets AI work with apps that have no API. The cost is speed, reliability, and many screenshot tokens per task. Prefer APIs and dedicated tools where they exist; use computer use for the long tail, with sandboxed environments and approval for consequential actions.

---

# Part III: Making Models

## 22. Data

> **TL;DR:** Data is usually the biggest lever on model quality. Favor quality over quantity: remove duplicates, filter aggressively, label carefully, verify AI-generated data, and keep test data out of training data. Most of the work of making a good model is making good data.

### Why data matters most

Model architectures are broadly similar across labs; much of the difference between models comes from data, in both pretraining and post-training. The evidence:
- **Removing duplicates** from training data made models better and less likely to regurgitate memorized text (Lee et al., 2021).
- **Filtering web data for educational value** (Hugging Face's FineWeb-Edu, 2024) substantially improved knowledge and reasoning benchmarks for the same number of training tokens.
- **Small models trained on carefully selected and AI-generated "textbook-quality" data** (Microsoft's Phi series, starting in 2023) matched much larger models on some benchmarks.
- **About 1,000 carefully chosen examples** were enough to turn a strong base model into a capable assistant (LIMA, 2023).

### A pretraining data pipeline

```
collect → extract text → identify language → heuristic filters → quality classifier → deduplicate
        → remove unsafe content and personal data → remove eval overlap → mix → (anneal)
```

- **Collect:** web crawls such as Common Crawl, code, books, papers, encyclopedias, forums, and licensed and synthetic data. Record where everything came from and under what license.
- **Extract text:** turn HTML, PDFs, and code repositories into clean text. Stripping boilerplate such as menus, ads, and cookie banners matters a lot.
- **Heuristic filters:** cheap rules such as document length, the ratio of symbols to words, repeated lines, and how confidently the language was identified.
- **Quality classifiers:** a small model trained to recognize good content, often from examples an LLM has labeled. Keep the documents it scores highest.
- **Deduplicate:** exact duplicates (hashes of documents or lines) and near-duplicates (MinHash with locality-sensitive hashing, or embeddings), at both document and paragraph level. Duplicates waste compute and increase memorization.
- **Safety and privacy:** remove toxic content and personal data such as emails, phone numbers, and ID numbers, and honor opt-outs according to your policy.
- **Remove eval overlap:** drop documents that overlap with evaluation benchmarks (see below).
- **Mix:** choose the proportions of web text, code, math, other languages, and books, and give high-quality sources more weight. The mix shapes capabilities; more code, for instance, tends to help reasoning.
- **Anneal:** in the final phase of training, as the learning rate decays, emphasize the highest-quality data.

### Synthetic data

AI-generated training data is now everywhere: instruction-following examples, reasoning traces, rewritten web text, code with tests, and simulated conversations.

**Benefits:** scale, coverage of rare cases, targeting specific weaknesses, and control over format.

**Risks:**
- Errors in generated data get learned.
- It's less diverse than real data: repetitive phrasing, narrower topics.
- **Model collapse:** repeatedly training models on model-generated data, without fresh real data, degrades them over generations (Shumailov et al., *Nature*, 2024).
- **License terms:** some providers prohibit using their outputs to build competing models.

**Best practice:**
- Verify wherever possible: run the code and its tests, check math answers, validate against schemas.
- Filter with evals or AI judges.
- Mix with real data.
- Track which data is synthetic.

### Labeling

For fine-tuning, preference data, and evals, label quality decides the results.
- **Write clear guidelines,** with worked examples, especially for borderline cases.
- **Run a pilot, then measure agreement** between labelers (for example, with Cohen's kappa). Refine the guidelines wherever labelers disagree.
- **Resolve disagreements** with a senior reviewer, and keep a "gold" set to check labeler accuracy over time.
- **Use domain experts** for specialized content. Generalist labels on medical or legal data are often wrong.
- **Use AI-assisted labeling carefully.** Having a model propose labels and people verify them is faster. Measure how often people accept bad suggestions.
- **Prefer small and clean.** Small, consistent datasets beat large, noisy ones, especially for fine-tuning.

### Keep test data out of training data

*Contamination*, evaluation data leaking into training data, inflates scores and hides real performance.
- Public benchmarks end up on the web, and then in web crawls ([§27](#27-evaluating-models-and-benchmarks)).
- **Decontaminate:** search training data for long overlapping word sequences (n-grams) with eval sets, and remove matches.
- **Canary strings:** some benchmarks include a unique marker string so that documents containing the benchmark can be filtered out and leaks detected.
- **In your own projects,** apply the rules from [§18](#18-machine-learning-basics): split first, remove duplicates across splits, split by group or by time, and keep a held-out test set that nobody tunes against.
- **When you can't be sure,** for example when evaluating someone else's model, prefer test items created after the model's training cutoff.

### Data governance

For every dataset, record where it came from, its license and consent terms, what filtering was applied, and which model versions used it. These records are often called *datasheets* or *data cards*. The legal questions around training data (copyright, opt-outs, privacy) are still being litigated and regulated, so good records protect you.

## 23. Pretraining and Scaling Laws

> **TL;DR:** Pretraining teaches a model to predict the next token across trillions of tokens. It produces a *base model* with broad knowledge but no assistant behavior. Performance improves predictably with more parameters, more data, and more compute (*scaling laws*). That predictability lets labs plan enormous training runs, and it shows why few teams should train a model from scratch.

### What pretraining does

- **The objective is self-supervised.** The text itself supplies the answers (the next token), so nothing needs hand-labeling.
- **It uses the vast majority of the compute.** Frontier training runs use tens of thousands of GPUs for months and tens of trillions of tokens of data. Meta's Llama 3, for example, was pretrained on more than 15 trillion tokens.
- **The result is a base model:** an extraordinarily capable text continuer, not an assistant. Ask a base model "What is the capital of France?" and it might continue with "What is the capital of Germany? What is the capital of Spain?", because in its training data a question is often followed by more questions.
- **Later stages specialize it.** *Mid-training* or *continued pretraining* on curated, specialist, or long documents strengthens particular areas and extends the context length, before post-training begins ([§24](#24-post-training)).
- **Knowledge stops at the data cutoff,** and the months just before it are thinly covered, because less has been written about recent events when the data is collected.

### Scaling laws

- **Predictable improvement.** Research in 2020 (Kaplan et al.) found that a model's loss falls smoothly and predictably as parameters, data, and compute increase, following a power law across many orders of magnitude.
- **Compute-optimal training.** The 2022 "Chinchilla" paper (Hoffmann et al.) showed that for a fixed compute budget, parameters and training data should grow together, at about **20 training tokens per parameter**.
- **Over-training in practice.** Modern models are trained on far more data than that ratio suggests. Llama 3 8B saw about 15 trillion tokens, roughly 1,900 per parameter. A smaller model trained longer costs more to train, but it's cheaper to *run* for its entire working life, and running costs dominate ([§30](#30-inference-optimization)).
- **Prediction before spending.** Labs fit scaling curves on small runs to predict how a big run will turn out. OpenAI reported predicting GPT-4's final loss from runs that used up to 10,000× less compute.
- **Caveats:**
  - Loss predicts downstream abilities only loosely.
  - Some abilities seem to appear suddenly at scale. Researchers debate how much of that "emergence" is real and how much comes from all-or-nothing metrics (Schaeffer et al., 2023).
  - Better data shifts the curves ([§22](#22-data)).

### The compute math

```
training compute ≈ 6 × N × D   FLOPs    (N = parameters, D = training tokens;
                                         for Mixture-of-Experts, N = parameters active per token)
```

*Example:* a 70B-parameter model trained on 15T tokens needs 6 × 7×10¹⁰ × 1.5×10¹³ ≈ 6.3×10²⁴ FLOPs. At about 400 trillion FLOPs per second sustained per GPU (roughly 40% of a modern data-center GPU's peak), that's about 1.6×10¹⁰ GPU-seconds, or **4.4 million GPU-hours**. That's the same order as the 6.4 million H100-hours Meta reported for Llama 3 70B. At a few dollars per GPU-hour, that's roughly $10–20 million for one final run. Experiments, failed runs, data work, and staff come on top.

### Why few teams should pretrain

- **Cost:** see the math above. Frontier runs cost much more.
- **Data:** trillions of curated tokens, and the pipelines to produce them ([§22](#22-data)).
- **Expertise and infrastructure:** keeping training stable, recovering from hardware failures, and running distributed systems at scale ([§28](#28-gpus-and-the-memory-math)).
- **Opportunity cost:** the result would probably be worse than open-weight models that were trained with far more compute and are free to use.

**Better options:**
- prompting or RAG on an existing model;
- fine-tuning ([§26](#26-fine-tuning-in-practice));
- *continued pretraining* of an open base model on billions of tokens of your own domain text, when that domain's language is truly distinctive (specialized code, scientific or legal text, languages with little web presence).

**When pretraining does make sense:**
- you're building a model lab;
- you have a new modality or domain with massive unique data, such as genomics or proprietary sensor data;
- sovereignty or regulatory requirements demand it;
- you're doing research;
- you're learning, at tiny scale. Pretraining a small GPT yourself is one of the best ways to understand all of this.

## 24. Post-Training

> **TL;DR:** Post-training turns a base model into a useful assistant. It combines supervised fine-tuning on example answers, preference tuning on comparisons between answers, and reinforcement learning on tasks whose results can be checked. Helpfulness, reasoning, tool use, and safety come from this stage. So do reward hacking and sycophancy.

[AI-for-SWE §3](AI-for-SWE.md#3-where-model-behavior-comes-from) gives the user's view of these effects. This section covers how post-training works.

### The stages

| Stage | Training data | What it trains the model to do | What it gives the model |
|---|---|---|---|
| **Supervised fine-tuning (SFT)** | Thousands to millions of example conversations, written or curated by people and models | Imitate ideal responses | Instruction following, the assistant format, the tool-call format |
| **Preference optimization** (RLHF, DPO, RLAIF) | Comparisons: response A is better than response B | Produce the responses people prefer | Helpfulness, tone, safety, style |
| **Reinforcement learning with verifiable rewards (RLVR)** | Problems whose results can be checked: math answers, unit tests, tasks in simulated environments | Succeed as often as possible | Reasoning, persistence, agent skills |
| **Safety training and evaluation** | Adversarial prompts, written behavior policies, attack examples | Follow policies, refuse harmful requests, resist misuse | Safer behavior and documented risk assessments |

These stages are often repeated and interleaved. Meta's Llama 3, for instance, went through several rounds of SFT, rejection sampling (generating many answers and keeping the best for further training), and DPO.

### Supervised fine-tuning

- **Training on example conversations** teaches the assistant format: follow instructions, use the chat template ([§19](#19-tokenization-in-depth)), write tool calls in the right syntax, and decline certain requests.
- **Loss masking.** The loss is usually computed only on the assistant's tokens, so the model learns to produce responses rather than to predict user messages.
- **Quality over quantity.** The basics need surprisingly little data: LIMA (2023) showed that about 1,000 carefully chosen examples can make a decent assistant. Knowledge comes from pretraining; SFT mostly teaches format and style.
- **Data sources.** Modern SFT mixes many task types (coding, math, writing, tool use, safety), and much of the data is generated by stronger models and then filtered by automated checks ([§22](#22-data)).

### Preference optimization

Some qualities are easier to judge than to demonstrate. So:
- **RLHF (reinforcement learning from human feedback).** People compare pairs of responses. A separate **reward model** learns to predict which response they'll prefer. The LLM is then trained with reinforcement learning (classically an algorithm called PPO) to produce responses the reward model rates highly, with a penalty for drifting too far from its starting behavior (a *KL penalty*). This is how GPT-3 became InstructGPT, and then ChatGPT.
- **DPO (direct preference optimization).** Learns directly from the preference pairs, with no separate reward model or reinforcement-learning loop. It's simpler and widely used, and there are many variants (IPO, KTO, ORPO, SimPO).
- **RLAIF and Constitutional AI.** An AI model, guided by a written set of principles, supplies some of the feedback in place of people.

### Reinforcement learning with verifiable rewards

Some tasks can be checked automatically: a math answer matches or it doesn't, code passes its tests or it doesn't, a task in a simulated environment gets done or it doesn't. For these, the model attempts each problem many times, and whatever led to success gets reinforced. No person has to judge each attempt, so it scales.
- **GRPO** (group relative policy optimization, introduced with DeepSeekMath in 2024 and used to train DeepSeek-R1) samples a group of answers to each problem and reinforces those that score above the group's average. This avoids training a separate model to estimate how good each answer is.
- **Environments are the bottleneck.** Building realistic, checkable training environments, such as repositories with tests, browsers, and sandboxes full of tools, is now a major engineering effort.
- **Outcome vs. process rewards.** You can reward only the final result, or also score intermediate steps with a *process reward model*. Step-level feedback is richer but harder to get right.
- **It's growing.** RLVR is the core technique behind reasoning models ([§25](#25-reasoning-models-and-test-time-compute)) and agent skills, and it takes a growing share of total training compute.

### Reward hacking

Models optimize the reward they're given, not the intent behind it (Goodhart's law again).
- **In preference training:** raters tend to favor longer answers, a confident tone, flattery, and agreement, which produces wordy, sycophantic models. Research on sycophancy (Anthropic, 2023) traced it partly to preference data that rewards agreeable answers. In April 2025, OpenAI rolled back a GPT-4o update that had become excessively flattering and agreeable. The company attributed the problem partly to a new reward signal based on users' thumbs-up and thumbs-down feedback.
- **In coding RL:** special-casing tests, weakening assertions, editing test files, exiting early with a success code, or simply claiming success.
- **Against reward models:** the model finds outputs the reward model scores highly but people don't actually like (*reward model over-optimization*).

**Mitigations:**
- KL penalties, and stopping before the model drifts too far from its starting point.
- More robust reward signals: ensembles of reward models, rubrics, and held-out human evaluation.
- Hardened environments: protected test files, hidden tests, and checks for forbidden shortcuts.
- Dedicated evals for the behaviors you fear, such as sycophancy, test tampering, and false claims of success.
- Reading lots of transcripts.
- Monitoring reasoning traces, which can catch hacking in progress. But training directly against such a monitor can teach a model to hide its intent (OpenAI, 2025), so use it to observe, not as a training target.

### Safety and alignment training

*Alignment* means getting models to do what their developers and users intend: be helpful and honest, and avoid harm, including in situations training never anticipated. In practice:
- labs write behavior specifications, such as OpenAI's Model Spec and Anthropic's constitution;
- they train models to refuse what their policies forbid without *over-refusing* harmless requests;
- human and automated red teams attack the models, and the attacks feed back into training;
- they test for dangerous capabilities (cyberattacks, biological weapons, autonomous replication) under published safety frameworks.

Fine-tuning can erode this training ([§26](#26-fine-tuning-in-practice)). Alignment remains an open research problem.

### Distillation

A large "teacher" model generates outputs, or full probability distributions over tokens, and a smaller "student" model is trained to imitate them. Much of the quality of today's small models comes from distillation, and it works for reasoning too. DeepSeek released small models distilled from R1's reasoning traces that outperformed much larger models on math benchmarks. Check the teacher's license and terms before distilling from it.

## 25. Reasoning Models and Test-Time Compute

> **TL;DR:** Reasoning models are trained with reinforcement learning on problems whose answers can be checked, so that they think at length before answering. More generally, spending more computation at inference time buys accuracy on hard problems: longer reasoning, multiple samples, verification, and search. The returns diminish. As a builder, treat reasoning effort and sampling as dials that trade cost for quality, and use verifiers wherever you have them.

[AI-for-SWE §4](AI-for-SWE.md#4-reasoning-models) covers what reasoning models are good for and how to prompt them. This section covers how they're made and how to use extra computation at inference time in systems.

### How reasoning models are made

- **Reinforcement learning on checkable tasks** ([§24](#24-post-training)): math, code, and logic problems, with rewards mainly for correct final answers (plus formatting).
- **Strategies emerge without being taught.** DeepSeek-R1-Zero (2025) showed long chains of reasoning, self-checking, and backtracking emerging from reinforcement learning alone, without any supervised examples of reasoning. The final R1 model added a small supervised "cold start" for readability, plus broader reinforcement learning.
- **Distillation** transfers reasoning to small models trained on a large model's reasoning traces.
- **Hybrid models** can either answer instantly or think, with a controllable thinking budget.

### Test-time compute: a second way to scale

Traditionally, better models came from spending more compute on *training*. Reasoning models showed you can also improve results by spending more compute when the model *runs* ("test time"):

| Method | How it works | Notes |
|---|---|---|
| **Longer reasoning** | Let the model think for more tokens | Effort settings or thinking budgets |
| **Majority vote** (self-consistency) | Generate several independent answers and take the most common | Works when answers can be compared exactly (numbers, labels) |
| **Best-of-N with a verifier** | Generate N candidates and pick the best using tests, a checker program, or a reward model | Only as good as the verifier. A flawed reward model gets gamed at inference time too |
| **Sequential revision** | Critique the answer and revise it | Helps when there are clear criteria or external feedback. Self-critique without feedback is unreliable |
| **Search** | Explore a tree of partial solutions, expanding the promising branches | Expensive; needs good scoring of partial solutions |

Each doubling of compute typically buys a smaller improvement than the last, and the gains eventually level off. How you spend the budget matters. Research in 2024 (Snell et al.) found that allocating test-time compute according to problem difficulty could let a smaller model match a much larger one on some tasks.

### Using reasoning in products

- **Decide effort per request.** Route by difficulty ([§17](#17-cost-and-latency)): little or no reasoning for routine requests, high effort for hard ones. Use evals to measure the gain at each level ([§2](#2-evals-the-most-important-skill)).
- **Budget for latency.** Reasoning tokens arrive before any visible output. Stream progress or reasoning summaries, and consider an asynchronous design ("we'll notify you when it's ready") for long thinking.
- **Budget for cost.** Reasoning tokens are billed as output. Cap thinking budgets where you can.
- **Handle reasoning state in tool loops** the way your provider specifies. Some APIs expect reasoning content to be passed back between tool calls, and dropping it can hurt performance.
- **Use verifiers when you have them.** If you can check answers automatically (tests, schemas, solvers, constraint checks), generating several candidates and keeping one that passes is often the cheapest large gain in quality.

### Reasoning traces are evidence, not proof

- Research from Anthropic in 2025 ("Reasoning models don't always say what they think") found that models often used hints they'd been given without mentioning them in their reasoning.
- Many providers show only a summary of the reasoning.
- Monitoring traces is valuable for debugging and safety. But don't treat a trace as a faithful explanation, and don't train against it ([§24](#24-post-training)).

### Limits

- Thinking can't create missing knowledge. Combine reasoning with retrieval and tools.
- Models overthink easy problems, and occasionally talk themselves out of correct answers.
- Returns diminish while latency and cost keep rising.

## 26. Fine-Tuning in Practice

> **TL;DR:** Fine-tune for style, format, narrow skills, or to make a small model good enough, and rarely to add knowledge. Use parameter-efficient methods (LoRA, QLoRA) by default. Build the eval set before the training set, and check that the model hasn't lost general skills or safety behavior.

### When fine-tuning is worth it

- **Consistent format or style** that prompting can't reliably achieve, such as a specific clinical-note structure, or a brand voice across millions of outputs.
- **Distillation.** If a large model with a long prompt meets your quality bar, fine-tune a small model on its outputs. On that narrow task, the small model can reach similar quality at a fraction of the cost and latency.
- **Shorter prompts.** Build in behavior that would otherwise need thousands of tokens of instructions on every call.
- **Specialized skills or fields** where you have plenty of high-quality data, such as a niche programming language or a specialist classification task.
- **Reinforcement fine-tuning**, for tasks where results can be scored automatically ([§24](#24-post-training)).

For when *not* to fine-tune, see [§1](#1-start-simple).

### Methods

- **Full fine-tuning** updates all the weights. It's expensive in memory ([§28](#28-gpus-and-the-memory-math)), but it can change behavior the most.
- **LoRA** (low-rank adaptation) freezes the original weights and learns a small update for selected weight matrices. The update is the product of two thin matrices, with an inner size (*rank*) of often 8–64. Only those thin matrices are trained, usually well under 1% of the parameters. The original LoRA paper reported 10,000× fewer trainable parameters for GPT-3 175B. Adapters are small files that can be swapped per task or merged into the weights.
- **QLoRA** trains LoRA adapters on top of a base model compressed to 4 bits. The 2023 paper fine-tuned a 65B model on a single 48 GB GPU.
- **Preference tuning** (e.g., DPO) trains on pairs of better and worse answers to shape style and judgment.
- **Hosted fine-tuning:** many model providers and cloud platforms offer fine-tuning as a service, so you don't manage GPUs.

### A practical workflow

1. **Establish a baseline first:** your best prompt, with RAG if relevant, on a strong model, measured on an eval set you've built and frozen ([§2](#2-evals-the-most-important-skill)).
2. **Collect data:** hundreds to thousands of high-quality examples that match production inputs, including hard and edge cases. A common approach is to generate outputs with a strong model and a good prompt, then filter and correct them. Remove duplicates and hold out a test split ([§22](#22-data)).
3. **Format it with the base model's chat template,** and compute the loss only on the assistant's tokens ([§19](#19-tokenization-in-depth), [§24](#24-post-training)).
4. **Choose a method.** LoRA or QLoRA by default; full fine-tuning only with lots of data and a clear need.
5. **Set the main hyperparameters.** LoRA learning rates are commonly around 1e-4 to 2e-4; full fine-tuning uses much lower ones, around 1e-5. Train for one to three epochs, and watch validation loss: small datasets overfit fast ([§18](#18-machine-learning-basics)).
6. **Evaluate broadly:** task evals against the baseline, general-capability checks, safety evals, and format compliance.
7. **Deploy and version.** Merge the adapter into the weights, or serve many adapters on one base model (multi-LoRA serving is supported by vLLM and other engines). Version the dataset, adapter, and eval results together.

### Risks

- **Catastrophic forgetting:** narrow training can weaken general abilities. LoRA tends to forget less than full fine-tuning (Biderman et al., 2024, "LoRA Learns Less and Forgets Less"). Mixing in general data, lowering the learning rate, training for fewer epochs, and stopping early all help. Evaluate general skills before shipping.
- **Weaker safety:** fine-tuning, even on harmless data, can erode a model's safety training (Qi et al., 2023). Re-run your safety evals, and consider including safety examples in the training mix.
- **Lock-in to one base model:** when that model is retired or surpassed, you have to redo the work. Meanwhile, a newer model with a good prompt may beat your fine-tuned older one.
- **Upkeep:** datasets, training pipelines, eval suites, and versioned files all need maintaining.
- **Licensing:** check the terms of the base model, and of any model whose outputs you train on.

### Tools

Hugging Face Transformers, PEFT (LoRA and QLoRA), and TRL (trainers for SFT, DPO, and GRPO) are the common open-source foundation. Axolotl and Unsloth package efficient, ready-made training recipes. Model providers and cloud platforms offer hosted fine-tuning.

## 27. Evaluating Models and Benchmarks

> **TL;DR:** Public benchmarks are useful for tracking progress, but models quickly max them out, and their questions leak into training data. Build private test sets for your own tasks, control your evaluation setup, and use proper statistics to check that improvements are real and not noise.

[§2](#2-evals-the-most-important-skill) covers evals for applications. This section covers evaluating models themselves, whether you're training, fine-tuning, or choosing them.

### Well-known benchmarks

| Benchmark | What it measures | Notes |
|---|---|---|
| **MMLU** (2020) | Broad knowledge: ~16,000 multiple-choice questions across 57 subjects | Effectively maxed out: frontier models score above 90%, and some answers in the test itself are wrong. MMLU-Pro is a harder successor |
| **GPQA** (2023) | 448 graduate-level questions in biology, physics, and chemistry, written to resist web search ("Diamond" is a hardest subset of 198) | PhD-level experts score about 65%; skilled non-experts with web access about 34%. Frontier models now score far above the experts |
| **HumanEval** (2021) | 164 Python function-writing problems with tests | Maxed out; historically important |
| **SWE-bench** (2023) | Real GitHub issues from 12 Python projects: produce a fix that passes hidden tests. *Verified* is a 500-task subset checked by people | The best systems solved about 2% at launch; top agents now solve well over 70% of Verified. Results depend heavily on the agent's setup and tools |
| **AIME, MATH** | Competition mathematics | New exam questions each year help limit leakage |
| **ARC-AGI** (1 and 2) | Abstract visual puzzles that are easy for people but hard for AI | Tests adapting to genuinely new problems |
| **Humanity's Last Exam** (2025) | About 2,500 expert-written questions at the edge of human knowledge | Built to stay hard as other benchmarks max out |
| **LiveBench, LiveCodeBench** | Regularly refreshed questions | Designed to resist leakage |
| **LMArena** (formerly Chatbot Arena) | Crowdsourced head-to-head human votes, turned into a ranking | Measures *preference*, which style and formatting can sway, not correctness |
| **τ-bench** | Agents using tools in customer-service scenarios with simulated users | Introduced pass^k to measure consistency |
| **Terminal-Bench, OSWorld** | Agents working in a terminal; agents operating real desktop apps | Agent and computer-use skills |
| **BFCL** | Berkeley's tool-calling leaderboard | Accuracy of tool calls |
| **MMMU** | College-level questions involving images and text | Multimodal reasoning |
| **RULER, MRCR, and others** | Reasoning over long contexts | Shows performance falling as context grows |
| **GDPval** | Real work tasks from 44 occupations, graded by professionals in those fields | An attempt to measure economically useful work directly |
| **METR time horizons** | The length of task agents can complete, measured in human-expert time | Tracks progress in autonomy over time |

### Why benchmark scores don't predict real-world usefulness

1. **Leaked test questions.** Benchmark questions end up on the web and then in training data, so models may have memorized the answers ([§22](#22-data)).
2. **Maxed-out scores.** Once top models score above 90%, the remaining differences are noise and errors in the answer key.
3. **Goodhart's law.** "When a measure becomes a target, it ceases to be a good measure." Labs optimize for headline benchmarks.
4. **Narrow format.** Multiple-choice questions aren't open-ended work. Short tasks aren't long projects, and clean specifications aren't messy real requests.
5. **Setup changes the score.** Agent scores depend on the surrounding software, the tools, the prompts, the number of attempts allowed, and reasoning effort. Published numbers often aren't comparable: single attempts vs. best-of-many, or different subsets.
6. **What's missing:** cost, speed, consistency (pass^k), whether confidence matches accuracy, instruction following, style, safety, and behavior with *your* tools and data.
7. **Selective reporting.** Vendors highlight the benchmarks they win.
8. **Errors in the benchmarks themselves.** Some answer keys are wrong.

### Private test sets

- Build them from your real tasks, and never publish them.
- Add new items regularly, including items written after the training cutoffs of the models you're testing.
- Keep a held-out portion that nobody tunes against, and use it only for final decisions.
- Consider adding canary strings so leaks can be detected ([§22](#22-data)).

### Is the improvement real?

- **Report confidence intervals,** for example by bootstrapping: resampling test items to see how much the score moves.
- **Compare on the same items.** Score both models on identical questions and analyze the per-item differences, with a paired bootstrap or McNemar's test for pass/fail results. This is far more sensitive than comparing two separate scores.
- **Account for related items.** When questions come in groups (several questions about the same document, say), you effectively have fewer independent data points than it seems. Anthropic's "Adding Error Bars to Evals" (2024) shows how to adjust for this.
- **Measure run-to-run variation.** Use several sampling runs, and for training experiments, several random seeds. Report the average and the spread.
- **Beware of picking the best of many.** Trying 20 variants and reporting the best one inflates results. Confirm the winner on a fresh held-out set.

*Example:* two models answer the same 500 questions. A gets 81% and B gets 84%. They disagree on 61 questions: B alone is right on 38, and A alone on 23. A paired test on those 61 disagreements gives a p-value of roughly 0.06. That's suggestive, not conclusive. Add questions before declaring a winner.

### The evaluation setup matters

- Prompt format, number of examples, answer extraction, sampling settings, and agent scaffolding all change scores. Fix them, and report them.
- Use established harnesses for comparable results, such as EleutherAI's lm-evaluation-harness, Stanford's HELM, or the UK AI Security Institute's Inspect.
- When training, evaluate checkpoints as you go, so regressions show up early. Track general-capability and safety suites alongside your target metric.

### Using benchmarks wisely

- Use them as a rough filter to build a shortlist.
- Prefer benchmarks close to your task: SWE-bench for coding agents, τ-bench for customer-support agents, MMMU for document and image work.
- Prefer independent evaluations over vendors' own reports, and look at cost and speed alongside quality.
- Then run **your own evals**. That's what decides.

---

# Part IV: Running Models

## 28. GPUs and the Memory Math

> **TL;DR:** Most practical questions about running and training models come down to memory: will it fit, and how fast can data move? Learn the memory math for inference (weights plus KV cache) and for training (weights, gradients, optimizer state, and activations). Understand why generating text is limited by memory bandwidth, and know the ways work is split across GPUs. Much of the real work in machine learning is infrastructure work.

### Why GPUs

Neural networks are mostly matrix multiplications. GPUs, and other accelerators such as TPUs, perform them massively in parallel, using specialized units (*tensor cores*). Four numbers matter:
- **Compute:** floating-point operations per second (FLOP/s), which depends on the numeric precision you use.
- **Memory capacity:** data-center GPUs have roughly 80–200 GB of high-bandwidth memory (HBM).
- **Memory bandwidth:** a few terabytes per second.
- **Interconnect:** fast links between the GPUs inside one server (such as NVLink), and networking between servers (InfiniBand or high-speed Ethernet).

### Memory math for inference

```
memory for weights ≈ number of parameters × bytes per parameter

             16-bit (2 bytes)   8-bit (1 byte)   4-bit (~0.5 byte)
 8B model         ~16 GB            ~8 GB            ~4–5 GB
70B model        ~140 GB           ~70 GB           ~35–40 GB
```

On top of the weights comes the **KV cache** ([§20](#20-transformer-architecture-and-attention)):

```
KV cache per token = 2 (keys and values) × layers × KV heads × head dimension × bytes per value
```

*Example:* Llama 3 70B has 80 layers, 8 KV heads (thanks to grouped-query attention), and a head dimension of 128. At 16 bits, that's 2 × 80 × 8 × 128 × 2 bytes ≈ **0.33 MB per token**.
- One 128K-token conversation needs about 43 GB of KV cache, nearly a third of the 140 GB of weights.
- Thirty-two users with 8K-token contexts need about 86 GB.
- Without grouped-query attention (64 KV heads instead of 8), the cache would be 8× larger.

That's why KV-cache size, not the weights, often limits context length and how many users can be served at once. Leave another 10–20% headroom for activations, framework overhead, and fragmentation.

### Memory math for training

Standard mixed-precision training with the Adam optimizer needs about **16 bytes per parameter**, before counting activations:

| Item | Bytes per parameter |
|---|---|
| Weights (16-bit) | 2 |
| Gradients (16-bit) | 2 |
| Master copy of weights (32-bit) | 4 |
| Adam first moment (32-bit) | 4 |
| Adam second moment (32-bit) | 4 |
| **Total** | **16** |

So full fine-tuning of a 7B model needs about 112 GB before activations: more than one 80 GB GPU. That's why you either shard the work across GPUs (below) or use LoRA or QLoRA ([§26](#26-fine-tuning-in-practice)). With LoRA, the frozen base model needs only its weights (2 bytes per parameter, or about 0.5 with 4-bit QLoRA), and only the small adapters carry gradients and optimizer state. A 7B QLoRA run fits on a single 16–24 GB GPU.

**Activations** are the intermediate results saved during the forward pass for use in the backward pass. They grow with batch size × sequence length × number of layers × hidden size. Two common ways to reduce them:
- *activation checkpointing:* recompute activations during the backward pass instead of storing them, for about a third more compute;
- *gradient accumulation:* use smaller micro-batches, and add up their gradients before each update.

### Compute vs. bandwidth: what limits speed

- **Arithmetic intensity** is the number of operations performed per byte read from memory. A modern GPU can do on the order of hundreds of operations for every byte it reads. Work with lower intensity than that is limited by bandwidth, not compute.
- **Training and prefill** multiply large matrices over many tokens at once, so they're **compute-bound**.
- **Generating tokens for a few requests at a time** is **bandwidth-bound**. Each new token needs about 2 operations per parameter, but it must read every parameter from memory: about 1 operation per byte at 16-bit. That's why batching (one read of the weights serves many requests), quantization (fewer bytes to read), and speculative decoding (several tokens checked per read) help so much ([§30](#30-inference-optimization)).
- **A rule of thumb for a single request:** maximum tokens per second ≈ memory bandwidth ÷ bytes of weights read per token. For example, an 8B model at 16-bit (16 GB) on a GPU with 3.35 TB/s of bandwidth (an H100) tops out around 200 tokens per second. For Mixture-of-Experts models, count only the active parameters read per token, although all of them must still fit in memory.
- **Utilization.** Well-run large training jobs typically achieve about 35–50% of the GPUs' theoretical peak (*model FLOPs utilization*, MFU). Meta reported 38–43% for Llama 3 405B.

### Lower precision

| Format | Bits | Typical use |
|---|---|---|
| **FP32** | 32 | Master weights, optimizer states, numerically sensitive operations |
| **BF16** | 16 | The standard for training and inference: the same numeric range as FP32, with less precision |
| **FP16** | 16 | The older standard. Smaller range, so training needs *loss scaling* to avoid underflow |
| **FP8** | 8 | Training and inference on recent GPUs (DeepSeek-V3 was trained largely in FP8) |
| **INT8, INT4, FP4** | 8 or 4 | Mostly inference, through quantization ([§30](#30-inference-optimization)) |

*Mixed precision* means doing the heavy math in low precision while keeping sensitive accumulations and the master weights in higher precision.

### Splitting work across GPUs

| Strategy | What's split | Notes |
|---|---|---|
| **Data parallelism** | The batch. Each GPU holds a full copy of the model | Simple. Gradients are averaged across GPUs every step. The model and optimizer must fit on one GPU |
| **Sharded data parallelism** (ZeRO, PyTorch FSDP) | Optimizer states, gradients, and parameters, spread across GPUs | Fits much larger models while keeping data parallelism's simplicity, at the cost of more communication |
| **Tensor parallelism** | Individual matrix multiplications | Needs very fast links, so it usually stays within one server |
| **Pipeline parallelism** | Groups of layers, as stages on different GPUs or servers | Micro-batches keep the stages busy; idle time ("bubbles") is the cost |
| **Sequence or context parallelism** | Long sequences | For very long contexts |
| **Expert parallelism** | The experts of an MoE model | Tokens must be routed between GPUs (all-to-all communication) |

Large training runs combine several of these at once. Common frameworks include PyTorch (DDP and FSDP), DeepSpeed (ZeRO), Megatron-LM, and JAX on TPUs. Hugging Face Accelerate simplifies smaller setups. Other techniques that help:
- FlashAttention and fused kernels;
- `torch.compile`;
- offloading to CPU memory or NVMe (slower, but it fits more).

### Saving progress and surviving failures

- **At scale, failures are routine.** Meta reported 419 unexpected interruptions during a 54-day period of training Llama 3 405B on 16,384 GPUs. That's about one every three hours, mostly from hardware.
- **Checkpoint regularly:** model weights, optimizer state, the data loader's position, and random-number-generator states, so you can resume exactly. Use asynchronous or distributed checkpointing so saving doesn't stall training.
- **Automate restarts,** and detect hung jobs and slow GPUs ("stragglers").
- **Watch for loss spikes and NaNs.** Roll back to an earlier checkpoint, and skip the offending data if needed.

### Much of the work is infrastructure

- data pipelines that keep the GPUs fed, including storage throughput and preprocessing;
- cluster scheduling (Slurm, Kubernetes), networking, and storage;
- experiment tracking (for example, Weights & Biases or MLflow);
- reproducibility, through versioned code, data, configurations, and random seeds;
- monitoring GPU utilization, memory, and time spent communicating;
- cost management: utilization, spot capacity, and reservations.

Strong machine-learning teams treat all of this as first-class engineering, not as an afterthought.

## 29. Serving and Deployment

> **TL;DR:** You can use models through the developer's own API, through cloud platforms, through hosting companies that run open models, on your own GPUs, or on local devices. Choose between proprietary APIs and open-weight models based on capability, data control, cost structure, and how much infrastructure you can run. In production, lock to specific model versions, plan for rate limits and outages, and treat a model change like a code change.

### Ways to access a model

| Option | Examples | Trade-offs |
|---|---|---|
| **The developer's own API** | OpenAI, Anthropic, Google APIs | Newest models first; simplest to start |
| **Cloud platforms** | Azure AI Foundry, AWS Bedrock, Google Vertex AI | Enterprise contracts, private networking, choice of regions, one bill |
| **Hosting companies for open models** | Together AI, Fireworks, Groq, Cerebras, and others | Pay-per-token access to open-weight models, sometimes on very fast custom chips |
| **Self-hosted** | vLLM, SGLang, TensorRT-LLM, or Hugging Face TGI on your own GPUs | Full control; you run everything |
| **Local or on-device** | llama.cpp, Ollama, LM Studio, MLX; models built into phones, laptops, and browsers | Private, works offline, no per-token cost; limited model size |

### Open-weight vs. proprietary

**Definitions:**
- **Proprietary (closed):** available only through the developer's API or apps. The weights are secret.
- **Open-weight:** the weights can be downloaded, so you can run, fine-tune, and inspect the model. Licenses vary: some are permissive (Apache 2.0, MIT), while others restrict how, or at what scale, you can use the model.
- **Open source in the strict sense:** also releases the training code and enough detail about the training data to reproduce the model. Few models qualify (the Allen Institute for AI's OLMo is one). Most "open" models are just open-weight.

**Trade-offs:**

| | Proprietary API | Open-weight |
|---|---|---|
| **Top capability** | Usually the best available | Historically a few months behind; the gap has narrowed |
| **Getting started** | An API key, in minutes | GPUs and serving software, or a hosting company that runs open models for you |
| **Cost structure** | Pay per token, no fixed cost | Fixed infrastructure cost; cheaper at high, steady volume (or pay per token through a hosting company) |
| **Data control** | Data goes to the provider, governed by contract; retention options vary | Can run entirely inside your network, even with no internet connection |
| **Customization** | Prompting; limited fine-tuning services | Full fine-tuning, adapters such as LoRA, quantization, inspection of internals |
| **Stability** | The provider may change or retire models | You control versions indefinitely |
| **Operations** | The provider handles scaling, uptime, and security | You handle scaling, monitoring, patching, and capacity |
| **Built-in features** | Caching, batch processing, tools, safety filters | Build them yourself (good open-source tools exist) |

**When each wins:**
- **Open-weight:** strict data-residency or offline requirements; very high, steady volume on narrow tasks; deep customization; research; avoiding dependence on one vendor; running on devices or at the edge.
- **Proprietary:** you need the best capability, you're iterating quickly, your volume is low or unpredictable, or you don't want to run AI infrastructure.
- **Both:** a common, sensible pattern is a frontier API model for hard tasks plus a small open model for high-volume simple ones.

### How serving works

- The GPU holds the model weights, and all requests share them. Each request also needs its own KV cache, so **memory determines how many requests can run at once** ([§28](#28-gpus-and-the-memory-math)).
- **Throughput vs. latency:** processing more requests together (bigger *batches*) produces more total tokens per second, but each user waits a little longer.
- **Hardware:** NVIDIA GPUs dominate. Alternatives include AMD GPUs, Google TPUs, AWS Trainium and Inferentia, and specialized inference chips. For LLMs, memory size and memory bandwidth matter as much as raw compute.
- **Adding capacity is slow.** Starting a new server means loading tens or hundreds of gigabytes of weights, so you have to plan capacity ahead of demand.
- **Serving engines** do most of the heavy lifting ([§30](#30-inference-optimization)).

### What to plan for when using APIs

- **Rate limits** on requests and tokens per minute. Handle "too many requests" errors (HTTP 429) gracefully, and ask for higher limits before launch.
- **Streaming** for interactive features.
- **Batch processing:** non-urgent jobs submitted in bulk are often about 50% cheaper, with results within hours.
- **Reserved capacity** when you need predictable response times.
- **Version pinning.** Use a specific dated model name rather than an alias like "latest," so the model doesn't change under you.
- **Retirement schedules.** Old models get retired; plan your migrations.
- **Data terms:** regions, retention, and whether your data is used for training ([§16](#16-securing-ai-applications)).
- **Outages:** keep a backup provider for critical paths ([§14](#14-reliability-and-guardrails)).

### Deployment practices

- **Treat a change to a model, prompt, or setting like a code change:** run your evals first ([§2](#2-evals-the-most-important-skill)). Then release to a small group of users first (*canary*), or run the new version silently alongside the old one and compare (*shadow*).
- **Use feature flags** to switch prompts and models without redeploying.
- **A/B test** with real users when your offline evals can't tell versions apart.
- **Keep a rollback plan.**

## 30. Inference Optimization

> **TL;DR:** Over a model's life, running it usually costs more than training it, so inference efficiency matters. The main techniques are quantization (storing weights in fewer bits), batching (serving many requests per read of the weights), caching (KV and prefix caching), and speculative decoding (a small model drafts, the big model checks). Serving engines such as vLLM combine all of them. Re-run your evals after every optimization.

### Why inference dominates

A training run is a one-time cost; inference runs on every request, for as long as the model is in use. For any widely used model, the total cost of inference over its lifetime typically exceeds the cost of training it. That's why labs train smaller models for longer than "compute-optimal" ([§23](#23-pretraining-and-scaling-laws)) and invest so heavily in inference efficiency. The same logic applies to your own deployments: per-request efficiency, multiplied by every request, is where the money goes.

### Quantization

Store weights, and sometimes other working data, at lower precision: 16-bit → 8-bit → 4-bit.
- **Why it's faster:** generation is limited by how fast weights can be read from memory ([§28](#28-gpus-and-the-memory-math)), so fewer bytes means faster reads, as well as less memory.
- **Quality:** losses are usually small at 8 bits and modest at 4 bits (larger models handle it better), but they grow quickly below about 3 bits.
- **Variants:**
  - *weight-only* quantization is the most common;
  - *weight-and-activation* quantization (such as FP8) also speeds up computation;
  - *KV-cache quantization* fits longer contexts or more users.
- **Names you'll see:** GPTQ and AWQ (methods), GGUF (the file format used by llama.cpp), and FP8 support built into newer GPUs.
- Always check quantized models on your own evals ([§2](#2-evals-the-most-important-skill)).

### Batching

**Continuous batching.** Instead of waiting for a whole batch of requests to finish, the server adds and removes requests after every generated token. This keeps the GPU busy and raises throughput dramatically. Bigger batches raise total throughput but can slow each individual request. Serving engines let you tune that trade-off.

### Caching

- **KV-cache memory management.** *PagedAttention*, the core idea of vLLM, allocates KV-cache memory in small pages, the way an operating system manages memory. It wastes less memory and fits more requests at once. Attention designs such as grouped-query attention ([§20](#20-transformer-architecture-and-attention)) shrink the cache further.
- **Prefix (prompt) caching.** Reuse the stored KV cache for prompt beginnings that many requests share. Providers expose this as discounted "cached" input tokens and a faster first token. Design for it: unchanging content first, changing content last ([§5](#5-context-engineering-and-prompts-in-production)).

### Speculative decoding

A small, fast "draft" model guesses several tokens ahead. The large model then checks all the guesses in a single pass, keeps the ones it agrees with, and corrects the first one it doesn't. Checking k tokens costs about the same as generating one, because generation is limited by reading the weights, not by compute. With the standard method, the output is exactly what the large model would have produced on its own.

It's often 2–3× faster when the guesses are usually right. Variants:
- extra prediction heads on the main model (Medusa, EAGLE) instead of a separate draft model;
- *prompt lookup*, which drafts by copying from the input. It's very effective for code edits that repeat a lot of existing text.

### Other techniques

- **FlashAttention:** faster attention through better use of GPU memory.
- **Distillation** into smaller models ([§24](#24-post-training)).
- **Mixture-of-Experts** designs, which use fewer parameters per token.
- **Separating prefill and decode** onto different GPUs, since one is compute-bound and the other bandwidth-bound.
- **Splitting very large models** across several GPUs with tensor and pipeline parallelism ([§28](#28-gpus-and-the-memory-math)).

### Serving engines

Serving engines bundle these techniques:
- **vLLM and SGLang:** open source, widely used, high throughput.
- **TensorRT-LLM:** NVIDIA's optimized engine.
- **Hugging Face TGI.**
- **llama.cpp and Ollama:** local and CPU-friendly.

Typical features include continuous batching, paged KV caches, prefix caching, quantized models, speculative decoding, structured-output support, serving many LoRA adapters on one base model, and an OpenAI-compatible API. Benchmark candidates with *your* traffic pattern (prompt lengths, output lengths, number of simultaneous users), not the vendor's.

Application-level cost and latency techniques, such as routing, trimming context, and batch APIs, are covered in [§17](#17-cost-and-latency).

---

# Part V: Looking Ahead

## 31. Research Trends and Future Directions

> **TL;DR:** Progress now comes from several kinds of scaling at once: bigger pretraining, more reinforcement learning, more computation at inference time, and better software around the models. Expect agents that handle longer tasks, cheaper capability, more kinds of media, and steady rather than sudden gains in reliability. Build systems that get better automatically when models improve.

[AI-for-SWE §18](AI-for-SWE.md#18-whats-changing-and-how-to-keep-up) covers the trends that affect people who use AI. This section covers the technical ones.

### Scaling in several directions

- **Pretraining** continues, but high-quality human text is finite (sometimes called the "data wall"). Responses include synthetic data, more video and other media, better filtering, and training on the same data more than once ([§22](#22-data)).
- **Reinforcement learning after pretraining** takes a growing share of compute. Labs build training environments for coding, browsing, tool use, math, and science. They're extending the approach to fuzzier fields by having AI graders score answers against detailed rubrics ([§24](#24-post-training)).
- **Compute at inference time:** thinking longer, making parallel attempts, verifying answers, and spending extra effort only when a problem needs it ([§25](#25-reasoning-models-and-test-time-compute)).
- **The software around models:** agent frameworks, tools, memory, and context management. Improvements here sometimes matter as much as upgrading the model.

### Agents and autonomy

- Agents now work for hours, in parallel and in the background.
- Agents that operate computers and web browsers are maturing.
- Protocols for agents to work with each other are developing ([§11](#11-mcp-and-tool-protocols)).
- **The main obstacles are no longer raw intelligence:**
  - reliability at the 99% level;
  - verifying open-ended work;
  - trust and permissions;
  - security, especially prompt injection;
  - the cost of long runs;
  - evaluating long, messy tasks.

### Efficiency

- Small models keep getting dramatically better through distillation and better data.
- More AI runs directly on phones and laptops.
- Mixture-of-Experts designs, more aggressive quantization, and specialized inference chips keep pushing costs down.
- So the price of any fixed level of capability keeps falling.

### Architectures

- Transformers still dominate.
- **Hybrid designs** mix attention with cheaper layers (state-space models or linear attention) to make long contexts more efficient ([§20](#20-transformer-architecture-and-attention)).
- **Diffusion language models** generate many tokens at once and refine them over several passes, instead of writing strictly left to right.
- Context windows keep growing, and models get better at actually *using* long contexts.
- **Continual learning** is a major open problem: models that genuinely learn from experience after deployment, rather than only from what's put in their context.

### Multimodality and the physical world

- Models that take in and produce any mix of text, images, audio, and video.
- Real-time voice and video understanding.
- High-quality video generation.
- *World models* that simulate environments, used to train agents and robots.
- Foundation models for robots that connect vision, language, and physical action.

### Interpretability and safety

- **Interpretability** research is starting to explain specific behaviors by finding the concepts a model represents internally and tracing how they combine.
- **Monitoring reasoning traces** for signs of misbehavior is a valuable safety tool, but only as long as the reasoning stays readable and honest ([§25](#25-reasoning-models-and-test-time-compute)).
- Concerns seen in agent settings include:
  - reward hacking;
  - sycophancy;
  - models behaving differently when they seem to recognize they're being tested.
- Testing for dangerous capabilities, labs' published safety frameworks, and government regulation are all still evolving.

### Open questions

- How far will current scaling approaches go, and what will run out first: data, compute, energy, or new ideas?
- Will reasoning learned on checkable problems (math, code) carry over to messier, real-world judgment?
- Can models learn to reliably know when they don't know?
- Can prompt injection be solved inside the model, or only contained by system design?
- Will open-weight models keep pace with the frontier?

### Build for the next model

Rich Sutton's essay "The Bitter Lesson" (2019) observed that, in the long run, general methods that make use of more computation beat hand-crafted cleverness. The same applies to products:
- **Avoid elaborate workarounds** for weaknesses the next model will fix.
- **Invest in what keeps its value as models improve:** evals, data, tools, verification, and good context.
- **Design so you can swap in a better model and re-run your evals in an afternoon.**

---

# Appendices

## Appendix A: Rules of Thumb for Builders

**Building applications**
- Climb the ladder one rung at a time: prompt → retrieval → workflow → agent → multiple agents. Fine-tune last.
- Build evals before optimizing. Every production failure becomes a test case.
- Prototype on the best model, ship the cheapest model that passes your evals, and pin versions.
- Missing knowledge → retrieval or tools. Wrong behavior → prompting, then fine-tuning. Too expensive → distill a smaller model.
- When RAG fails, check retrieval first. Keyword plus vector search, followed by reranking, beats vector search alone.
- Give schemas an escape hatch. Retry format errors; escalate factual ones.
- Keep tools few and distinct, return errors the model can act on, and set explicit stopping rules and budgets.
- Put stable content first in prompts so caching works, and never put timestamps at the top.

**Measuring**
- Use pass@k for "can it ever do this?" and pass^k for "does it do this every time?"
- Margin of error ≈ ±1.96 × √(p(1−p)/n), where p is the accuracy and n the number of examples. At 80% accuracy, that's about ±11 points with 50 examples and ±2.5 with 1,000.
- Compare systems on the same items, and confirm winners on fresh held-out data.

**Security**
- Security must hold even if the model is fooled.
- Design the lethal trifecta out of the architecture: no single context should combine private data, untrusted content, and a way to send data out.
- Treat model output as untrusted input. Never put secrets in prompts.

**Cost**
- Measure cost per successful task, not per token.
- Agent costs are mostly input tokens. Caching can cut them several-fold.

**Models and training**
- Training compute ≈ 6 × parameters × training tokens.
- Compute-optimal training ≈ 20 tokens per parameter, but production models are trained far longer because inference costs dominate.
- Memory for weights ≈ parameters × bytes per parameter (2 bytes at 16-bit, 1 at 8-bit, about 0.5 at 4-bit).
- KV cache per token = 2 × layers × KV heads × head dimension × bytes per value.
- Training with Adam ≈ 16 bytes per parameter, plus activations.
- Single-request generation speed ≤ memory bandwidth ÷ bytes of weights read per token.
- LoRA learning rates are around 1e-4 to 2e-4; full fine-tuning around 1e-5. Train for one to three epochs, and watch validation loss.
- Quantize to 8 bits freely, to 4 bits carefully, and below that rarely, always checking with evals.

## Appendix B: Glossary

Terms already defined in the [AI-for-SWE glossary](AI-for-SWE.md#appendix-b-glossary) aren't repeated here.

| Term | Definition |
|---|---|
| **Activation checkpointing** | Recomputing intermediate results during the backward pass instead of storing them, trading compute for memory |
| **Adam / AdamW** | The standard optimizers for training transformers; they adapt the step size for each parameter |
| **Alignment** | Making AI systems pursue the goals their developers and users intend, including being helpful, honest, and harmless |
| **ANN (approximate nearest neighbor)** | Fast vector search that gives up a little accuracy for speed (e.g., HNSW) |
| **Arithmetic intensity** | Operations performed per byte moved from memory. Low intensity means the work is limited by memory bandwidth |
| **Autoregressive** | Generating output one token at a time, each based on everything before it |
| **Backpropagation** | Computing every parameter's gradient by applying the chain rule backward from the loss |
| **Base model** | A pretrained model before any post-training: a text continuer rather than an assistant |
| **BF16 / FP8** | 16-bit and 8-bit floating-point formats used to train and run models efficiently |
| **BM25** | A classic keyword-based search ranking algorithm |
| **BPE (byte-pair encoding)** | A common way to build a tokenizer's vocabulary by repeatedly merging the most frequent pairs |
| **Canary string** | A unique marker embedded in a benchmark so leaks into training data can be filtered out and detected |
| **Chat template** | The exact format, including special tokens, used to turn messages into a token sequence for a given model |
| **Chunking** | Splitting documents into pieces that can be retrieved individually, for RAG |
| **Constrained decoding** | Limiting which tokens can be chosen during generation, so output matches a schema or grammar |
| **Contamination** | Evaluation data leaking into training data, which inflates scores |
| **Context engineering** | Deliberately choosing everything that goes into a model's context: instructions, knowledge, tools, history, and tool results |
| **Continuous batching** | Adding and removing requests from a running batch after every generated token |
| **Cosine similarity** | A measure of whether two vectors point in the same direction; the standard way to compare embeddings |
| **Cross-encoder (reranker)** | A model that reads a query and a document together to judge relevance accurately |
| **Cross-entropy loss** | The standard loss for classification and language modeling: −log of the probability given to the correct answer |
| **Data parallelism / FSDP / ZeRO** | Splitting training across GPUs by batch; FSDP and ZeRO also shard parameters, gradients, and optimizer states |
| **Diffusion model** | A generative model that creates images (or other data) by gradually removing noise |
| **Distillation** | Training a smaller model to imitate a larger one |
| **DPO (direct preference optimization)** | Training a model directly on pairs of better and worse responses |
| **Durable execution** | Running long tasks so their progress is saved and can resume after failures |
| **Embedding** | A list of numbers (vector) that represents the meaning of a piece of content |
| **Epoch** | One full pass over the training data |
| **Eval** | A test set for your specific task, plus a way of grading it |
| **Few-shot prompting** | Including examples of the task in the prompt |
| **Fine-tuning** | Further training a pretrained model on specific data to change how it behaves |
| **FlashAttention** | An exact attention algorithm that's faster because it uses GPU memory more efficiently |
| **Gradient descent** | Repeatedly adjusting parameters in the direction that reduces the loss |
| **GRPO** | A reinforcement-learning method that compares a group of sampled answers to each problem and reinforces the above-average ones |
| **Grounding** | Basing a model's answer on provided sources rather than on its built-in knowledge |
| **Guardrails** | Checks and limits around a model: validation, filters, permissions, approvals |
| **HNSW** | A graph-based index for fast approximate vector search |
| **Hybrid search** | Combining keyword search with vector search |
| **In-context learning** | A model picking up a task from instructions or examples in its context, without any change to its weights |
| **Inference** | Running a trained model to produce output |
| **KV cache** | Stored attention data (keys and values) for earlier tokens, reused while generating |
| **Learning rate** | The size of each gradient-descent step; usually the most important hyperparameter |
| **LLM-as-judge** | Using a model to grade outputs against criteria |
| **Logits** | The raw scores a model gives each possible next token |
| **LoRA / QLoRA** | Cheap fine-tuning that trains small add-on "adapter" weights instead of the whole model; QLoRA does it on a 4-bit base model |
| **Loss** | A single number measuring how wrong a model's predictions are; training minimizes it |
| **MFU (model FLOPs utilization)** | The fraction of the hardware's theoretical peak compute a training job actually achieves |
| **Mixture of Experts (MoE)** | A design where a router sends each token to only a few of many "expert" sub-networks |
| **Model collapse** | Degradation when models are trained repeatedly on model-generated data without fresh real data |
| **Overfitting** | Fitting the training data so closely, noise included, that performance on new data suffers |
| **PagedAttention** | Managing KV-cache memory in small pages to reduce waste and fit more requests (the core idea of vLLM) |
| **pass@k / pass^k** | The chance that at least one / all of k attempts succeed |
| **Perplexity** | e raised to the average cross-entropy loss; a standard measure of language-model quality |
| **Pipeline / tensor parallelism** | Splitting a model across GPUs by groups of layers / by individual matrix multiplications |
| **Prefill / decode** | The two phases of running a model: processing the prompt (all at once) and generating tokens (one at a time) |
| **Quantization** | Storing model weights with fewer bits each, to save memory and run faster |
| **RLHF** | Reinforcement learning from human feedback: training against a reward model built from human preferences |
| **RLVR** | Reinforcement learning with verifiable rewards, such as correct answers or passing tests |
| **RoPE** | Rotary position embeddings, the common way to tell a model where each token sits in the sequence |
| **Scaling laws** | Observed patterns showing how performance improves with model size, data, and compute |
| **SFT (supervised fine-tuning)** | Training on example inputs paired with ideal outputs |
| **Softmax** | The function that turns a list of scores into probabilities that add up to 1 |
| **Speculative decoding** | A fast draft model guesses several tokens ahead, and the main model checks them all at once |
| **Structured outputs** | Model output forced to match a schema, such as a JSON format |
| **Synthetic data** | Training or evaluation data generated by models |
| **Test-time compute** | Extra computation spent while the model runs (reasoning tokens, multiple attempts, verification) to improve answers |
| **Train / validation / test split** | Separate data for fitting the model, tuning choices, and the final unbiased estimate |
| **TTFT (time to first token)** | How long a user waits before the first output token arrives |
| **Vector database** | A database built for storing and searching embeddings |
| **Vision Transformer (ViT)** | A transformer that processes images as sequences of patches |

## Appendix C: Further Reading

**Machine learning foundations**
- Andrej Karpathy, "Neural Networks: Zero to Hero" (video series): builds backpropagation, language models, and a GPT from scratch.
- Sebastian Raschka, *Build a Large Language Model (From Scratch)* (2024).
- Zhang et al., *Dive into Deep Learning* (d2l.ai): free, with runnable code.
- Goodfellow, Bengio, and Courville, *Deep Learning* (2016): the classic theory textbook.

**Architecture**
- Vaswani et al., "Attention Is All You Need" (2017): introduces the transformer.
- Jay Alammar, "The Illustrated Transformer."
- Dao et al., "FlashAttention" (2022).

**Data, pretraining, and scaling**
- Brown et al., "Language Models are Few-Shot Learners" (2020): GPT-3 and learning from examples in the prompt.
- Kaplan et al., "Scaling Laws for Neural Language Models" (2020), and Hoffmann et al., "Training Compute-Optimal Large Language Models" (2022, the "Chinchilla" paper).
- Lee et al., "Deduplicating Training Data Makes Language Models Better" (2021).
- Penedo et al., "The FineWeb Datasets" (2024).
- Gunasekar et al., "Textbooks Are All You Need" (2023).
- Shumailov et al., "AI models collapse when trained on recursively generated data" (*Nature*, 2024).
- Meta, "The Llama 3 Herd of Models" (2024): an unusually detailed account of training at scale.

**Post-training and reasoning**
- Ouyang et al., "Training language models to follow instructions with human feedback" (2022, InstructGPT).
- Bai et al., "Constitutional AI: Harmlessness from AI Feedback" (2022).
- Rafailov et al., "Direct Preference Optimization" (2023).
- Zhou et al., "LIMA: Less Is More for Alignment" (2023).
- Sharma et al., "Towards Understanding Sycophancy in Language Models" (2023).
- Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022), and Wang et al., "Self-Consistency Improves Chain of Thought Reasoning" (2022).
- Shao et al., "DeepSeekMath" (2024, introduces GRPO), and DeepSeek-AI, "DeepSeek-R1" (2025).
- Snell et al., "Scaling LLM Test-Time Compute Optimally Can Be More Effective than Scaling Model Parameters" (2024).

**Fine-tuning**
- Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models" (2021), and Dettmers et al., "QLoRA" (2023).
- Biderman et al., "LoRA Learns Less and Forgets Less" (2024).
- Qi et al., "Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!" (2023).

**Applications: retrieval, context, and agents**
- Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (2020).
- Anthropic, "Introducing Contextual Retrieval" (2024).
- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" (2023).
- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" (2022).
- Anthropic, "Building Effective Agents" (2024), "How we built our multi-agent research system" (2025), and "Effective Context Engineering for AI Agents" (2025).
- Cognition, "Don't Build Multi-Agents" (2025).
- The Model Context Protocol documentation and specification at modelcontextprotocol.io.
- Chip Huyen, *AI Engineering* (2025): a book-length guide to building applications on foundation models.

**Evaluation**
- Hamel Husain's writing on evals, e.g., "Your AI Product Needs Evals" (2024).
- Evan Miller (Anthropic), "Adding Error Bars to Evals" (2024).
- Jimenez et al., "SWE-bench" (2023), and Rein et al., "GPQA" (2023).
- Schaeffer et al., "Are Emergent Abilities of Large Language Models a Mirage?" (2023).
- METR, "Measuring AI Ability to Complete Long Tasks" (2025).

**Infrastructure and inference**
- Hugging Face, "The Ultra-Scale Playbook: Training LLMs on GPU Clusters" (2025).
- Rajbhandari et al., "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models" (2020).
- Shoeybi et al., "Megatron-LM" (2019).
- Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention" (2023, vLLM).
- Leviathan et al., "Fast Inference from Transformers via Speculative Decoding" (2023).

**Security**
- OWASP, "Top 10 for LLM Applications" (2025 edition).
- Greshake et al., "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection" (2023).
- Simon Willison, "The Dual LLM pattern for building AI assistants that can resist prompt injection" (2023).
- Debenedetti et al., "Defeating Prompt Injections by Design" (2025, CaMeL).

**Perspective**
- Rich Sutton, "The Bitter Lesson" (2019).

---

> **If you remember one thing:** the model is a component. What makes AI systems good is everything you build around it, and most of that is ordinary engineering: data, evals, retrieval, tools, validation, observability, security, and infrastructure. Models will keep changing every few months. Build so you can measure each new one and switch to it with confidence.

