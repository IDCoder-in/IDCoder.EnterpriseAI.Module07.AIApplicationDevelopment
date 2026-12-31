# Lab 07 – Implementing AI-Based Email Generation

## 1. Context

Writing emails is a typical task for a language model. It can find a friendly tone in seconds. But an email **leaves your company**. A wrong promise ("You will get 50% back") can be expensive.

> **Concept – a ghostwriter.** A politician decides *what* to say, and a ghostwriter finds the words. In your application, C# and the business rules decide the **facts and the decision**. The model is only the ghostwriter.

A good email prompt has four parts:

| Part | Example |
|---|---|
| **Facts** | Name, order number, new date |
| **Purpose** | Apologise for a delay |
| **Tone** | Warm, formal, short |
| **Limits** | No discount, at most 60 words |

## 2. Goal

- See what happens when facts are missing.
- Change the tone without changing the facts.
- Separate the subject and the body.
- Let C# write the parts that must be exact.
- Check a draft, and let a person approve it.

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
mkdir C:\LearnPath\Module07\Lab07
cd C:\LearnPath\Module07\Lab07
dotnet new console -n EmailWriter -f net10.0
cd EmailWriter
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

### Step 2 – Without and with facts

**Create:** `WithFacts.cs`

```csharp
public static class WithFacts
{
    public static async Task RunAsync()
    {
        Console.WriteLine("WITHOUT FACTS\n" + await Ai.AskAsync("Write a short email to a customer about a late order. At most 60 words.", maxTokens: 120));
        Console.WriteLine("\nWITH FACTS\n" + await Ai.AskAsync("""
            Write a short email to a customer.
            Purpose: apologise for a late order.
            Facts: customer Asha, order ORD-1001, new delivery day Friday, reason: a storm.
            Limits: at most 60 words. Do not promise a refund or a discount. Add no other facts.
            Sign as: Northwind Tea Support
            """, maxTokens: 120));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WithFacts.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT FACTS
Subject: Update on Your Order Processing

Dear [Customer's Name],

We are pleased to inform you that your order is on its way. Unfortunately, it has been delayed due to unforeseen circumstances. We appreciate your patience and understanding.

Best regards,  
[Your Name]  
Customer Support Team

WITH FACTS
Subject: Apology for Delay in Order ORD-1001

Dear Asha, 

We apologize for the delay in your order ORD-1001 due to unexpected weather conditions. Your order will now be delivered on Friday. 

Northwind Tea Support
```

**What changed?** Look at the first email for gaps such as `[Name]` and for invented reasons. It cannot be sent. The second one contains our facts.

### Step 3 – The same facts, different tones

> **Concept.** Do not write "be nice". Describe the tone with the **reader** and the **situation**.

**Create:** `Tones.cs`

```csharp
public static class Tones
{
    public static async Task RunAsync()
    {
        foreach (string tone in new[]
        {
            "warm and personal, for a regular customer",
            "formal, for a law firm",
            "very short, like a text message"
        })
            Console.WriteLine($"[{tone}]\n{await Ai.AskAsync($"""
                You work in the support team of a tea shop. Write a message to a customer in at most two sentences.
                Fact: the customer's order ORD-1001 arrives on Friday instead of Wednesday.
                Tone: {tone}.
                No subject and no signature. Add no other facts.
                """, maxTokens: 80)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Tones.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
[warm and personal, for a regular customer]
Hi [Customer's Name], I hope you're doing well. Your order ORD-1001 is a bit delayed, arriving on Friday instead of Wednesday as planned. We apologize for the inconvenience and appreciate your understanding.

[formal, for a law firm]
Dear Customer,

We regret to inform you that your order ORD-1001, which was expected to be delivered on Wednesday, will now be delivered on Friday instead.

[very short, like a text message]
Hey, your order ORD-1001 will arrive on Friday instead of Wednesday.
```

All three must contain the same facts: the order number and Friday. If a fact disappears, the tone instruction was too strong.

### Step 4 – Subject and body as fields

> **Concept.** Your mail program needs a subject and a body separately. A **typed response** delivers both as properties. You do not have to search for "Subject:" in a text.

**Create:** `TypedEmail.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed record EmailDraft(
    [property: Description("At most 8 words, without the word Subject")] string Subject,
    [property: Description("One or two sentences, without greeting and without signature")] string Body);

public static class TypedEmail
{
    public static async Task<EmailDraft> WriteAsync(string purpose, string facts) =>
        (await Ai.Chat.GetResponseAsync<EmailDraft>($"""
            Write a customer email.
            Purpose: {purpose}
            Facts: {facts}
            The body has one or two sentences. It is only the middle part of the email:
            no greeting, no "Dear", no closing, no signature, no text in [brackets].
            Do not promise a refund or a discount. Add no other facts.
            """, Ai.Options())).Result;

    public static async Task RunAsync()
    {
        foreach (var (purpose, facts) in new[]
        {
            ("tell the customer that the parcel was sent", "order ORD-1001, arrives on Friday"),
            ("ask for missing information", "order ORD-1002, the house number is missing")
        })
        {
            EmailDraft draft = await WriteAsync(purpose, facts);
            Console.WriteLine($"Subject: {draft.Subject}\nBody   : {draft.Body}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await TypedEmail.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Subject: Your order has been dispatched
Body   : Your parcel has been sent and is expected to arrive on Friday.

Subject: Missing House Number for Order ORD-1002
Body   : Please provide the missing house number for your recent order.
```

