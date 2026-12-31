# Lab 09 – Implementing AI-Based Business Data Analysis

## 1. Context

Managers ask questions about numbers: *"How was March?"* A language model can explain numbers in clear sentences. But it is **bad at calculating**, because it predicts text and does not run a calculation.

> **Concept – the accountant and the journalist.** The accountant calculates and is always exact. The journalist takes the finished numbers and writes a story that everybody understands. **C# (or SQL) is the accountant. The model is the journalist.** Never exchange the two jobs.

```text
raw data ─▶ C# calculates ─▶ few finished numbers ─▶ model explains ─▶ C# checks the numbers
```

## 2. Goal

- See a model calculate wrongly, or only by luck.
- Calculate in C#, and let the model explain.
- Understand why "what" is not "why".
- Answer free questions with safe, prepared calculations.
- Check the numbers in the explanation.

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
mkdir C:\LearnPath\Module07\Lab09
cd C:\LearnPath\Module07\Lab09
dotnet new console -n DataAnalysis -f net10.0
cd DataAnalysis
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

**Create:** `Sales.cs`

```csharp
public sealed record Sale(string Month, string Product, int Quantity, decimal Amount);

public static class Sales
{
    // Stands in for a database table.
    public static readonly Sale[] Rows =
    [
        new("January", "Tea", 118, 1475.00m), new("January", "Mug", 37, 261.96m), new("January", "Kettle", 9, 449.10m),
        new("February", "Tea", 96, 1200.00m), new("February", "Mug", 52, 368.16m), new("February", "Kettle", 7, 349.30m),
        new("March", "Tea", 143, 1787.50m), new("March", "Mug", 41, 290.28m), new("March", "Kettle", 3, 149.70m)
    ];

    public static decimal Total(string? month = null, string? product = null) =>
        Rows.Where(r => (month is null || r.Month == month) && (product is null || r.Product == product)).Sum(r => r.Amount);
}
```

### Step 2 – Who calculates better?

**Create:** `WhoCalculates.cs`

```csharp
using System.Globalization;

public static class WhoCalculates
{
    public static async Task RunAsync()
    {
        CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;      // 1475.00 on every computer
        string table = string.Join("\n", Sales.Rows.Select(r => $"{r.Month}, {r.Product}, {r.Amount}"));
        foreach (var (question, correct) in new[]
        {
            ("What is the total amount of all rows?", Sales.Total()),
            ("What is the total amount for Mug?", Sales.Total(product: "Mug")),
            ("What is the total amount for February?", Sales.Total(month: "February"))
        })
        {
            string ai = await Ai.AskAsync($"{question} Reply with the number only.\n\n{table}", maxTokens: 20);
            Console.WriteLine($"{question,-42} C#: {correct,8} | AI: {ai}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WhoCalculates.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
What is the total amount of all rows?      C#:  6331.00 | AI: 22255.44
What is the total amount for Mug?          C#:   920.40 | AI: 290.28
What is the total amount for February?     C#:  1917.46 | AI: 2548.42
```

Compare both columns. In our run, all three AI answers are wrong, and the first one is more than three times too high. The dangerous part is that a wrong number looks exactly like a correct one. Larger models calculate better, but the correct method is still to let C# do it.

### Step 3 – C# calculates, AI explains

**Create:** `Explain.cs`

