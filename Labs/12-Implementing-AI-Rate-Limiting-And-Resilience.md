# Lab 12 – Implementing AI Rate Limiting and Resilience

## 1. Context

**Rate limiting** means: allow only a certain number of requests in a certain time. For AI this is important, because each call costs money and time. One user, or one programming mistake in a loop, can use the budget of a whole month in one night.

> **Concept – the door of a club.** A doorman lets in 100 guests. When somebody leaves, the next one may enter. Without a doorman, the club is overcrowded, and nobody has a good evening. **Resilience** means that the club stays open, also on a busy night.

There are different doormen:

| Limiter | Rule | Good for |
|---|---|---|
| **Fixed window** | 5 per minute, then wait for the next minute | Simple limits |
| **Token bucket** | A bucket with 5 coins, one new coin per second | Short peaks are allowed |
| **Concurrency** | At most 2 **at the same time** | A slow local model |
| **Budget** | At most 1,000 AI tokens per user | Cost |

> **Careful, two meanings of "token".** A coin in a token bucket has nothing to do with the text tokens of a model.

## 2. Goal

- See each limiter work.
- Give each user a separate limit.
- Tell the user when to come back.
- Protect a slow model from too many parallel calls.
- Limit by AI tokens and not only by requests.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

Rate limiters come with .NET in the namespace `System.Threading.RateLimiting`.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab12
cd C:\LearnPath\Module07\Lab12
dotnet new console -n RateLimits -f net10.0
cd RateLimits
dotnet add package System.Threading.RateLimiting --version 10.0.1
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Without and with a fixed window

**Create:** `Window.cs`

```csharp
using System.Threading.RateLimiting;

public static class Window
{
    public static async Task RunAsync()
    {
        int cost = 0;
        for (int i = 0; i < 1000; i++) cost++;                     // a loop with a bug
        Console.WriteLine($"WITHOUT a limit: {cost} paid model calls\n");

        using FixedWindowRateLimiter limiter = new(new()
        {
            PermitLimit = 3,                                       // 3 requests ...
            Window = TimeSpan.FromSeconds(2),                      // ... every 2 seconds
            QueueLimit = 0                                         // do not wait, answer immediately
        });
        for (int i = 1; i <= 5; i++) Show(i, limiter);
        Console.WriteLine("(2 seconds later)");
        await Task.Delay(2200);
        Show(6, limiter);
    }

    private static void Show(int number, RateLimiter limiter)
    {
        using RateLimitLease lease = limiter.AttemptAcquire();
        Console.WriteLine($"request {number}: {(lease.IsAcquired ? "allowed" : "REJECTED (HTTP 429)")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Window.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT a limit: 1000 paid model calls

request 1: allowed
request 2: allowed
request 3: allowed
request 4: REJECTED (HTTP 429)
request 5: REJECTED (HTTP 429)
(2 seconds later)
request 6: allowed
```

A rejected request does not reach the model and costs nothing.

### Step 3 – Token bucket: allow a short peak

> **Concept.** Real users are not regular. They ask three questions quickly, and then read for a minute. A bucket collects coins while the user is reading, so that the next three questions are allowed.

**Create:** `Bucket.cs`

```csharp
using System.Threading.RateLimiting;

public static class Bucket
{
    public static async Task RunAsync()
    {
        using TokenBucketRateLimiter limiter = new(new()
        {
            TokenLimit = 3,                                         // size of the bucket
            TokensPerPeriod = 1,                                    // one new coin ...
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),          // ... per second
            QueueLimit = 0
        });
        async Task AskAsync(int count, string label)
        {
            int allowed = 0;
            for (int i = 0; i < count; i++) if (limiter.AttemptAcquire().IsAcquired) allowed++;
            Console.WriteLine($"{label}: {allowed} of {count} allowed");
            await Task.CompletedTask;
        }
        await AskAsync(5, "peak of 5 questions  ");
        await Task.Delay(1300);
        await AskAsync(5, "after about 1 second ");
        await Task.Delay(3500);
        await AskAsync(5, "after a longer break ");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Bucket.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
peak of 5 questions  : 3 of 5 allowed
after about 1 second : 1 of 5 allowed
after a longer break : 3 of 5 allowed
```

After one second there is one new coin. After a longer break the bucket is full again, but never more than full.

### Step 4 – A limit for each user

> **Concept – partition.** With one limit for everybody, one heavy user blocks all others. A **partitioned** limiter has a separate counter for each key, for example the user id.

**Create:** `PerUser.cs`

```csharp
using System.Threading.RateLimiting;

public static class PerUser
{
    public static Task RunAsync()
    {
        string[] requests = ["Bot", "Bot", "Bot", "Bot", "Asha", "Omar"];

        using FixedWindowRateLimiter shared = new(new() { PermitLimit = 3, Window = TimeSpan.FromMinutes(1), QueueLimit = 0 });
        Console.WriteLine("One limit for everybody:");
        foreach (string user in requests) Console.Write($"  {user}:{(shared.AttemptAcquire().IsAcquired ? "ok" : "REJECTED")}");

        using PartitionedRateLimiter<string> perUser = PartitionedRateLimiter.Create<string, string>(user =>
            RateLimitPartition.GetFixedWindowLimiter(user, _ => new() { PermitLimit = 3, Window = TimeSpan.FromMinutes(1), QueueLimit = 0 }));
        Console.WriteLine("\nOne limit per user:");
        foreach (string user in requests)
        {
            using RateLimitLease lease = perUser.AttemptAcquire(user);
            Console.Write($"  {user}:{(lease.IsAcquired ? "ok" : "REJECTED")}");
            if (!lease.IsAcquired && lease.TryGetMetadata(MetadataName.RetryAfter, out TimeSpan wait))
                Console.Write($" (come back in {Math.Ceiling(wait.TotalSeconds)} s)");
        }
        Console.WriteLine();
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await PerUser.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
One limit for everybody:
  Bot:ok  Bot:ok  Bot:ok  Bot:REJECTED  Asha:REJECTED  Omar:REJECTED
One limit per user:
  Bot:ok  Bot:ok  Bot:ok  Bot:REJECTED (come back in 60 s)  Asha:ok  Omar:ok
```

