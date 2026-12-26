# Lab 03 – Implementing Conversation and Context Management

## 1. Context

Support conversations need both chat history and business context. History remembers what the customer already said. Context injects facts such as `ORD-1001` and total `32.08` so the model does not invent them.

This lab stores conversation turns and always adds the current order facts as a system message.

## 2. Goal

Create a .NET 10 Web API named `SupportConversationApi`.

When the API is running:

- Two turns in conversation `S-100` both return non-empty replies
- `GET /api/conversations/S-100` returns the stored turns
- The system context includes `ORD-1001`

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module07\Lab03
cd C:\LearnPath\Module07\Lab03
dotnet new webapi -n SupportConversationApi -f net10.0 --use-controllers
cd SupportConversationApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\SupportConversationApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the store and register services

Create `Services\ConversationStore.cs`:

```csharp
using System.Collections.Concurrent;
using Microsoft.Extensions.AI;

namespace SupportConversationApi.Services;

public sealed class ConversationStore
{
    private readonly ConcurrentDictionary<string, List<ChatMessage>> _items = new(StringComparer.OrdinalIgnoreCase);

    public List<ChatMessage> GetOrCreate(string id) =>
        _items.GetOrAdd(id, _ =>
        [
            new ChatMessage(ChatRole.System, "Northwind Retail context: ORD-1001, customer Northwind Retail, status Completed, total 32.08.")
        ]);
}
```

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using SupportConversationApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<ConversationStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
app.MapControllers();
app.Run();

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 3 – Create the controller

Create `Models\MessageRequest.cs`:

```csharp
namespace SupportConversationApi.Models;

public sealed record MessageRequest(string Text);
```

Create `Controllers\ConversationsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using SupportConversationApi.Models;
using SupportConversationApi.Services;

namespace SupportConversationApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ConversationsController(ConversationStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("{conversationId}/messages")]
    public async Task<IActionResult> Post(string conversationId, MessageRequest request, CancellationToken cancellationToken)
    {
        List<ChatMessage> history = store.GetOrCreate(conversationId);
        history.Add(new ChatMessage(ChatRole.User, request.Text));
        ChatResponse response = await chatClient.GetResponseAsync(history, cancellationToken: cancellationToken);
        history.Add(new ChatMessage(ChatRole.Assistant, response.Text ?? string.Empty));
        return Ok(new { conversationId, reply = response.Text, messageCount = history.Count });
    }

    [HttpGet("{conversationId}")]
    public IActionResult Get(string conversationId)
    {
        List<ChatMessage> history = store.GetOrCreate(conversationId);
        return Ok(history.Select(message => new { role = message.Role.Value, text = message.Text }));
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5402
```

Create `turn1.json`:

```json
{ "text": "Can you check my order?" }
```

Create `turn2.json`:

```json
{ "text": "What is the total?" }
```

```powershell
curl.exe -s -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@turn1.json"
curl.exe -s -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@turn2.json"
curl.exe -s http://localhost:5402/api/conversations/S-100
```

## 6. Expected Output

Both replies are non-empty. The GET body includes the system context with `ORD-1001` and the later user turns. After two turns, `messageCount` must be `5`.

## 7. Verification

1. Confirm both replies are not empty.
2. Confirm the stored history includes `ORD-1001`.
3. Confirm the second user question is stored.
4. Restart the API and confirm the in-memory conversation is cleared.