```csharp
using System.Globalization;

public static class Explain
{
    public static string Facts()
    {
        CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;
        decimal feb = Sales.Total("February"), mar = Sales.Total("March");
        decimal kettleFeb = Sales.Total("February", "Kettle"), kettleMar = Sales.Total("March", "Kettle");
        return $"""
            Total February: {feb:0}
            Total March: {mar:0}
            Change of the total: {(mar - feb) / feb * 100:+0;-0}%
            Kettle February: {kettleFeb:0}
            Kettle March: {kettleMar:0}
            Change of Kettle: {(kettleMar - kettleFeb) / kettleFeb * 100:+0;-0}%
            """;
    }

    public static async Task RunAsync()
    {
        Console.WriteLine("Finished numbers from C#:\n" + Facts() + "\n");
        foreach (var (reader, style) in new[] { ("the owner", "two short sentences, first the good news, then the problem"), ("a slide", "one headline of at most 10 words") })
            Console.WriteLine($"[{reader}] {await Ai.AskAsync($"""
                Explain these sales numbers for {reader}. Style: {style}.
                Use only these numbers. Do not calculate. Do not guess reasons.

                {Facts()}
                """, maxTokens: 90)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Explain.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Finished numbers from C#:
Total February: 1917
Total March: 2227
Change of the total: +16%
Kettle February: 349
Kettle March: 150
Change of Kettle: -57%

[the owner] Total February: 1917 sales were achieved, which is a good start. Total March: 2227 sales show a strong increase of +16% compared to February. However, the Kettle sales in March: 150 are significantly down by -57% from February: 349.

[a slide] Total Sales: +16% February to March
Kettle Sales: -57% February to March
```

The percentages are already in the facts, so the model does not need to calculate them. It also received six short lines and not the whole table, which is cheaper and protects details that are not needed.

### Step 4 – "What" is not "why"

> **Concept.** The table says *that* kettle sales fell. It does not say *why*. If you ask for a reason, a model gives a plausible story. Ask for **questions to investigate** instead.

**Create:** `WhatNotWhy.cs`

```csharp
public static class WhatNotWhy
{
    public static async Task RunAsync()
    {
        Console.WriteLine("ASKING WHY\n" + await Ai.AskAsync($"{Explain.Facts()}\n\nWhy did the kettle sales fall? Answer in two sentences.", maxTokens: 90));
        Console.WriteLine("\nASKING FOR NEXT STEPS\n" + await Ai.AskAsync($"""
            {Explain.Facts()}

            The data does not contain reasons. Write exactly 3 short questions that a manager should
            investigate to find out why the kettle sales fell. Do not give reasons as facts.
            """, maxTokens: 110));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WhatNotWhy.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
ASKING WHY
The kettle sales fell significantly in March, dropping from 349 in February to 150, which represents a substantial -57% decrease. This drop in sales could be due to various factors such as changes in consumer preferences, increased competition, or perhaps a seasonal dip in demand for kettles.

ASKING FOR NEXT STEPS
1. Why did the kettle sales decrease by such a significant amount in March compared to February?
2. Are there any specific market trends or changes in consumer behavior that could have affected kettle sales?
3. Have there been any changes in marketing or promotional strategies for the kettles that might have impacted their sales?
```

**What changed?** Read the first answer again: nothing in our data supports any reason. The second one is useful, because it helps a person to find the real one.

### Step 5 – Free questions, prepared calculations

> **Concept.** Users want to ask in their own words. Do **not** let the model write database commands freely. Let it choose **one of your prepared calculations** and its parameters. C# checks the choice and calculates.

**Create:** `FreeQuestions.cs`

```csharp
using System.ComponentModel;
using System.Globalization;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

// The only values that the model may choose.
[JsonConverter(typeof(JsonStringEnumConverter<MonthChoice>))]
public enum MonthChoice { All, January, February, March }

[JsonConverter(typeof(JsonStringEnumConverter<ProductChoice>))]
public enum ProductChoice { All, Tea, Mug, Kettle }

public sealed record SalesQuery(
    [property: Description("The month in the question, or All if no month is named")] MonthChoice Month,
    [property: Description("The product in the question, or All if no product is named")] ProductChoice Product);

public static class FreeQuestions
{
    public static async Task RunAsync()
    {
        CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;
        foreach (string question in new[]
        {
            "How much did we earn with tea in March?",
            "What was our total in January?",
            "How many employees do we have?"
        })
        {
            Console.WriteLine(question);

            // Call 1: is this our topic at all?
            string topic = await Ai.AskAsync($"""
                Classify the question of a shop manager. Reply with one label only.

                Sales: money earned, sales amounts, totals
                Staff: employees, working hours
                Other: everything else

                Question: {question}
                Label:
                """, maxTokens: 5);
            if (!topic.StartsWith("Sales", StringComparison.OrdinalIgnoreCase))
            {
                Console.WriteLine("   Sorry, I can only answer questions about sales amounts.");
                continue;
            }

            // Call 2: which month and which product?
            ChatResponse<SalesQuery> r = await Ai.Chat.GetResponseAsync<SalesQuery>($"Translate the question into a sales query. Question: {question}", Ai.Options());
            if (!r.TryGetResult(out SalesQuery? q)) { Console.WriteLine("   Sorry, I did not understand the question."); continue; }

            decimal total = Sales.Total(
                q.Month == MonthChoice.All ? null : q.Month.ToString(),
                q.Product == ProductChoice.All ? null : q.Product.ToString());
            Console.WriteLine($"   month={q.Month}, product={q.Product} -> {total}");
        }
    }
}
```

