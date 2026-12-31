# Lab 05 – Implementing AI-Based Information Extraction

## 1. Context

**Information extraction** finds specific facts in free text and puts them into fields.

```text
"Hi, Omar here. Two mugs from ORD-1002 are chipped."
      ─▶ Customer: Omar | Order: ORD-1002 | Product: mug | Quantity: 2
```

> **Concept – a highlighter pen.** You read a letter and mark the name, the number and the date. You add nothing. Good extraction works in the same way: it **copies** what is there. It does not complete, guess or improve.

The difference to classification: classification chooses from *your* list, and extraction takes values from *the text*.

## 2. Goal

- Choose between a regular expression and AI for each field.
- Get typed fields from different kinds of text.
- Prevent invented values.
- Prove that each value really comes from the text.
- Normalise dates and numbers in C#.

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
mkdir C:\LearnPath\Module07\Lab05
cd C:\LearnPath\Module07\Lab05
dotnet new console -n InformationExtraction -f net10.0
cd InformationExtraction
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

### Step 2 – Pattern or AI?

> **Concept.** A **regular expression** (regex) finds text with a *fixed form*, like `ORD-` and four digits. It is exact, fast and free. AI is for facts *without* a fixed form, like "what is broken?".

**Create:** `PatternOrAi.cs`

```csharp
using System.Text.RegularExpressions;

public static class PatternOrAi
{
    public static async Task RunAsync()
    {
        foreach (string text in new[]
        {
            "Two mugs from ORD-1002 are chipped.",
            "ORD-1001: the box was fine, but the teapot leaks."
        })
        {
            string order = Regex.Match(text, @"ORD-\d{4}").Value;
            string product = await Ai.AskAsync($"Which product has a problem? Reply with one word from the text.\nText: {text}", maxTokens: 10);
            Console.WriteLine($"regex: {order} | AI: {product} <- {text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await PatternOrAi.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
regex: ORD-1002 | AI: mugs <- Two mugs from ORD-1002 are chipped.
regex: ORD-1001 | AI: teapot <- ORD-1001: the box was fine, but the teapot leaks.
```

A pattern for "the product with a problem" is not possible: in the second text the box is fine and the teapot is not. For the order number, however, a model would only be slower and less certain. **Combine both.**

### Step 3 – One type for many kinds of text

**Create:** `TypedExtraction.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed record Complaint(
    [property: Description("Name of the customer, or null if the text does not contain it")] string? Customer,
    [property: Description("Product with the problem, singular, or null")] string? Product,
    [property: Description("Number of affected pieces, or null if the text does not say")] int? Quantity);

public static class TypedExtraction
{
    public static async Task<Complaint> ExtractAsync(string text) => (await Ai.Chat.GetResponseAsync<Complaint>(
        $"Extract the complaint. Copy only what the text says. Use null for anything that is missing.\n\nText: {text}", Ai.Options())).Result;

    public static async Task RunAsync()
    {
        foreach (var (kind, text) in new[]
        {
            ("email", "Dear team, two mugs were chipped when I opened the box. Regards, Omar Haddad"),
            ("chat", "hi asha here, 1 teapot leaks :("),
            ("phone note", "Caller Lena Vogt. Kettle does not start. Will call again.")
        })
        {
            Complaint c = await ExtractAsync(text);
            Console.WriteLine($"{kind,-10}: customer {c.Customer ?? "null"} | product {c.Product ?? "null"} | quantity {c.Quantity?.ToString() ?? "null"}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await TypedExtraction.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
email     : customer Omar Haddad | product mugs | quantity 2
chat      : customer asha | product teapot | quantity null
phone note: customer Lena Vogt | product Kettle | quantity null
```

Three very different texts, one method, the same fields. In the phone note nobody says how many kettles there are. The careful answer is `null`. A model may write `1`, which is a *guess*, although a likely one.

Compare each field with its text. Our small model also made two mistakes: it wrote `mugs` although we asked for the singular, and it missed the `1` in "1 teapot". A `null` is an honest mistake, because your program can ask the customer. A wrong number would go unnoticed.

### Step 4 – Invented values

> **Concept.** If you ask for a field that is not in the text, the model feels pressure to fill it. Compare a demanding prompt with one that offers an honest way out.

**Create:** `Invented.cs`

