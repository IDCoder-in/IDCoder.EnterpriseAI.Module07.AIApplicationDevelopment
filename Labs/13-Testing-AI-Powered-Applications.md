# Lab 13 – Testing AI-Powered Applications

## 1. Context

Live model calls are slow and can change wording. Application tests should replace `IChatClient` with a fake that returns a known reply. The test then checks routing, validation, and JSON, not the hosted model.

This lab tests a support service with a fake chat client.

## 2. Goal

Create a .NET 10 test project named `SupportApi.Tests`.

When the tests run, they must pass:

- A known order question returns an answer that contains `ORD-1001`
- An empty question is rejected

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. The tests do not call Groq, OpenAI, or Ollama.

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

public sealed class SupportService(IChatClient chatClient)
{
    public async Task<string> AnswerAsync(string question, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(question))
        {
            throw new ArgumentException("Question is required.", nameof(question));
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer about ORD-1001 total 32.08. Question: {question}",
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
    public Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, "Order ORD-1001 totals 32.08.")));
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await Task.CompletedTask;
        yield return new ChatResponseUpdate(ChatRole.Assistant, "Order ORD-1001 totals 32.08.");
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
    public async Task AnswerAsync_ReturnsOrderId()
    {
        SupportService service = new(new FakeChatClient());
        string answer = await service.AnswerAsync("What is the total for ORD-1001?");
        Assert.Contains("ORD-1001", answer);
        Assert.Contains("32.08", answer);
    }

    [Fact]
    public async Task AnswerAsync_RejectsEmptyQuestion()
    {
        SupportService service = new(new FakeChatClient());
        await Assert.ThrowsAsync<ArgumentException>(() => service.AnswerAsync(" "));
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

The test run must succeed with 2 passed tests.

## 7. Verification

1. Confirm `dotnet test` reports 2 passed tests.
2. Confirm the tests use `FakeChatClient`.
3. Change the fake reply so it omits `ORD-1001` and confirm the first test fails.
4. Restore the original fake reply.
