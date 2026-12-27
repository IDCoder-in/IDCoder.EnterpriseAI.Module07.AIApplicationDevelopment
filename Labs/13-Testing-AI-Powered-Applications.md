# Lab 13 – Testing AI-Powered Applications

## 1. Context

Live model calls are slow and can change wording. Application tests should replace `IChatClient` with a fake that returns a known reply. The test then checks routing, validation, and order lookup, not the hosted model.

This lab tests a support service with a fake chat client. The tests cover `ORD-1001`, Contoso Cafe order `ORD-1002`, an empty question, and unknown order `ORD-9999`.

## 2. Goal

Create a .NET 10 test project named `SupportApi.Tests`.

When the tests run, they must pass:

- A known `ORD-1001` question returns an answer that contains `ORD-1001` and `32.08`
- A Contoso Cafe `ORD-1002` question returns an answer that contains `ORD-1002` and `12.50`
- An empty question is rejected
- Unknown order `ORD-9999` is rejected
- A whitespace question is rejected

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. The tests do not call Groq, OpenAI, Ollama, SQL Server, or Redis.

## 4. Step-by-Step Practice

### Step 1 – Create the solution

```powershell
mkdir C:\LearnPath\Module07\Lab13
cd C:\LearnPath\Module07\Lab13
dotnet new sln -n SupportTests
dotnet new classlib -n SupportApi -f net10.0
dotnet new xunit -n SupportApi.Tests -f net10.0
dotnet sln add SupportApi SupportApi.Tests
dotnet add SupportApi package Microsoft.Extensions.AI --version 11.1.0
dotnet add SupportApi.Tests reference SupportApi
Remove-Item .\SupportApi\Class1.cs
Remove-Item .\SupportApi.Tests\UnitTest1.cs
```

### Step 2 – Create the support service

Create `SupportApi\SupportService.cs`:

```csharp
using Microsoft.Extensions.AI;

namespace SupportApi;

public sealed record OrderFact(string OrderId, string CustomerName, decimal Total);

public sealed class SupportService(IChatClient chatClient)
{
    private static readonly Dictionary<string, OrderFact> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", 32.08m),
        ["ORD-1002"] = new("ORD-1002", "Contoso Cafe", 12.50m)
    };

    public async Task<string> AnswerAsync(string orderId, string question, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(question))
        {
            throw new ArgumentException("Question is required.", nameof(question));
        }

        if (string.IsNullOrWhiteSpace(orderId) || !Orders.TryGetValue(orderId.Trim(), out OrderFact? order))
        {
            throw new KeyNotFoundException($"Order {orderId} was not found.");
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer about {order.OrderId} for {order.CustomerName} total {order.Total:0.00}. Question: {question}",
            cancellationToken: cancellationToken);
        return response.Text ?? string.Empty;
    }
}
```

### Step 3 – Create the fake client and tests

Create `SupportApi.Tests\FakeChatClient.cs`:

```csharp
using Microsoft.Extensions.AI;

namespace SupportApi.Tests;

public sealed class FakeChatClient : IChatClient
{
    public string Reply { get; set; } = "Order ORD-1001 totals 32.08.";

    public Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        string prompt = string.Join("\n", messages.Select(message => message.Text));
        string reply = prompt.Contains("ORD-1002", StringComparison.OrdinalIgnoreCase)
            ? "Order ORD-1002 for Contoso Cafe totals 12.50."
            : Reply;
        return Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, reply)));
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await Task.CompletedTask;
        yield return new ChatResponseUpdate(ChatRole.Assistant, Reply);
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;

    public void Dispose()
    {
    }
}
```

Create `SupportApi.Tests\SupportServiceTests.cs`:

```csharp
using SupportApi;

namespace SupportApi.Tests;

public class SupportServiceTests
{
    [Fact]
    public async Task AnswerAsync_ReturnsOrder1001Facts()
    {
        SupportService service = new(new FakeChatClient());
        string answer = await service.AnswerAsync("ORD-1001", "What is the total for ORD-1001?");
        Assert.Contains("ORD-1001", answer);
        Assert.Contains("32.08", answer);
    }

    [Fact]
    public async Task AnswerAsync_ReturnsContosoCafeOrderFacts()
    {
        SupportService service = new(new FakeChatClient());
        string answer = await service.AnswerAsync("ORD-1002", "What is the Contoso Cafe total?");
        Assert.Contains("ORD-1002", answer);
        Assert.Contains("12.50", answer);
    }

    [Fact]
    public async Task AnswerAsync_RejectsEmptyQuestion()
    {
        SupportService service = new(new FakeChatClient());
        await Assert.ThrowsAsync<ArgumentException>(() => service.AnswerAsync("ORD-1001", " "));
    }

    [Fact]
    public async Task AnswerAsync_RejectsWhitespaceQuestion()
    {
        SupportService service = new(new FakeChatClient());
        await Assert.ThrowsAsync<ArgumentException>(() => service.AnswerAsync("ORD-1001", "\t"));
    }

    [Fact]
    public async Task AnswerAsync_RejectsUnknownOrder()
    {
        SupportService service = new(new FakeChatClient());
        await Assert.ThrowsAsync<KeyNotFoundException>(() => service.AnswerAsync("ORD-9999", "What is the total?"));
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet test
```

## 6. Expected Output

The test run must succeed with 5 passed tests. The empty-question test and the unknown-order test must both pass.

## 7. Verification

1. Confirm `dotnet test` reports 5 passed tests.
2. Confirm the tests use `FakeChatClient`.
3. Confirm the empty question test passes.
4. Confirm the unknown order `ORD-9999` test passes.
5. Confirm the Contoso Cafe `ORD-1002` test passes.
