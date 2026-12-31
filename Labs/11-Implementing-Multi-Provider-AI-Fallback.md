# Lab 11 – Implementing Multi-Provider AI Fallback

## 1. Context

If your application uses one AI provider and this provider has a bad day, your application has a bad day too. A **fallback** uses a second provider when the first one fails.

> **Concept – a power cut in a hospital.** When the electricity fails, a generator starts. Nobody asks the patients. But the generator is weaker, so only important machines run. In the same way, a fallback model may be weaker, and you must know *which tasks* it may do.

Module 06, Lab 14 explains the basic order "retry, then fallback". This lab is about the **decisions** in a real application:

1. *Which* errors lead to a fallback?
2. How do you avoid asking a broken provider again and again?
3. May the second provider see this data?
4. Is the answer of the second provider good enough?

## 2. Goal

- Decide for each error between "next provider" and "stop".
- Use a circuit breaker to skip a broken provider.
- Respect privacy rules when choosing a provider.
- Treat a bad answer like a failure.
- Run a fallback with a real model.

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

Parts 1 to 4 use fake providers, so you see each situation exactly. Part 5 uses a real model.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab11
cd C:\LearnPath\Module07\Lab11
dotnet new console -n ProviderFallback -f net10.0
cd ProviderFallback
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

**Create:** `FakeProvider.cs`

```csharp
public sealed class ProviderException(int status) : Exception($"HTTP {status}") { public int Status => status; }

// Each call takes the next step of the script: a status code, or a text for a normal answer.
public sealed class FakeProvider(string name, bool isLocal, params string[] script)
{
    private int _calls;
    public string Name => name;
    public bool IsLocal => isLocal;

    public string Ask()
    {
        string step = script[Math.Min(_calls++, script.Length - 1)];
        return int.TryParse(step, out int status) ? throw new ProviderException(status) : step;
    }
}
```

### Step 2 – Which errors lead to a fallback?

> **Concept.** Ask: *would another provider have the same problem?* If the provider is broken: no, so switch. If **your request** is wrong (400): yes, so switching only wastes money.

**Create:** `WhichErrors.cs`

```csharp
public static class WhichErrors
{
    public static bool ShouldSwitch(int status) => status is 401 or 403 or 408 or 429 or >= 500;

    private static string Ask(params FakeProvider[] providers)
    {
        foreach (FakeProvider p in providers)
        {
            try { return $"{p.Ask()} (from {p.Name})"; }
            catch (ProviderException ex) when (ShouldSwitch(ex.Status)) { Console.WriteLine($"   {p.Name}: {ex.Message} -> next provider"); }
            catch (ProviderException ex) { return $"Stopped at {p.Name}: {ex.Message}, please correct the request"; }
        }
        return "No provider is available.";
    }

    public static Task RunAsync()
    {
        foreach (string first in new[] { "Hello", "503", "429", "401", "400" })
        {
            Console.WriteLine($"Provider A returns: {first}");
            Console.WriteLine($"   => {Ask(new("A", false, first), new("B", true, "Hello"))}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WhichErrors.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Provider A returns: Hello
   => Hello (from A)
Provider A returns: 503
   A: HTTP 503 -> next provider
   => Hello (from B)
Provider A returns: 429
   A: HTTP 429 -> next provider
   => Hello (from B)
Provider A returns: 401
   A: HTTP 401 -> next provider
   => Hello (from B)
Provider A returns: 400
   => Stopped at A: HTTP 400, please correct the request
```

With `401` (wrong key) the user still gets an answer, but somebody must repair the key. Send an alarm to your team for this one.

### Step 3 – Circuit breaker

> **Concept.** If provider A has been broken for an hour, why ask it first for *every* user? Each user waits for the same error. A **circuit breaker** works like the fuse in your house. After several failures it opens, and A is skipped. After a pause, **one** request tests whether A works again.
>
> ```text
> CLOSED (normal) ──3 failures──▶ OPEN (skip) ──pause over──▶ HALF-OPEN (one test)
>        ▲                                                         │
>        └──────────────── test succeeds ◀─────────────────────────┘
> ```

