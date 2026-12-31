# Lab 04 – Implementing AI-Based Text Classification

## 1. Context

**Classification** means putting a text into one of several **categories** (labels) that you chose before.

```text
"The mug arrived broken"  ─▶ Damage
"Where is my parcel?"     ─▶ Delivery
```

> **Concept – sorting the post.** A person in the mail room reads each letter for a moment and puts it in the correct box. They do not answer it. Classification is that step. It decides *where* something goes.

Typical uses: route tickets, detect spam, measure the mood of reviews, find urgent messages.

| Kind | Example | Number of labels per text |
|---|---|---|
| **Binary** | spam: yes or no | One of two |
| **Multi-class** | Delivery, Damage, Payment | Exactly one of many |
| **Multi-label** | Damage **and** Payment | None, one or several |

## 2. Goal

- Compare keyword rules with AI classification.
- Write clear label descriptions.
- Use all three kinds.
- Handle texts that fit nowhere.
- Measure the quality with numbers.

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
mkdir C:\LearnPath\Module07\Lab04
cd C:\LearnPath\Module07\Lab04
dotnet new console -n TextClassification -f net10.0
cd TextClassification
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

### Step 2 – Keywords or AI?

**Create:** `KeywordsOrAi.cs`

```csharp
public static class KeywordsOrAi
{
    private static string ByKeyword(string text)
    {
        text = text.ToLowerInvariant();
        if (text.Contains("broken")) return "Damage";
        if (text.Contains("delivery") || text.Contains("parcel")) return "Delivery";
        if (text.Contains("invoice") || text.Contains("charged")) return "Payment";
        return "Other";
    }

    public static async Task<string> ByAiAsync(string text) => (await Ai.AskAsync($"""
        Classify the customer message. Reply with one label only.

        Damage: the product is broken, cracked, wet or does not work
        Delivery: where the parcel is, or when it arrives
        Payment: prices, invoices, charges, money back
        Other: everything else

        Message: {text}
        Label:
        """, maxTokens: 10)).Trim('.', ' ');

    public static async Task RunAsync()
    {
        foreach (var (text, expected) in new[]
        {
            ("The mug is broken.", "Damage"),
            ("The teapot has a crack in it.", "Damage"),                    // no keyword
            ("My parcel was charged twice.", "Payment"),                    // misleading keyword
            ("Nothing has come yet and it is Friday.", "Delivery")          // no keyword
        })
            Console.WriteLine($"{text,-42} expected {expected,-8} keyword {ByKeyword(text),-8} AI {await ByAiAsync(text)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await KeywordsOrAi.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
The mug is broken.                         expected Damage   keyword Damage   AI Damage
The teapot has a crack in it.              expected Damage   keyword Other    AI Damage
My parcel was charged twice.               expected Payment  keyword Delivery AI Payment
Nothing has come yet and it is Friday.     expected Delivery keyword Other    AI Delivery
```

Keywords are free and fast, but they know only the words you thought of. The AI understands other wordings. If your texts always contain the same clear words, keywords are the better choice.

### Step 3 – Describe your labels

> **Concept.** A label name alone can be unclear. Does "Level 2" mean urgent? A short description for each label is the cheapest way to better results.

**Create:** `LabelDescriptions.cs`

```csharp
public static class LabelDescriptions
{
    public static async Task RunAsync()
    {
        const string onlyNames = "Classify the ticket as P1, P2 or P3.";
        const string described = """
            Classify the ticket as P1, P2 or P3.
            P1: somebody can be hurt
            P2: the customer cannot use the product
            P3: a question, a wish or praise
            """;
        foreach (var (ticket, expected) in new[]
        {
            ("The mug handle broke and hot tea burned my hand.", "P1"),
            ("The kettle does not turn on.", "P2"),
            ("Do you also sell red mugs?", "P3")
        })
        {
            string a = await Ai.AskAsync($"{onlyNames} Reply with the label only.\nTicket: {ticket}", maxTokens: 5);
            string b = await Ai.AskAsync($"{described}\nReply with the label only.\nTicket: {ticket}", maxTokens: 5);
            Console.WriteLine($"expected {expected} | names only: {a} | with descriptions: {b} | {ticket}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await LabelDescriptions.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
expected P1 | names only: P1 | with descriptions: P1 | The mug handle broke and hot tea burned my hand.
expected P2 | names only: P3 | with descriptions: P2 | The kettle does not turn on.
expected P3 | names only: P3 | with descriptions: P3 | Do you also sell red mugs?
```

Without a description, the model must guess *your* rules. Compare both columns with the expected label. In our run the broken kettle became `P3` without a description, and `P2` with it.

### Step 4 – Yes or no, and several labels

