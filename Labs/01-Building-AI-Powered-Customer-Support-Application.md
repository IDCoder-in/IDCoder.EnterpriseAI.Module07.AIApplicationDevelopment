# Lab 01 – Building an AI-Powered Customer Support Application

## 1. Context

Northwind Retail customers ask about orders such as `ORD-1001`. A support API can look up the order, send the facts to a model, and return a short answer.

This lab builds that first support application. The controller owns the business data. `IChatClient` owns the model call. Groq, OpenAI, or Ollama can supply the model.

## 2. Goal

Create a .NET 10 Web API named `SupportApi`.

When the API is running, `POST /api/support` with a question about `ORD-1001` must return HTTP 200, order total `32.08`, and a non-empty answer.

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
mkdir C:\LearnPath\Module07\Lab01
cd C:\LearnPath\Module07\Lab01
dotnet new webapi -n SupportApi -f net10.0 --use-controllers
cd SupportApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\SupportApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Register IChatClient

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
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

### Step 3 – Create the support endpoint

Create `Models\SupportRequest.cs`:

```csharp
namespace SupportApi.Models;

public sealed record SupportRequest(string Question);
```

Create `Controllers\SupportController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using SupportApi.Models;

namespace SupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        string prompt = $"""
            You are a Northwind Retail support agent.
            Order ORD-1001 belongs to Northwind Retail, status Completed, total 32.08.
            Answer the customer in two sentences.
            Question: {request.Question}
            """;

        ChatResponse response = await chatClient.GetResponseAsync(prompt, cancellationToken: cancellationToken);
        return Ok(new
        {
            orderId = "ORD-1001",
            total = 32.08m,
            answer = response.Text
        });
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5400
```

Create `support.json`:

```json
{ "question": "What is the status and total of my order ORD-1001?" }
```

```powershell
curl.exe -i -X POST http://localhost:5400/api/support -H "Content-Type: application/json" --data-binary "@support.json"
```

## 6. Expected Output

The answer text varies. The response must look similar to:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","total":32.08,"answer":"ORD-1001 is Completed and totals 32.08."}
```

## 7. Verification

1. Confirm the support response returns 200, total `32.08`, and a non-empty answer.
2. Send an empty question and confirm HTTP 400.
3. Confirm the prompt includes the known order facts.
4. Confirm a hosted key is not stored in source files.
