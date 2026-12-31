# Lab 03 – Implementing Conversation and Context Management

## 1. Context

In a support chat, the customer says *"and when does it arrive?"*. To answer, the application must know what "it" is. Everything the model can see for one answer is called its **context**.

The context has several sources, and **your code decides** what goes in:

```text
system rules + customer facts + important notes + last messages + new question
```

> **Concept – packing a small suitcase.** The context window is a suitcase with limited space. You cannot take the whole house. You pack what you need for *this* trip. **Context management** is good packing.

Module 06, Lab 10 shows how chat history works. This lab is about the next question: **what** should be in the context?

## 2. Goal

- See how a follow-up question depends on context.
- Choose only the facts that matter for a question.
- Keep important notes outside the chat history.
- Pack the context with a fixed token budget.
- Notice when the topic changes.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab03
cd C:\LearnPath\Module07\Lab03
dotnet new console -n ContextManagement -f net10.0
cd ContextManagement
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – What does "it" mean?

> **Concept – rewriting the question.** Often you must search a database *before* you ask the model. "When does it arrive?" is useless for a search. So first let the model turn the question into a complete one.

**Create:** `FollowUp.cs`

```csharp
public static class FollowUp
{
    public static async Task RunAsync()
    {
        const string chat = """
            Customer: I ordered a blue mug, order ORD-1001.
            Agent: Thank you. I see order ORD-1001.
            """;

        foreach (string question in new[] { "When does it arrive?", "Can I still change the colour?" })
        {
            string rewritten = await Ai.AskAsync($"""
                Rewrite the last customer question so that it can be understood without the chat.
                Include the order number and the product. Do not answer it. Reply with the question only.

                Chat:
                {chat}
                Last question: {question}
                """, maxTokens: 60);
            Console.WriteLine($"original : {question}\nrewritten: {rewritten}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FollowUp.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
original : When does it arrive?
rewritten: When does the blue mug, order number ORD-1001, arrive?

original : Can I still change the colour?
rewritten: Can I still change the colour for my order with order number ORD-1001, which is a blue mug?
```

The rewritten question contains everything that a search needs.

### Step 3 – Only the facts that matter

> **Concept.** More context is not better. Irrelevant facts cost tokens and can distract the model. Choose the facts by topic first.

**Create:** `RelevantFacts.cs`

```csharp
using Microsoft.Extensions.AI;

public static class RelevantFacts
{
    private static readonly (string[] Words, string Fact)[] Facts =
    [
        (["arrive", "delivery", "parcel"], "Order ORD-1001 arrives on Friday."),
        (["pay", "invoice", "charged"], "Order ORD-1001 was paid by card on Monday."),
        (["return", "refund"], "Returns are possible within 14 days."),
        (["open", "shop"], "The shop is open from 9 to 18."),
        (["wash", "clean"], "The blue mug can go in the dishwasher.")
    ];

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "When will my parcel arrive?", "Can I clean the mug in the dishwasher?" })
        {
            string all = string.Join("\n", Facts.Select(f => f.Fact));
            string some = string.Join("\n", Facts.Where(f => f.Words.Any(w => question.Contains(w, StringComparison.OrdinalIgnoreCase))).Select(f => f.Fact));
            Console.WriteLine($"Q: {question}");
            foreach (var (label, facts) in new[] { ("all facts     ", all), ("relevant facts", some) })
            {
                ChatResponse r = await Ai.Chat.GetResponseAsync($"Answer in one short sentence with these facts:\n{facts}\n\nQuestion: {question}", Ai.Options(maxTokens: 60));
                Console.WriteLine($"   {label}: {r.Usage?.InputTokenCount,3} tokens -> {r.Text.Trim()}");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await RelevantFacts.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Q: When will my parcel arrive?
   all facts     : 101 tokens -> Your parcel will arrive on Friday.
   relevant facts:  57 tokens -> Your parcel will arrive on Friday.
Q: Can I clean the mug in the dishwasher?
   all facts     : 104 tokens -> Yes, the blue mug can go in the dishwasher as it is dishwasher-safe.
   relevant facts:  58 tokens -> Yes, you can clean the mug in the dishwasher.
```

With five facts the difference is small. With 5,000 it decides whether the application works at all. The word list is the simplest possible search. Modules 08 and 09 replace it with a search by meaning.

### Step 4 – Important notes live outside the chat

> **Concept – state.** Some facts must survive the whole conversation, even if old messages are deleted: name, order number, chosen language. Store them in a C# object (the conversation **state**) and add them to each call.

**Create:** `Notes.cs`

