# Lab 10 – Implementing AI Response Validation

## 1. Context

A model reply can omit the order ID or invent a total. **Response validation** checks the reply before the API returns it to a customer.

This lab requires the reply to mention `ORD-1001` and `32.08`. If validation fails, the API returns a safe fallback sentence built from known order data.

## 2. Goal

Create a .NET 10 Web API named `ValidatedSupportApi`.

When the API is running, `POST /api/support` must return HTTP 200 and an `answer` that contains `ORD-1001` and `32.08`. The JSON must also include `validated`.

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
mkdir C:\LearnPath\Module07\Lab10
cd C:\LearnPath\Module07\Lab10
dotnet new webapi -n ValidatedSupportApi -f net10.0 --use-controllers
cd ValidatedSupportApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ValidatedSupportApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Register IChatClient

Replace `Program.cs` with the same Groq, OpenAI, then Ollama registration used in earlier labs:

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

### Step 3 – Create the controller

Create `Models\SupportRequest.cs`:

```csharp
namespace ValidatedSupportApi.Models;

public sealed record SupportRequest(string Question);
```

Create `Controllers\SupportController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using ValidatedSupportApi.Models;

namespace ValidatedSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer the customer. Order ORD-1001 totals 32.08. Include both values. Question: {request.Question}",
            cancellationToken: cancellationToken);

        string answer = response.Text ?? string.Empty;
        bool validated = answer.Contains("ORD-1001", StringComparison.OrdinalIgnoreCase)
            && answer.Contains("32.08", StringComparison.OrdinalIgnoreCase);

        if (!validated)
        {
            answer = "Order ORD-1001 for Northwind Retail totals 32.08.";
        }

        return Ok(new { orderId = "ORD-1001", validated, answer });
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5409
```

Create `support.json`:

```json
{ "question": "What is the total for ORD-1001?" }
```

```powershell
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@support.json"
```

## 6. Expected Output

The response must include `ORD-1001` and `32.08` in `answer`. `validated` is `true` when the model reply already contained both values, otherwise the API returns the fallback sentence.

## 7. Verification

1. Confirm the answer contains `ORD-1001` and `32.08`.
2. Confirm the JSON includes `validated`.
3. Temporarily change the fallback text and confirm you can see the validation path.
4. Restore the original fallback.
