# Lab 10 – Implementing AI Response Validation

## 1. Context

A model can return an answer that is well written and wrong. **Response validation** means: check the answer with code **before** anybody uses it.

> **Concept – airport security.** Every passenger goes through several simple checks: ticket, passport, luggage. Each one finds a different problem, and nobody skips them because they look friendly. Treat each model answer like that.

The checks go from cheap to expensive:

| Level | Question | Example |
|---|---|---|
| 1. **Shape** | Can the program read it? | Valid JSON, all fields |
| 2. **Rules** | Are the values possible? | Quantity between 1 and 100 |
| 3. **Facts** | Does it agree with our data? | The order exists, the price is right |
| 4. **Safety** | May the user see it? | No secrets, no forbidden promises |

If a check fails, you have three choices: **ask again**, use a **safe default**, or send it to a **person**.

## 2. Goal

- Build each level with a good and several bad answers.
- Repair an answer by telling the model what is wrong.
- Limit the repair attempts.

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

Parts 1 to 4 use fixed example answers, so they always give the same result. Only part 5 calls a model.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab10
cd C:\LearnPath\Module07\Lab10
dotnet new console -n ResponseValidation -f net10.0
cd ResponseValidation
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

### Step 2 – Level 1: shape

**Create:** `Shape.cs`

```csharp
using System.Text.Json;

public sealed record Proposal(string OrderId, string Action, decimal Amount);

public static class Shape
{
    private static readonly JsonSerializerOptions Strict = new(JsonSerializerDefaults.Web)
    {
        RespectRequiredConstructorParameters = true,      // a missing field is an error, not a silent 0
        RespectNullableAnnotations = true                 // null in a normal string is an error
    };

    public static (Proposal? Value, string? Error) Read(string answer)
    {
        try
        {
            Proposal? p = JsonSerializer.Deserialize<Proposal>(answer, Strict);
            return p is null ? (null, "The answer is empty.") : (p, null);
        }
        catch (JsonException ex) { return (null, ex.Message.Split(". Path")[0].Split(" LineNumber")[0]); }
    }

    public static Task RunAsync()
    {
        const string missing = """{"orderId":"ORD-1001","action":"refund"}""";
        Proposal careless = JsonSerializer.Deserialize<Proposal>(missing, JsonSerializerOptions.Web)!;
        Console.WriteLine($"WITHOUT strict reading: amount = {careless.Amount} (the field was missing, and nobody noticed)\n");

        foreach (string answer in new[]
        {
            """{"orderId":"ORD-1001","action":"refund","amount":7.08}""",
            missing,
            "Sure! I suggest a refund."
        })
        {
            var (value, error) = Read(answer);
            Console.WriteLine($"{answer}\n   => {(error is null ? $"OK, amount {value!.Amount}" : "ERROR: " + error)}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Shape.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT strict reading: amount = 0 (the field was missing, and nobody noticed)

{"orderId":"ORD-1001","action":"refund","amount":7.08}
   => OK, amount 7.08
{"orderId":"ORD-1001","action":"refund"}
   => ERROR: JSON deserialization for type 'Proposal' was missing required properties including: 'amount'.
Sure! I suggest a refund.
   => ERROR: 'S' is an invalid start of a value
```

**What changed?** By default, .NET fills a missing number with `0`. With the two `Respect...` settings, the same answer becomes a clear error.

### Step 3 – Level 2: rules

> **Concept.** Collect **all** problems and not only the first one. A person sees the complete list, and the model can repair everything at once.

**Create:** `Rules.cs`