```csharp
using System.Text.RegularExpressions;

public sealed class ConversationState
{
    public string? OrderId { get; private set; }
    public bool HasAllergy { get; private set; }

    public void Read(string message)
    {
        Match order = Regex.Match(message, @"ORD-\d{4}");
        if (order.Success) OrderId = order.Value;                          // a newer number replaces the old one
        if (message.Contains("allerg", StringComparison.OrdinalIgnoreCase)) HasAllergy = true;
    }

    public string AsText() => $"Current order: {OrderId ?? "unknown"}. Allergy: {(HasAllergy ? "yes, warn about ingredients" : "not mentioned")}.";
}

public static class Notes
{
    public static async Task RunAsync()
    {
        ConversationState state = new();
        foreach (string message in new[]
        {
            "Hi, it is about ORD-1001.",
            "By the way, I am allergic to nuts.",
            "Sorry, I meant ORD-1002."
        })
        {
            state.Read(message);
            Console.WriteLine($"{message,-38} -> {state.AsText()}");
        }

        const string question = "Which order are we talking about? Answer in one short sentence.";
        Console.WriteLine("\nWithout notes: " + await Ai.AskAsync(question, maxTokens: 60));
        Console.WriteLine("With notes   : " + await Ai.AskAsync(question, "Known facts. " + state.AsText(), maxTokens: 60));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Notes.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Hi, it is about ORD-1001.              -> Current order: ORD-1001. Allergy: not mentioned.
By the way, I am allergic to nuts.     -> Current order: ORD-1001. Allergy: yes, warn about ingredients.
Sorry, I meant ORD-1002.               -> Current order: ORD-1002. Allergy: yes, warn about ingredients.

Without notes: You are referring to the decimal (base-10) order.
With notes   : We are talking about ORDER-1002.
```

The second answer needs no chat history at all. One line with the current state is enough.

### Step 5 – Pack with a budget

> **Concept.** Give each source a **priority** and pack from the most important to the least important, until the budget is full. What does not fit is left out **on purpose** and not by accident.

**Create:** `PackContext.cs`

```csharp
public static class PackContext
{
    // About 4 characters per token in English. Good enough for planning.
    private static int Tokens(string text) => (text.Length + 3) / 4;

    public static Task RunAsync()
    {
        (int Priority, string Name, string Text)[] sources =
        [
            (1, "rules", "You are a support assistant. Answer in one short sentence."),
            (1, "question", "When does it arrive?"),
            (2, "state", "Current order: ORD-1001. Allergy: yes."),
            (3, "order facts", "Order ORD-1001 arrives on Friday."),
            (4, "last messages", string.Concat(Enumerable.Repeat("Customer and agent talk about the blue mug. ", 5))),
            (5, "old messages", string.Concat(Enumerable.Repeat("They talk about the weather and other things. ", 30)))
        ];

        foreach (int budget in new[] { 40, 100, 1000 })
        {
            int used = 0;
            Console.WriteLine($"Budget {budget} tokens");
            foreach (var (_, name, text) in sources.OrderBy(s => s.Priority))
            {
                bool fits = used + Tokens(text) <= budget;
                if (fits) used += Tokens(text);
                Console.WriteLine($"   {(fits ? "in " : "OUT")} {name,-14} {Tokens(text),4}");
            }
            Console.WriteLine($"   used {used}\n");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await PackContext.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Budget 40 tokens
   in  rules            15
   in  question          5
   in  state            10
   in  order facts       9
   OUT last messages    55
   OUT old messages    345
   used 39

Budget 100 tokens
   in  rules            15
   in  question          5
   in  state            10
   in  order facts       9
   in  last messages    55
   OUT old messages    345
   used 94

Budget 1000 tokens
   in  rules            15
   in  question          5
   in  state            10
   in  order facts       9
   in  last messages    55
   in  old messages    345
   used 439
```

With the smallest budget, the rules, the question and the state still fit. The weather talk is the first to go. If even priority 1 does not fit, a real program should report an error.

### Step 6 – A new topic

**Create:** `NewTopic.cs`

```csharp
public static class NewTopic
{
    public static async Task RunAsync()
    {
        const string topic = "delivery of a blue mug, order ORD-1001";
        foreach (string message in new[] { "Will it come before Friday?", "Which tea is good for sleeping?" })
        {
            string answer = await Ai.AskAsync($"""
                Current topic: {topic}
                New message: {message}
                Is the new message about the current topic? Reply with Yes or No only.
                """, maxTokens: 5);
            bool same = answer.StartsWith("Yes", StringComparison.OrdinalIgnoreCase);
            Console.WriteLine($"{message,-34} same topic: {(same ? "yes -> keep the context" : "no  -> start with a fresh context")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await NewTopic.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Will it come before Friday?        same topic: yes -> keep the context
Which tea is good for sleeping?    same topic: no  -> start with a fresh context
```

Old context can confuse the answer to a new topic. A fresh start is cheaper and clearer.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await FollowUp.RunAsync();
if (only is "all" or "2") await RelevantFacts.RunAsync();
if (only is "all" or "3") await Notes.RunAsync();
if (only is "all" or "4") await PackContext.RunAsync();
if (only is "all" or "5") await NewTopic.RunAsync();
```

## 6. Expected Output

Part 4 is exact. The others depend on the model.

| Technique | Solves |
|---|---|
| Rewrite the question | "it", "that one", "the same" |
| Choose facts | High cost, distraction |
| State object | Forgotten key facts |
| Budget with priorities | Context window overflow |
| Topic check | Old topics that disturb new ones |

## 7. Verification

1. Part 1: the rewritten questions contain `ORD-1001`.
2. Part 3: the state ends with `ORD-1002`.
3. Part 4: "old messages" fits only in the largest budget.
4. **Try it.** Add the preferred language to `ConversationState`.
5. **Think.** A customer says "Forget my allergy, I was joking." Should the program delete the note? (Better ask. A wrong deletion is more dangerous than an extra warning.)

**Key takeaways**

- You choose the context, and the choice decides the quality.
- Keep key facts in C#, not only in the chat.
- Pack by priority and within a budget.

Next: [Lab 04 – Implementing AI-Based Text Classification](04-Implementing-AI-Based-Text-Classification.md)