**Create:** `Breaker.cs`

```csharp
public sealed class CircuitBreaker(int maxFailures, TimeSpan pause)
{
    private int _failures;
    private DateTime _openUntil = DateTime.MinValue;

    public bool MayCall(DateTime now) => now >= _openUntil;
    public void Success() => _failures = 0;
    public void Failure(DateTime now)
    {
        if (++_failures >= maxFailures) _openUntil = now + pause;      // open, or stay open after a failed test
    }
}

public static class Breaker
{
    public static Task RunAsync()
    {
        FakeProvider a = new("A", false, "503", "503", "503", "Hello again");
        CircuitBreaker breaker = new(maxFailures: 3, pause: TimeSpan.FromSeconds(30));
        DateTime start = new(2026, 1, 1, 12, 0, 0);

        foreach (int second in new[] { 0, 1, 2, 3, 4, 35, 36 })          // simulated clock, no real waiting
        {
            DateTime now = start.AddSeconds(second);
            string result;
            if (!breaker.MayCall(now)) result = "A is skipped, B answers immediately";
            else
            {
                try { result = $"A answers: {a.Ask()}"; breaker.Success(); }
                catch (ProviderException ex) { result = $"A fails ({ex.Message}), B answers"; breaker.Failure(now); }
            }
            Console.WriteLine($"second {second,2}: {result}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Breaker.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
second  0: A fails (HTTP 503), B answers
second  1: A fails (HTTP 503), B answers
second  2: A fails (HTTP 503), B answers
second  3: A is skipped, B answers immediately
second  4: A is skipped, B answers immediately
second 35: A answers: Hello again
second 36: A answers: Hello again
```

**Read the output.** At seconds 3 and 4, nobody waits for the broken provider. At second 35 the pause is over, one test succeeds, and A is used again. This class is made for learning and handles one request at a time. For production use a tested library such as **Polly**.

### Step 4 – May the second provider see this?

> **Concept.** A fallback can silently send data to another company or another country. So filter the list of providers **before** the first attempt.

**Create:** `Privacy.cs`

```csharp
public static class Privacy
{
    private static string Ask(string text, bool isPrivate, params FakeProvider[] providers)
    {
        FakeProvider[] allowed = providers.Where(p => !isPrivate || p.IsLocal).ToArray();
        foreach (FakeProvider p in allowed)
        {
            try { return $"{p.Ask()} (from {p.Name})"; }
            catch (ProviderException) { }
        }
        return isPrivate ? "Not available now. We did not send your data to another provider." : "Not available now.";
    }

    public static Task RunAsync()
    {
        FakeProvider Local(string s) => new("Local", true, s);
        FakeProvider Hosted() => new("Hosted", false, "Hello");
        Console.WriteLine("public text, local works  : " + Ask("opening hours", false, Local("Hello"), Hosted()));
        Console.WriteLine("public text, local broken : " + Ask("opening hours", false, Local("503"), Hosted()));
        Console.WriteLine("private text, local broken: " + Ask("patient file", true, Local("503"), Hosted()));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Privacy.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
public text, local works  : Hello (from Local)
public text, local broken : Hello (from Hosted)
private text, local broken: Not available now. We did not send your data to another provider.
```

In the third case, "no answer" is the **correct** result. Availability is less important than privacy here.

### Step 5 – A bad answer is a failure too

> **Concept.** Some failures come without an error: the text is empty, or it is not one of the allowed labels. Check the answer, and use the next provider if it is not usable.

**Create:** `BadAnswer.cs`