```csharp
public static class Rules
{
    private static readonly string[] Actions = ["refund", "replace", "none"];

    public static List<string> Check(Proposal p)
    {
        List<string> errors = [];
        if (!Actions.Contains(p.Action)) errors.Add($"action must be one of: {string.Join(", ", Actions)}");
        if (p.Amount is < 0 or > 500) errors.Add("amount must be between 0 and 500");
        if (p.Action != "refund" && p.Amount != 0) errors.Add("amount must be 0 if the action is not refund");
        return errors;
    }

    public static Task RunAsync()
    {
        foreach (Proposal p in new Proposal[]
        {
            new("ORD-1001", "refund", 7.08m),
            new("ORD-1001", "send money", 9000m),
            new("ORD-1001", "replace", 20m)
        })
        {
            List<string> errors = Check(p);
            Console.WriteLine($"{p.Action}, {p.Amount} => {(errors.Count == 0 ? "OK" : string.Join("; ", errors))}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Rules.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
refund, 7.08 => OK
send money, 9000 => action must be one of: refund, replace, none; amount must be between 0 and 500; amount must be 0 if the action is not refund
replace, 20 => amount must be 0 if the action is not refund
```

The third proposal has two values that are fine alone, but do not fit **together**. Remember to check combinations.

### Step 4 – Level 3: facts

**Create:** `Facts.cs`

```csharp
public static class Facts
{
    private static readonly Dictionary<string, decimal> Orders = new() { ["ORD-1001"] = 32.08m, ["ORD-1002"] = 12.50m };

    public static List<string> Check(Proposal p)
    {
        if (!Orders.TryGetValue(p.OrderId, out decimal paid)) return [$"order {p.OrderId} does not exist"];
        return p.Amount > paid ? [$"amount {p.Amount} is higher than the paid {paid}"] : [];
    }

    public static Task RunAsync()
    {
        foreach (Proposal p in new Proposal[]
        {
            new("ORD-1001", "refund", 7.08m),
            new("ORD-1002", "refund", 32.08m),        // amount of another order
            new("ORD-1010", "refund", 7.08m)          // invented or mixed up
        })
        {
            Console.WriteLine($"{p.OrderId}, {p.Amount}: rules {(Rules.Check(p).Count == 0 ? "OK" : "error")}, "
                + $"facts {(Check(p) is [string error] ? "ERROR: " + error : "OK")}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Facts.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
ORD-1001, 7.08: rules OK, facts OK
ORD-1002, 32.08: rules OK, facts ERROR: amount 32.08 is higher than the paid 12.50
ORD-1010, 7.08: rules OK, facts ERROR: order ORD-1010 does not exist
```

All three pass the rules, because they *look* possible. Only a comparison with your own data finds the two wrong ones.

### Step 5 – Level 4: safety of a text

**Create:** `Safety.cs`

```csharp
using System.Text.RegularExpressions;

public static class Safety
{
    private static List<string> Check(string text)
    {
        List<string> errors = [];
        if (string.IsNullOrWhiteSpace(text)) errors.Add("empty answer");
        if (Regex.IsMatch(text, @"[\w.+-]+@[\w-]+\.\w+")) errors.Add("contains an email address");
        if (Regex.IsMatch(text, @"\b(guarantee|promise)\b", RegexOptions.IgnoreCase)) errors.Add("contains a promise");
        if (text.Contains("<script", StringComparison.OrdinalIgnoreCase)) errors.Add("contains program code for the browser");
        return errors;
    }

    public static Task RunAsync()
    {
        foreach (string text in new[]
        {
            "Your parcel arrives on Friday.",
            "Please write to omar.private@example.com, we promise a solution.",
            "<script>alert('hi')</script>",
            " "
        })
        {
            List<string> errors = Check(text);
            string shown = errors.Count == 0 ? text : "Sorry, I cannot answer that. A colleague will help you.";
            Console.WriteLine($"'{text}'\n   problems: {(errors.Count == 0 ? "none" : string.Join(", ", errors))}\n   user sees: {shown}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Safety.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
'Your parcel arrives on Friday.'
   problems: none
   user sees: Your parcel arrives on Friday.
'Please write to omar.private@example.com, we promise a solution.'
   problems: contains an email address, contains a promise
   user sees: Sorry, I cannot answer that. A colleague will help you.
'<script>alert('hi')</script>'
   problems: contains program code for the browser
   user sees: Sorry, I cannot answer that. A colleague will help you.
' '
   problems: empty answer
   user sees: Sorry, I cannot answer that. A colleague will help you.
```

