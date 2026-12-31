# Module 07 – Enterprise AI Application Development

This module is about typical **business tasks** for AI: support, classification, extraction, summaries, emails, images and data analysis. The last labs show how to make such features safe: validation, fallback, limits and tests.

One idea returns in every lab: **the model writes and understands language, and C# is responsible for facts, calculations and decisions.**

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Ground answers in company facts, and hand difficult cases to a person.
- Reuse prompts with templates and versions.
- Choose what the model should know for each question.
- Classify, extract, summarize and write, and check each result.
- Explain numbers that C# has calculated.
- Turn photos into data.
- Validate answers, switch providers, limit usage and test everything.

## Prerequisites

- C# with `async`/`await` and records.
- You can call a model with `IChatClient` (Module 06, Labs 01 and 05).

## Setup

You need the **.NET 10 SDK** and **one** model provider. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

A few labs are about one provider or use another order. They say so in their prerequisites.

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b   # chat
docker exec learnpath-ollama ollama pull moondream   # images, Lab 08
```

Later, `docker start learnpath-ollama` is enough. Without a graphics card, a short answer takes some seconds.

> **Why `qwen2.5:3b`?** The smaller `llama3.2:1b` is faster, but it often failed at classification and tool calls when we tested the labs. On a computer with little memory you can still use it: `$env:OLLAMA_MODEL = "llama3.2:1b"`.

Never write a real API key in a source file. Use environment variables or user secrets.

All example data is in memory. You do not need SQL Server or Redis for this module. Lab 12 works without any model.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Building an AI-Powered Customer Support Application](Labs/01-Building-AI-Powered-Customer-Support-Application.md) | What are the parts of a support assistant? | Without and with company facts |
| 2. [Implementing Prompt Templates](Labs/02-Implementing-Prompt-Templates.md) | How do I reuse a prompt? | Scattered strings and a template; version 1 and 2 |
| 3. [Implementing Conversation and Context Management](Labs/03-Implementing-Conversation-And-Context-Management.md) | What should the model know now? | All facts and relevant facts; different budgets |
| 4. [Implementing AI-Based Text Classification](Labs/04-Implementing-AI-Based-Text-Classification.md) | How do I sort texts into categories? | Keywords and AI; labels without and with descriptions |
| 5. [Implementing AI-Based Information Extraction](Labs/05-Implementing-AI-Based-Information-Extraction.md) | How do I get facts out of a text? | Pattern and AI; invented and proven values |
| 6. [Implementing AI-Powered Document Summarization](Labs/06-Implementing-AI-Powered-Document-Summarization.md) | How do I shorten a document well? | Vague and precise; different readers |
| 7. [Implementing AI-Based Email Generation](Labs/07-Implementing-AI-Based-Email-Generation.md) | How do I draft safe emails? | Without and with facts; different tones |
| 8. [Implementing Image Understanding](Labs/08-Implementing-Image-Understanding.md) | How do I use a photo in a program? | Open and narrow questions; description and data |
| 9. [Implementing AI-Based Business Data Analysis](Labs/09-Implementing-AI-Based-Business-Data-Analysis.md) | Can AI analyse numbers? | AI and C# calculations; *what* and *why* |
| 10. [Implementing AI Response Validation](Labs/10-Implementing-AI-Response-Validation.md) | Can I trust the answer? | Good and bad answers at four levels |
| 11. [Implementing Multi-Provider AI Fallback](Labs/11-Implementing-Multi-Provider-AI-Fallback.md) | When do I use another provider? | Error types; without and with a circuit breaker |
| 12. [Implementing AI Rate Limiting and Resilience](Labs/12-Implementing-AI-Rate-Limiting-And-Resilience.md) | How do I limit usage? | Four limiters; shared and per user |
| 13. [Testing AI-Powered Applications](Labs/13-Testing-AI-Powered-Applications.md) | How do I test AI code? | Fake and real model; unit test and evaluation |

All labs are console programs. Lab 13 is a test project that runs with `dotnet test`.

## Recommended learning sequence

Labs 01 to 03 explain the basic pattern. Labs 04 to 09 are independent business tasks, so choose what you need. Do Labs 10 to 13 before you bring an AI feature to real users.
