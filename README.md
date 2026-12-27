# Module 07 – Enterprise AI Application Development

This module builds a local Northwind Retail support desk. Customers and warehouse staff ask about live orders, tickets, packing notes, and catalog prices. The desk stores operational facts in SQL Server, keeps conversation and rate-limit state in Redis when a lab needs it, and generates answers with Groq when `GROQ_API_KEY` is set, otherwise with OpenAI, otherwise with Ollama.

Each lab is a self-contained slice of that desk. Later labs add prompt templates, conversation state, classification, extraction, summarization, email generation, image understanding, business analysis, validation, fallback, rate limiting, and tests.

## Learning objectives

- Build an AI-powered customer support application that reads live SQL Server order facts.
- Fill prompt templates from order and ticket data instead of copying prompt text.
- Keep conversation history and inject the current order context on every turn.
- Classify tickets, extract fields, summarize documents, and draft customer emails.
- Interpret packing-slip images and analyze sales lines with computed totals.
- Validate AI responses before they reach a user or database.
- Fall back across providers and protect the API with rate limits.
- Test AI-powered application behavior with a fake chat client.

## Prerequisites

- ASP.NET Core experience from Module 02.
- .NET AI integration skills from Module 06, including `IChatClient` and configuration of at least one model provider.
- Docker Desktop running.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- SQL Server container `learnpath-sql` on `localhost,1433`
- Redis container `learnpath-redis` on `localhost:6379` for conversation and rate-limit labs
- Ollama container `learnpath-ollama` with `llama3.2:1b` and `moondream`
- A Groq API key, an OpenAI API key, or Ollama for chat
- An OpenAI API key, or Ollama with `moondream`, for the vision lab

Chat prefers Groq when `GROQ_API_KEY` is set, then OpenAI when `OPENAI_API_KEY` is set, then Ollama `llama3.2:1b`. Groq is text-only. Vision uses OpenAI when keyed, otherwise Ollama `moondream`. Store keys in environment variables. Do not place real keys in source files.

SQL Server login: `sa` / `LearnPath!2026`. Each lab creates its own database.

On a first-time setup, create the containers the module needs:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-redis -p 6379:6379 redis:7
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull moondream
```

After the containers exist, later sessions can start them with:

```powershell
docker start learnpath-sql
docker start learnpath-redis
docker start learnpath-ollama
```

If `docker run` reports that the container name is already in use, start the existing container instead of creating it again. Wait until SQL Server accepts connections before a lab that seeds orders or tickets.

## Shared Northwind facts

- Order `ORD-1001` for Northwind Retail totals `32.08` and left warehouse `WH-NORTH`.
- `SKU-TEA` price `12.50`. `SKU-MUG` price `7.08`.
- Support tickets arrive from Contoso Cafe and Fabrikam Foods.

## Labs

1. [Building an AI-Powered Customer Support Application](Labs/01-Building-AI-Powered-Customer-Support-Application.md) — port `5400`
2. [Implementing Prompt Templates](Labs/02-Implementing-Prompt-Templates.md) — port `5401`
3. [Implementing Conversation and Context Management](Labs/03-Implementing-Conversation-And-Context-Management.md) — port `5402`
4. [Implementing AI-Based Text Classification](Labs/04-Implementing-AI-Based-Text-Classification.md) — port `5403`
5. [Implementing AI-Based Information Extraction](Labs/05-Implementing-AI-Based-Information-Extraction.md) — port `5404`
6. [Implementing AI-Powered Document Summarization](Labs/06-Implementing-AI-Powered-Document-Summarization.md) — port `5405`
7. [Implementing AI-Based Email Generation](Labs/07-Implementing-AI-Based-Email-Generation.md) — port `5406`
8. [Implementing Image Understanding](Labs/08-Implementing-Image-Understanding.md) — port `5407`
9. [Implementing AI-Based Business Data Analysis](Labs/09-Implementing-AI-Based-Business-Data-Analysis.md) — port `5408`
10. [Implementing AI Response Validation](Labs/10-Implementing-AI-Response-Validation.md) — port `5409`
11. [Implementing Multi-Provider AI Fallback](Labs/11-Implementing-Multi-Provider-AI-Fallback.md) — port `5410`
12. [Implementing AI Rate Limiting and Resilience](Labs/12-Implementing-AI-Rate-Limiting-And-Resilience.md) — port `5411`
13. [Testing AI-Powered Applications](Labs/13-Testing-AI-Powered-Applications.md) — `dotnet test`

## Variations and corner cases

Every lab is independently executable. The documented run sends more than one happy-path request and prints the corner-case result. Typical cases include:

- Two orders or two tickets, such as `ORD-1001` and a Contoso Cafe or Fabrikam Foods ticket
- Empty question returns HTTP 400
- Unknown order returns HTTP 404
- Invented classification label is normalized to an allowed value
- Invalid JSON extraction falls back to a safe parse
- Missing document returns HTTP 404
- Validation fallback returns known order facts
- Invalid Groq key falls back to the next provider
- Rate limit returns HTTP 429 after the window is exceeded
- Tests cover an empty question and an unknown order

## Recommended learning sequence

Follow the labs in the order listed above. Build the support application first, then add each enterprise capability as its own lab. Start SQL Server before Lab 01. Start Redis before Labs 03 and 12. Start Ollama when a lab uses local chat or vision. Run each lab with the happy-path request, then repeat the corner cases in the execution and verification sections.
