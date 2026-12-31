# Lab 06 – Implementing AI-Powered Document Summarization

## 1. Context

A **summary** makes a long text short and keeps what matters. But what matters depends on the **reader**. A manager wants the decision, and a technician wants the details.

> **Concept – telling a friend about a film.** To one friend you say "a sad love story". Another one asks about the actors. The film is the same, and both summaries are correct. Before you summarize, decide: *for whom, how long, and what must not be missing?*

| Kind | How it works |
|---|---|
| **Extractive** | Picks the most important original sentences |
| **Abstractive** | Writes new sentences |

Extractive summaries cannot invent anything. Abstractive ones read better, but can contain errors.

## 2. Goal

- Compare a vague request with a precise one.
- Summarize one text for different readers.
- Compare extractive and abstractive summaries.
- Summarize a document that is too long for one call.
- Check that important facts survived.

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
mkdir C:\LearnPath\Module07\Lab06
cd C:\LearnPath\Module07\Lab06
dotnet new console -n DocumentSummaries -f net10.0
cd DocumentSummaries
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

**Create:** `Report.cs`

```csharp
public static class Report
{
    public const string Text = """
        On 12 May, the packing machine in Hall 2 stopped at 9:40. A plastic belt had broken because of normal wear.
        The technician Lena Vogt replaced it with the last spare belt and restarted the machine at 11:10.
        Nobody was hurt. During the stop, 340 parcels could not be packed. They will be sent one day late.
        The team ate lunch early and used the time to clean the hall.
        Lena recommends checking the belts every month and ordering five spare belts immediately.
        """;
}
```

### Step 2 – Vague or precise

**Create:** `Precise.cs`

```csharp
public static class Precise
{
    public static async Task RunAsync()
    {
        Console.WriteLine("VAGUE:\n" + await Ai.AskAsync($"Summarize this.\n{Report.Text}", maxTokens: 200));
        Console.WriteLine("\nPRECISE:\n" + await Ai.AskAsync($"""
            {Report.Text}

            Summarize the report. Use only facts from it. Reply with exactly these 3 lines, at most 12 words each:
            What happened: ...
            Effect on customers: ...
            To do now: ...
            """, maxTokens: 120));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Precise.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
VAGUE:
On May 12th, a packing machine in Hall 2 stopped at 9:40 AM due to normal wear and tear. Lena Vogt, the technician, replaced the broken plastic belt with the last spare belt available and restarted the machine at 11:10 AM. No one was injured during the stop. During the machine's downtime, 340 parcels could not be packed and will be sent one day late. The team took advantage of the break to clean the hall early. Lena Vogt recommended checking the belts every month and ordering five spare belts immediately.

PRECISE:
What happened: Machine stopped due to belt breakage.
Effect on customers: 340 parcels delayed.
To do now: Check belts monthly, order spares.
```

The vague version decides by itself what is important and how long it is. The precise version always has the same shape, so that ten reports can be compared quickly.

### Step 3 – Different readers

**Create:** `Readers.cs`

```csharp
public static class Readers
{
    public static async Task RunAsync()
    {
        foreach (var (reader, focus) in new[]
        {
            ("customer", "Is my parcel late, and by how much? No internal details."),
            ("technician", "Cause, repair and spare parts."),
            ("manager", "Business effect and the decision that is needed.")
        })
            Console.WriteLine($"[{reader}]\n{await Ai.AskAsync($"""
                Summarize the report in at most two short sentences for this reader: {reader}.
                Focus: {focus}
                Use only facts from the report.

                {Report.Text}
                """, maxTokens: 90)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Readers.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
[customer]
On 12 May, the packing machine in Hall 2 stopped due to a broken plastic belt, causing 340 parcels to be sent one day late. Lena Vogt recommends checking belts monthly and ordering five spare belts.

[technician]
On May 12th, a broken plastic belt caused the packing machine in Hall 2 to stop. Technician Lena Vogt replaced the belt and restarted the machine. Additionally, she recommended checking belts monthly and ordering more spares.

[manager]
On May 12, the packing machine in Hall 2 stopped due to a broken plastic belt. The machine was restarted after 1 hour and 30 minutes, causing a delay of one day for 340 parcels. Lena Vogt recommends monthly belt inspections and ordering five spare belts immediately.
```