```csharp
public static class BadAnswer
{
    private static readonly string[] Labels = ["Delivery", "Damage", "Payment"];

    public static Task RunAsync()
    {
        foreach (FakeProvider[] providers in new FakeProvider[][]
        {
            [new("Small", true, "Damage"), new("Large", false, "Damage")],
            [new("Small", true, ""), new("Large", false, "Damage")],
            [new("Small", true, "I think it is about a mug"), new("Large", false, "Maybe damage?")]
        })
        {
            string result = "NeedsReview";                              // the safe ending
            foreach (FakeProvider p in providers)
            {
                string answer = p.Ask();
                bool usable = Labels.Contains(answer);
                Console.WriteLine($"   {p.Name}: '{answer}' {(usable ? "usable" : "not usable")}");
                if (usable) { result = answer; break; }
            }
            Console.WriteLine($"=> {result}\n");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await BadAnswer.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
   Small: 'Damage' usable
=> Damage

   Small: '' not usable
   Large: 'Damage' usable
=> Damage

   Small: 'I think it is about a mug' not usable
   Large: 'Maybe damage?' not usable
=> NeedsReview
```

This also saves money: try a cheap model first, and use the expensive one only if the answer is not usable.

### Step 6 – With a real model

**Create:** `RealFallback.cs`

```csharp
using System.ClientModel;
using System.Diagnostics;
using Microsoft.Extensions.AI;
using OpenAI;

public static class RealFallback
{
    public static async Task RunAsync()
    {
        // An address where nobody answers plays the broken provider. Retries of the library are switched off.
        OpenAIClientOptions options = new() { Endpoint = new Uri("http://localhost:9/v1"), RetryPolicy = new System.ClientModel.Primitives.ClientRetryPolicy(0) };
        IChatClient broken = new OpenAIClient(new ApiKeyCredential("x"), options).GetChatClient("x").AsIChatClient();

        Stopwatch watch = Stopwatch.StartNew();
        foreach (var (name, client) in new[] { ("Primary", broken), (Ai.Provider, Ai.Chat) })
        {
            try
            {
                ChatResponse r = await client.GetResponseAsync("Name one kind of tea. Reply with the name only.", Ai.Options(maxTokens: 20));
                Console.WriteLine($"{name}: {r.Text.Trim()}");
                break;
            }
            catch (Exception ex) { Console.WriteLine($"{name}: failed after {watch.Elapsed.TotalSeconds:0.0} s ({ex.GetType().Name})"); }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await RealFallback.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Primary: failed after 4.4 s (ClientResultException)
Ollama: Green Tea
```

Both providers are an `IChatClient`, so the loop does not care who they are. Note the time that the failure cost. A circuit breaker saves this time for all following users.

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

if (only is "all" or "1") await WhichErrors.RunAsync();
if (only is "all" or "2") await Breaker.RunAsync();
if (only is "all" or "3") await Privacy.RunAsync();
if (only is "all" or "4") await BadAnswer.RunAsync();
if (only is "all" or "5") await RealFallback.RunAsync();
```

## 6. Expected Output

Parts 1 to 4 should match exactly.

| Decision | Rule |
|---|---|
| Error 400 | Stop, and correct the request |
| Errors 401, 403 | Switch, and raise an alarm |
| Errors 408, 429, 5xx | Switch (perhaps after a retry) |
| Many failures in a row | Skip the provider for a while |
| Private data | Only allowed providers |
| Unusable answer | Next provider, then a person |

## 7. Verification

1. Part 1: only `400` does not switch.
2. Part 2: A is called at seconds 0, 1, 2, 35 and 36.
3. Part 3: private text never reaches "Hosted".
4. **Try it.** In part 2, change the fourth step of the script to `503`. When is A tested the next time?
5. **Try it.** Add `(from ...)` to part 4, and count how often the large model is needed.
6. **Think.** How do you know that your fallback works? (Test it regularly. An untested generator does not start in an emergency.)

**Key takeaways**

- A fallback is a set of decisions, not only a second `try`.
- Skip a broken provider, and test it after a pause.
- Privacy comes before availability.

Next: [Lab 12 – Implementing AI Rate Limiting and Resilience](12-Implementing-AI-Rate-Limiting-And-Resilience.md)