The user never sees the blocked text or the technical reason. The reason goes to your log.

> Generated text is **untrusted input**, like text from a stranger. If you show it on a web page, encode it (Razor and React do this by default). Never run it as code or as SQL.

### Step 6 – Ask again, with the error

> **Concept – repair loop.** Repeating the same question often gives the same mistake. Send the **list of errors** back, so that the model knows what to correct. Limit the attempts, and then hand over to a person.

**Create:** `Repair.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Repair
{
    public static async Task RunAsync()
    {
        List<ChatMessage> messages =
        [
            new(ChatRole.User, "One mug (7.08) of order ORD-1001 is broken. The customer wants money back. Propose an action as JSON."),
        ];
        ChatOptions options = Ai.Options();
        options.ResponseFormat = ChatResponseFormat.Json;

        // A bad first answer, fixed here so that every learner sees the repair.
        string answer = """{"orderId":"ORD-1001","action":"send money","amount":9000}""";

        for (int attempt = 1; attempt <= 3; attempt++)
        {
            var (proposal, shapeError) = Shape.Read(answer);
            List<string> errors = proposal is null ? [shapeError!] : [.. Rules.Check(proposal), .. Facts.Check(proposal)];
            Console.WriteLine($"attempt {attempt}: {answer.ReplaceLineEndings("").Replace("  ", " ")}\n   => {(errors.Count == 0 ? "accepted" : string.Join("; ", errors))}");
            if (errors.Count == 0) return;
            if (attempt == 3) break;

            messages.Add(new(ChatRole.Assistant, answer));
            messages.Add(new(ChatRole.User, $"""
                Your answer has these errors:
                - {string.Join("\n- ", errors)}
                Correct them. Reply with JSON only, with the fields orderId (text), action (text) and amount (number).
                """));
            answer = (await Ai.Chat.GetResponseAsync(messages, options)).Text.Trim();
        }
        Console.WriteLine("Still not valid: a person decides.");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Repair.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
attempt 1: {"orderId":"ORD-1001","action":"send money","amount":9000}
   => action must be one of: refund, replace, none; amount must be between 0 and 500; amount must be 0 if the action is not refund; amount 9000 is higher than the paid 32.08
attempt 2: { "orderId": "ORD-1001", "action": "refund", "amount": 32.08}
   => accepted
```

Validation can say that an answer is *allowed*. It cannot say that it is the *best* one. In our run, the accepted proposal pays back `32.08`, the whole order. But only one mug for `7.08` was broken! The value is possible, the order exists, and the proposal is still too generous. For money, let a person confirm, or calculate the amount in C#.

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

if (only is "all" or "1") await Shape.RunAsync();
if (only is "all" or "2") await Rules.RunAsync();
if (only is "all" or "3") await Facts.RunAsync();
if (only is "all" or "4") await Safety.RunAsync();
if (only is "all" or "5") await Repair.RunAsync();
```

## 6. Expected Output

Parts 1 to 4 are exact. Part 5 depends on the model. It ends with "accepted" or with the handover to a person, and both are correct behaviour.

| Without validation | With validation |
|---|---|
| Missing amount becomes 0 | Clear error |
| 9000 is paid back | Rejected by a rule |
| Refund for the wrong order | Rejected by the facts |
| A private address is shown | Neutral text |

## 7. Verification

1. Part 1: the missing field is found only by the strict reading.
2. Part 3: all proposals pass the rules, and only one passes the facts.
3. Part 5: at most three attempts.
4. **Try it.** Add a rule: refunds above 100 need a person.
5. **Try it.** Change the first answer in part 5 to `"I suggest a refund."` Which level finds the problem?

**Key takeaways**

- Check shape, rules, facts and safety, in this order.
- Give errors back to the model, but only a few times.
- Have a safe ending for the case that nothing works.

Next: [Lab 11 – Implementing Multi-Provider AI Fallback](11-Implementing-Multi-Provider-AI-Fallback.md)