**What changed?** Only the reader and the focus. Now check the customer version. We wrote "No internal details", but in our run it still names the machine, the hall and a colleague. A customer should not see that. An instruction is a wish and not a guarantee, so read such texts before you send them. A safer way: give the model only the facts that a customer may know.

### Step 4 – Choose sentences or write new ones

> **Concept.** For the extractive way, we number the sentences and ask only for the **numbers**. C# then prints the originals. So each word is guaranteed to come from the document.

**Create:** `ExtractOrWrite.cs`

```csharp
using System.Text.RegularExpressions;

public static class ExtractOrWrite
{
    public static async Task RunAsync()
    {
        string[] sentences = Regex.Split(Report.Text.ReplaceLineEndings(" "), @"(?<=[.!?])\s+").Where(s => s.Length > 0).ToArray();
        string numbered = string.Join("\n", sentences.Select((s, i) => $"{i + 1}. {s}"));

        string answer = await Ai.AskAsync($"Which 3 sentences are the most important for a manager? Reply with the 3 numbers only, separated by commas.\n\n{numbered}", maxTokens: 20);
        Console.WriteLine($"Model chose: {answer}\nEXTRACTIVE:");
        foreach (int n in Regex.Matches(answer, @"\d+").Select(m => int.Parse(m.Value)).Where(n => n >= 1 && n <= sentences.Length).Distinct().Order())
            Console.WriteLine("  " + sentences[n - 1]);

        Console.WriteLine("ABSTRACTIVE:\n  " + await Ai.AskAsync($"Summarize for a manager in two short sentences.\n\n{Report.Text}", maxTokens: 90));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ExtractOrWrite.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Model chose: 1,3,7
EXTRACTIVE:
  On 12 May, the packing machine in Hall 2 stopped at 9:40.
  The technician Lena Vogt replaced it with the last spare belt and restarted the machine at 11:10.
  The team ate lunch early and used the time to clean the hall.
ABSTRACTIVE:
  On 12 May, the packing machine in Hall 2 stopped due to a broken plastic belt. Lena Vogt replaced it and restarted the machine by 11:10 AM, ensuring no injuries. However, 340 parcels will be delayed by one day. The team used the downtime to clean the hall. Lena recommends monthly belt checks and ordering five spare belts.
```

For contracts, medical texts or laws, the extractive way is safer: nothing can be reworded by mistake. The *choice* of sentences can still be poor: in our run the small model chose the early lunch and not the 340 late parcels.

### Step 5 – A document that is too long

> **Concept – map and reduce.** Cut the document into parts (**chunks**). Summarize each part (*map*). Then summarize the summaries (*reduce*). It is like four people who each read one chapter and then talk to each other.

**Create:** `LongDocument.cs`

```csharp
public static class LongDocument
{
    private static readonly string[] Chapters =
    [
        "January: The shop sold 900 boxes of tea. A new supplier from Assam was added. The heating was repaired.",
        "February: Sales fell to 700 boxes because of a strike at the port. Two customers cancelled their contracts.",
        "March: Sales rose to 1,200 boxes. The new mint tea was the best product. A second packer was hired."
    ];

    public static async Task RunAsync()
    {
        List<string> parts = [];
        foreach (string chapter in Chapters)                                          // map
        {
            string summary = await Ai.AskAsync($"Summarize in one sentence of at most 15 words. Keep the month and the sales number.\n\n{chapter}", maxTokens: 50);
            parts.Add(summary);
            Console.WriteLine($"part : {summary}");
        }
        string total = await Ai.AskAsync(                                              // reduce
            $"Summarize the development of the quarter in at most two sentences. Use only these notes.\n\n{string.Join("\n", parts)}", maxTokens: 90);
        Console.WriteLine($"total: {total}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await LongDocument.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
part : January sales: 900 boxes of tea; new Assam supplier added, heating repaired.
part : February sales fell to 700 boxes due to port strike and customer cancellations.
part : March sales reached 1,200 boxes; mint tea was bestseller; second packer hired.
total: In the first quarter, sales fluctuated with January sales at 900 boxes, including the addition of a new Assam supplier and repair of the heating system. In February, sales dropped to 700 boxes due to a port strike and customer cancellations. March saw a significant recovery with sales reaching 1,200 boxes, with mint tea as the bestseller and the hiring of a second packer.
```