**Create:** `OtherKinds.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed record Topics(bool MentionsDamage, bool MentionsDelivery, bool MentionsPayment);

public static class OtherKinds
{
    public static async Task RunAsync()
    {
        Console.WriteLine("Binary: is it spam?");
        foreach (string text in new[] { "WIN a free phone now, click here!!!", "Can you send me the invoice again?" })
            Console.WriteLine($"   {await Ai.AskAsync($"Is this message spam? Reply with Yes or No only.\nMessage: {text}", maxTokens: 5),-4} <- {text}");

        Console.WriteLine("Multi-label: which topics?");
        foreach (string text in new[]
        {
            "The parcel came a week late and the mug was broken.",
            "I was charged twice.",
            "Your tea is wonderful!"
        })
        {
            Topics t = (await Ai.Chat.GetResponseAsync<Topics>(
                $"For each topic, decide if the message really mentions it.\nMessage: {text}", Ai.Options())).Result;
            Console.WriteLine($"   damage {t.MentionsDamage,-5} delivery {t.MentionsDelivery,-5} payment {t.MentionsPayment,-5} <- {text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await OtherKinds.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Binary: is it spam?
   Yes  <- WIN a free phone now, click here!!!
   No   <- Can you send me the invoice again?
Multi-label: which topics?
   damage True  delivery True  payment False <- The parcel came a week late and the mug was broken.
   damage True  delivery False payment True  <- I was charged twice.
   damage False delivery False payment False <- Your tea is wonderful!
```

For several labels, one yes/no field for each topic is clearer than a list. The model must decide about each one, and cannot forget one. It can still be wrong: in our run, "I was charged twice" was also marked as damage. A description for each field helps, as in Step 3.

### Step 5 – Text that fits nowhere

> **Concept.** Without an exit, the model must choose a wrong label. Offer `Other`, and check in C# that the answer is really one of your labels.

**Create:** `NoFit.cs`

```csharp
public static class NoFit
{
    private static string Check(string answer, params string[] allowed) =>
        allowed.FirstOrDefault(a => a.Equals(answer.Trim('.', ' '), StringComparison.OrdinalIgnoreCase)) ?? "NeedsReview";

    public static async Task RunAsync()
    {
        const string text = "Do you have jobs for students?";
        string forced = await Ai.AskAsync($"Classify as Damage, Delivery or Payment. Reply with the label only.\nMessage: {text}", maxTokens: 10);
        Console.WriteLine($"without Other: {forced}");
        Console.WriteLine($"with Other   : {await KeywordsOrAi.ByAiAsync(text)}");

        Console.WriteLine("\nCheck of different model answers:");
        foreach (string answer in new[] { "damage.", "Delivery", "It is probably a payment problem", "Jobs" })
            Console.WriteLine($"   '{answer}' -> {Check(answer, "Damage", "Delivery", "Payment", "Other")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await NoFit.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
without Other: Delivery
with Other   : Other

Check of different model answers:
   'damage.' -> Damage
   'Delivery' -> Delivery
   'It is probably a payment problem' -> NeedsReview
   'Jobs' -> NeedsReview
```

`Check` accepts small differences (capital letters, a full stop). Everything else goes to a person and not into a wrong queue.

### Step 6 – Measure

> **Concept – accuracy.** *Correct answers divided by all answers.* Look also at **which** label is wrong. A single number can hide that one label never works.

**Create:** `Measure.cs`

```csharp
public static class Measure
{
    public static async Task RunAsync()
    {
        (string Text, string Expected)[] tests =
        [
            ("The lid does not close.", "Damage"), ("The tea packet was wet.", "Damage"),
            ("When will it be here?", "Delivery"), ("Tracking shows nothing.", "Delivery"),
            ("I want my money back.", "Payment"), ("Please send me a bill.", "Payment"),
            ("Do you sell coffee?", "Other"), ("Thank you, great service!", "Other")
        ];
        List<(string Expected, string Got)> results = [];
        foreach (var (text, expected) in tests)
        {
            string got = await KeywordsOrAi.ByAiAsync(text);
            results.Add((expected, got));
            if (got != expected) Console.WriteLine($"WRONG: '{text}' expected {expected}, got {got}");
        }
        Console.WriteLine($"Accuracy: {results.Count(r => r.Expected == r.Got)} of {results.Count}");
        foreach (var group in results.GroupBy(r => r.Expected))
            Console.WriteLine($"   {group.Key,-8} {group.Count(r => r.Expected == r.Got)} of {group.Count()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Measure.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Accuracy: 8 of 8
   Damage   2 of 2
   Delivery 2 of 2
   Payment  2 of 2
   Other    2 of 2
```

Eight texts are enough to learn. For a real decision, use at least 20 for each label, written by real customers.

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

if (only is "all" or "1") await KeywordsOrAi.RunAsync();
if (only is "all" or "2") await LabelDescriptions.RunAsync();
if (only is "all" or "3") await OtherKinds.RunAsync();
if (only is "all" or "4") await NoFit.RunAsync();
if (only is "all" or "5") await Measure.RunAsync();
```

## 6. Expected Output

The labels depend on the model, and small models make mistakes. That is exactly why Step 6 exists.

| Situation | Choose |
|---|---|
| Clear, fixed words | Keywords |
| Many wordings and languages | AI |
| Several topics in one text | One yes/no field per topic |
| No label fits | `Other`, or a person |

## 7. Verification

1. Part 1: the keyword column has at least two wrong labels.
2. Part 4: a full sentence as an answer leads to `NeedsReview`.
3. Part 5: prints one total and four single results.
4. **Try it.** Add difficult texts to part 5, for example "The box was damaged, so I want my money back." Which label is correct for *you*? Write this rule into the label description, and check that nothing else got worse.
5. **Try it.** Write a message in another language you know.

**Key takeaways**

- Choose the kind first: binary, multi-class or multi-label.
- Descriptions, an exit label and a check in C# make it reliable.
- Measure before you trust it.

Next: [Lab 05 – Implementing AI-Based Information Extraction](05-Implementing-AI-Based-Information-Extraction.md)