**What changed?** With the shared limit, Asha and Omar are punished for the bot. With one limit per user, only the bot is stopped. "Come back in ... s" is called **Retry-After**. A friendly client waits that long and does not try again immediately.

Use the id of the **signed-in** user as the key. A name that the client sends can be changed for every request.

### Step 5 – Not too many at the same time

> **Concept.** A local model on one computer cannot answer 50 questions at once. All of them would become slow and time out. A **concurrency limiter** lets a few run, puts a few in a **queue**, and rejects the rest immediately. A quick "no" is better than a slow error.

**Create:** `Parallel.cs`

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Threading.RateLimiting;

public static class Parallel
{
    public static async Task RunAsync()
    {
        using ConcurrencyLimiter limiter = new(new()
        {
            PermitLimit = 2,                                         // 2 run at the same time
            QueueLimit = 2,                                          // 2 may wait
            QueueProcessingOrder = QueueProcessingOrder.OldestFirst
        });
        Stopwatch watch = Stopwatch.StartNew();
        ConcurrentDictionary<int, string> results = new();

        async Task AskAsync(int number)
        {
            using RateLimitLease lease = await limiter.AcquireAsync();
            if (!lease.IsAcquired) { results[number] = "rejected immediately"; return; }
            await Task.Delay(1000);                                  // the "model" needs one second
            results[number] = $"answered after about {Math.Round(watch.Elapsed.TotalSeconds)} s";
        }

        await Task.WhenAll(Enumerable.Range(1, 6).Select(AskAsync));
        foreach (var (number, result) in results.OrderBy(r => r.Key)) Console.WriteLine($"request {number}: {result}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Parallel.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
request 1: answered after about 1 s
request 2: answered after about 1 s
request 3: answered after about 2 s
request 4: answered after about 2 s
request 5: rejected immediately
request 6: rejected immediately
```

Two run, two wait, two are rejected. A longer queue means fewer rejections, but longer waiting times.

### Step 6 – Limit by AI tokens

> **Concept.** One request can be a short question or a book of 100 pages. Both count as "one request", but the cost is very different. So also count **AI tokens** for each user. Check an estimate before the call, and correct it with the real usage after the call.

**Create:** `TokenBudget.cs`

```csharp
public static class TokenBudget
{
    private const int DailyLimit = 1000;
    private static readonly Dictionary<string, int> Used = [];

    private static string Ask(string user, string what, int estimated, int real)
    {
        int used = Used.GetValueOrDefault(user);
        if (used + estimated > DailyLimit)
            return $"{user}: {what} REJECTED, needs about {estimated}, only {DailyLimit - used} left today";
        Used[user] = used + real;                                     // the real usage reported by the provider
        return $"{user}: {what} ok, estimated {estimated}, really {real}, {DailyLimit - Used[user]} left";
    }

    public static Task RunAsync()
    {
        Console.WriteLine(Ask("Asha", "short question", 100, 80));
        Console.WriteLine(Ask("Asha", "long document ", 700, 760));
        Console.WriteLine(Ask("Asha", "long document ", 700, 0));
        Console.WriteLine(Ask("Asha", "short question", 100, 90));
        Console.WriteLine(Ask("Omar", "long document ", 700, 720));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await TokenBudget.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Asha: short question ok, estimated 100, really 80, 920 left
Asha: long document  ok, estimated 700, really 760, 160 left
Asha: long document  REJECTED, needs about 700, only 160 left today
Asha: short question ok, estimated 100, really 90, 70 left
Omar: long document  ok, estimated 700, really 720, 280 left
```

The second long document is too much, but a short question still works. That is fairer than blocking the user completely.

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

if (only is "all" or "1") await Window.RunAsync();
if (only is "all" or "2") await Bucket.RunAsync();
if (only is "all" or "3") await PerUser.RunAsync();
if (only is "all" or "4") await Parallel.RunAsync();
if (only is "all" or "5") await TokenBudget.RunAsync();
```

## 6. Expected Output

No model is called. Your output should match, except for small differences in time.

| Danger | Protection |
|---|---|
| Bug in a loop, attack | Fixed window or bucket |
| One user blocks the others | Partition per user |
| Slow model with many callers | Concurrency limiter with a short queue |
| Very long documents | AI token budget |

> **In ASP.NET Core** the same limiters are built in: `builder.Services.AddRateLimiter(...)` and `app.UseRateLimiter()`. The counters live in the memory of **one** server. If you run several servers, you need a shared counter, for example in Redis.

## 7. Verification

1. Part 1: requests 4 and 5 are rejected, and request 6 is allowed.
2. Part 3: Asha and Omar are allowed only with one limit per user.
3. Part 4: two, two, two.
4. **Try it.** Set `QueueLimit = 4` in part 4. How long does the last request wait?
5. **Try it.** Set `TokenLimit = 10` in part 2. How large is a possible peak now?
6. **Think.** Your provider allows 60 requests per minute for your **whole company**. Is a limit per user enough? (No. You also need one shared limit below 60.)

**Key takeaways**

- Limit requests, parallel calls **and** AI tokens.
- Count per user, and tell them when to come back.
- Reject quickly, instead of letting everybody wait.

Next: [Lab 13 – Testing AI-Powered Applications](13-Testing-AI-Powered-Applications.md)