### Step 5 – Exact parts come from C#

> **Concept.** Amounts, links, legal text and signatures must be exact. The model does not write them at all. C# puts them around the generated text.

**Create:** `ExactParts.cs`

```csharp
using System.Globalization;

public static class ExactParts
{
    public static string Compose(string name, string body, decimal? amount) =>
        $"Hello {name},\n\n{body}\n"
        + (amount is decimal a ? $"\nAmount: {a.ToString("0.00", CultureInfo.InvariantCulture)} EUR\n" : "")
        + "\nKind regards\nNorthwind Tea Support\nQuestions? https://support.example.com";

    public static async Task RunAsync()
    {
        EmailDraft draft = await TypedEmail.WriteAsync("confirm that the customer's return has arrived", "order ORD-1001, the return was received today");
        Console.WriteLine(Compose("Asha", draft.Body, 32.08m));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await ExactParts.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Hello Asha,

We have received your return ORD-1001.

Amount: 32.08 EUR

Kind regards
Northwind Tea Support
Questions? https://support.example.com
```

The greeting, the amount and the link cannot be wrong, because the model never had a chance to change them.

### Step 6 – Check, then a person decides

> **Concept – human in the loop.** An automatic check finds typical problems. A **person** then reads the draft and presses *Send*. The application prepares, and does not send by itself.

**Create:** `CheckDraft.cs`

```csharp
public static class CheckDraft
{
    public static List<string> Problems(string body, string[] mustContain)
    {
        List<string> problems = [];
        foreach (string fact in mustContain)
            if (!body.Contains(fact, StringComparison.OrdinalIgnoreCase)) problems.Add($"missing fact '{fact}'");
        foreach (string word in new[] { "refund", "discount", "guarantee", "%" })
            if (body.Contains(word, StringComparison.OrdinalIgnoreCase)) problems.Add($"risky word '{word}'");
        if (body.Contains('[') || body.Contains('{')) problems.Add("unfilled gap");
        if (body.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length > 80) problems.Add("too long");
        return problems;
    }

    public static Task RunAsync()
    {
        foreach (string body in new[]
        {
            "We are sorry. Your order ORD-1001 will arrive on Friday.",
            "We are sorry. We guarantee that ORD-1001 arrives on Friday, and you get a 20% discount.",
            "Dear [Customer Name], your order is late."
        })
        {
            List<string> problems = Problems(body, ["ORD-1001", "Friday"]);
            Console.WriteLine($"{body}\n   => {(problems.Count == 0 ? "ready for a person to approve" : "BLOCKED: " + string.Join(", ", problems))}\n");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckDraft.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
We are sorry. Your order ORD-1001 will arrive on Friday.
   => ready for a person to approve

We are sorry. We guarantee that ORD-1001 arrives on Friday, and you get a 20% discount.
   => BLOCKED: risky word 'discount', risky word 'guarantee', risky word '%'

Dear [Customer Name], your order is late.
   => BLOCKED: missing fact 'ORD-1001', missing fact 'Friday', unfilled gap
```

The check is strict. It also blocks a harmless sentence like "We cannot offer a refund". That is acceptable, because a person can still decide. A wrong promise is worse than one extra look.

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

if (only is "all" or "1") await WithFacts.RunAsync();
if (only is "all" or "2") await Tones.RunAsync();
if (only is "all" or "3") await TypedEmail.RunAsync();
if (only is "all" or "4") await ExactParts.RunAsync();
if (only is "all" or "5") await CheckDraft.RunAsync();
```

## 6. Expected Output

Part 5 is exact. The wording of all others depends on the model.

| Who | is responsible for |
|---|---|
| C# | Facts, amounts, links, signature, checks |
| Model | Wording and tone |
| Person | The decision to send |

## 7. Verification

1. Part 1: the second email contains `ORD-1001` and Friday.
2. Part 3: the subject and the body are separate.
3. Part 5: one draft passes, and two are blocked.
4. **Try it.** Connect part 3 and part 5: check each generated draft.
5. **Try it.** Generate an email in another language. Which parts of `Compose` must change?
6. **Think.** Which emails would you send without a person? (Perhaps only those that need no generated text at all.)

**Key takeaways**

- Facts first, then purpose, tone and limits.
- Exact parts belong to C#.
- Check each draft, and let a person send it.

Next: [Lab 08 – Implementing Image Understanding](08-Implementing-Image-Understanding.md)