What is lost in the first step is lost forever. That is why the instruction names the facts to keep: the month and the number. Cut documents at chapters or paragraphs, never in the middle of a sentence.

### Step 6 – Did the important facts survive?

> **Concept.** Before you use a summary, let C# check two things: **must-have facts** are present, and **every number** in the summary also appears in the original.

**Create:** `CheckSummary.cs`

```csharp
using System.Text.RegularExpressions;

public static class CheckSummary
{
    private static string Check(string summary, string original, params string[] mustHave)
    {
        string[] missing = mustHave.Where(m => !summary.Contains(m, StringComparison.OrdinalIgnoreCase)).ToArray();
        string[] invented = Regex.Matches(summary, @"\d+").Select(m => m.Value).Where(n => !original.Contains(n)).ToArray();
        return (missing.Length, invented.Length) == (0, 0) ? "OK"
            : $"missing: [{string.Join(", ", missing)}] unknown numbers: [{string.Join(", ", invented)}]";
    }

    public static async Task RunAsync()
    {
        string ai = await Ai.AskAsync($"Summarize in two sentences. Include the number of late parcels.\n\n{Report.Text}", maxTokens: 90);
        foreach (string summary in new[]
        {
            ai,
            "The machine stopped and was repaired.",
            "The machine stopped and 430 parcels are late."
        })
            Console.WriteLine($"{summary.ReplaceLineEndings(" ")}\n   => {Check(summary, Report.Text, "340")}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckSummary.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
On 12 May, the packing machine in Hall 2 stopped due to a broken plastic belt, and Lena Vogt, the technician, replaced it and restarted the machine at 11:10. During the stop, 340 parcels could not be packed and will be sent one day late. The team used the downtime to clean the hall and Lena recommended checking belts monthly and ordering five spare belts.
   => OK

The machine stopped and was repaired.
   => missing: [340] unknown numbers: []

The machine stopped and 430 parcels are late.
   => missing: [340] unknown numbers: [430]
```

The third summary sounds perfect, but two digits are exchanged. A reader would not notice it, and the check does. This check cannot find *every* error, for example a wrong cause.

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

if (only is "all" or "1") await Precise.RunAsync();
if (only is "all" or "2") await Readers.RunAsync();
if (only is "all" or "3") await ExtractOrWrite.RunAsync();
if (only is "all" or "4") await LongDocument.RunAsync();
if (only is "all" or "5") await CheckSummary.RunAsync();
```

## 6. Expected Output

| You need | Use |
|---|---|
| Fast comparison of many reports | A fixed format |
| Exact original wording | Extractive |
| Easy reading | Abstractive, with a check |
| A document longer than the context window | Map and reduce |

## 7. Verification

1. Part 1: the precise version has three lines.
2. Part 3: each extractive line appears word for word in `Report.cs`.
3. Part 5: the summary with 430 is rejected.
4. **Try it.** Add a reader "press" with your own focus.
5. **Try it.** In part 4, remove "Keep the month and the sales number". What is missing in the total?

**Key takeaways**

- Name the reader, the length and the must-have facts.
- Long documents: summarize parts first, then the summaries.
- Check numbers with C#.

Next: [Lab 07 – Implementing AI-Based Email Generation](07-Implementing-AI-Based-Email-Generation.md)