> **Why enums and not `string`?** In a first version of this lab, both fields were a `string`. For "What was our total in January?" the model wrote the product `Total Sales`, which does not exist. With an enum, the schema allows only values that your program knows.
>
> **Why two calls?** We also tried one call with an extra field for the topic. The prompt says "translate the question into a sales query", so the small model did exactly that, also for the question about employees, and answered with a sales number. Two small calls were more reliable than one big one. The wording of the first call matters too: a plain "Is this about sales? Yes or No" made the model refuse every question, and described labels (Lab 04) worked.

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await FreeQuestions.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
How much did we earn with tea in March?
   month=March, product=Tea -> 1787.50
What was our total in January?
   month=January, product=All -> 2186.06
How many employees do we have?
   Sorry, I can only answer questions about sales amounts.
```

The user sees **how** the question was understood (`month=..., product=...`). So a misunderstanding is visible and not hidden in a wrong number.

### Step 6 – Check the numbers in the text

**Create:** `CheckNumbers.cs`

```csharp
using System.Text.RegularExpressions;

public static class CheckNumbers
{
    private static string[] Unknown(string text, string facts)
    {
        static string[] Numbers(string s) => Regex.Matches(s.Replace(",", ""), @"\d+(\.\d+)?").Select(m => m.Value).ToArray();
        return Numbers(text).Except(Numbers(facts)).ToArray();
    }

    public static Task RunAsync()
    {
        string facts = Explain.Facts();
        foreach (string text in new[]
        {
            "Sales rose by 16% to 2227 in March.",
            "Sales rose by 61% to 2,227 in March.",
            "Sales fell by 16% in March."
        })
        {
            string[] unknown = Unknown(text, facts);
            Console.WriteLine($"{(unknown.Length == 0 ? "numbers OK   " : $"UNKNOWN: {string.Join(", ", unknown)}")} <- {text}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckNumbers.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
numbers OK    <- Sales rose by 16% to 2227 in March.
UNKNOWN: 61 <- Sales rose by 61% to 2,227 in March.
numbers OK    <- Sales fell by 16% in March.
```

The second text is found. The third one is **wrong, but passes**: the number is correct, and the direction ("fell") is not. This check is useful and not complete. So show the calculated numbers next to the generated text, always.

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

if (only is "all" or "1") await WhoCalculates.RunAsync();
if (only is "all" or "2") await Explain.RunAsync();
if (only is "all" or "3") await WhatNotWhy.RunAsync();
if (only is "all" or "4") await FreeQuestions.RunAsync();
if (only is "all" or "5") await CheckNumbers.RunAsync();
```

## 6. Expected Output

The numbers from C# are always the same. The texts depend on the model.

| Task | Who? |
|---|---|
| Sum, average, percent, comparison | C# or SQL |
| Explain, shorten, choose a tone | Model |
| Find the reason | A person, with more data |

## 7. Verification

1. Part 1: compare each AI number with the C# number.
2. Part 2: the sentences contain only numbers from the list.
3. Part 4: the question about employees gets no number.
4. **Try it.** Add April to `Sales.Rows`, and change `Facts` to compare March and April.
5. **Try it.** Improve part 5, so that "fell" with a positive change is found.

**Key takeaways**

- Calculate in C#, explain with AI.
- Data shows *what* happened. A model cannot know *why*.
- Let the model choose from prepared calculations, and show the numbers next to the text.

Next: [Lab 10 – Implementing AI Response Validation](10-Implementing-AI-Response-Validation.md)