```csharp
public static class Invented
{
    public static async Task RunAsync()
    {
        const string text = "My teapot leaks. Please help me. Regards, Asha";
        string demanding = await Ai.AskAsync($"Write the customer's email address and phone number.\nText: {text}", maxTokens: 60);
        string honest = await Ai.AskAsync($"""
            Text: {text}

            Find the customer's email address and phone number in the text.
            If the text does not contain a value, write: not given.
            Reply with exactly one line and nothing else, in this format:
            email: ... | phone: ...
            """, maxTokens: 60);
        Console.WriteLine($"demanding: {demanding.ReplaceLineEndings(" ")}");
        Console.WriteLine($"honest   : {honest.ReplaceLineEndings(" ")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Invented.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
demanding: It seems like the text you provided is a customer service request from a person named Asha, but it doesn't contain any email address or phone number. The text only mentions that Asha's teapot leaks and she is seeking help.   If you need to provide a response to this request,
honest   : email: not given | phone: not given
```

The text contains neither value. The first prompt offers no way to say so, and the result is a long text or, with some models, an invented address. The second prompt names the way out and the format, so a program can read the reply.

### Step 5 – Prove it

> **Concept – evidence check.** Extraction *copies*, so each value must appear in the source text. C# can check this without a model. It is the simplest and strongest protection against invented values.

**Create:** `Evidence.cs`

```csharp
public static class Evidence
{
    private static bool IsInText(string? value, string text) =>
        value is null || text.Contains(value, StringComparison.OrdinalIgnoreCase);

    public static Task RunAsync()
    {
        const string text = "Two mugs from order ORD-1002 are chipped. Regards, Omar";
        foreach (var (field, value) in new (string, string?)[]
        {
            ("customer", "Omar"),
            ("order", "ORD-1002"),
            ("order", "ORD-1020"),           // two digits exchanged
            ("email", "omar@example.com"),   // invented
            ("phone", null)
        })
            Console.WriteLine($"{field,-9} {value ?? "null",-17} {(IsInText(value, text) ? "accepted" : "REJECTED: not in the text")}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Evidence.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
customer  Omar              accepted
order     ORD-1002          accepted
order     ORD-1020          REJECTED: not in the text
email     omar@example.com  REJECTED: not in the text
phone     null              accepted
```

The exchanged digits are easy to overlook for a person, and easy to find for this check. It works for copied values only. A number word ("two" → 2) needs a different check.

### Step 6 – Dates and amounts

> **Concept – normalisation.** Texts write the same value in many ways: "3 May 2026", "2026-05-03". A database needs **one** form. Let the model *find* the text, and let C# *convert* it, because C# reports an impossible date.

**Create:** `Normalise.cs`

```csharp
using System.Globalization;

public static class Normalise
{
    public static async Task RunAsync()
    {
        foreach (string text in new[]
        {
            "I bought the kettle on 3 May 2026 for 49.90.",
            "Purchase date: 2026-05-03, paid 49.90",
            "I bought it some time in spring."
        })
        {
            string found = await Ai.AskAsync($"On which date was it bought? Reply with the date only, as written in the text, without any other words. If there is no exact date, reply: none\nText: {text}", maxTokens: 20);
            bool ok = DateOnly.TryParse(found, CultureInfo.InvariantCulture, out DateOnly date);
            Console.WriteLine($"found '{found}' -> {(ok ? date.ToString("yyyy-MM-dd") : "no usable date, ask the customer")}");
        }
        Console.WriteLine($"'31 February 2026' -> {(DateOnly.TryParse("31 February 2026", CultureInfo.InvariantCulture, out _) ? "accepted" : "rejected by C#")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Normalise.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
found '3 May 2026' -> 2026-05-03
found '2026-05-03' -> 2026-05-03
found 'none' -> no usable date, ask the customer
'31 February 2026' -> rejected by C#
```

> **Careful with 03/05/2026.** In the USA it is 5 March, in Europe 3 May. Neither a model nor C# can know which one is meant. You must know where the text comes from.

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

if (only is "all" or "1") await PatternOrAi.RunAsync();
if (only is "all" or "2") await TypedExtraction.RunAsync();
if (only is "all" or "3") await Invented.RunAsync();
if (only is "all" or "4") await Evidence.RunAsync();
if (only is "all" or "5") await Normalise.RunAsync();
```

## 6. Expected Output

Part 4 is exact. The others depend on the model.

| Field | Best tool |
|---|---|
| Order number, email address, postcode | Regex |
| Product, problem, wish | AI |
| "Does the value exist in the text?" | C# |
| Date and number format | C# |

## 7. Verification

1. Part 2: three objects with the same fields.
2. Part 4: two values are rejected.
3. Part 5: the first two texts give the same date.
4. **Try it.** Add the field `Wish` (replacement, refund or null) to `Complaint`.
5. **Try it.** Connect part 5 with part 3: accept a customer name only if `IsInText` is true.

**Key takeaways**

- Extraction copies, and never invents.
- Use regex for fixed forms and AI for meaning.
- Allow `null`, and check each value against the source.

Next: [Lab 06 – Implementing AI-Powered Document Summarization](06-Implementing-AI-Powered-Document-Summarization.md)
