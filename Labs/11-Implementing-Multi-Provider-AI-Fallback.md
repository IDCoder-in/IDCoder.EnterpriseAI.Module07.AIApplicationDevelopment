# Lab 11 – Implementing Multi-Provider AI Fallback

## 1. Context

If Groq is unavailable, Northwind Retail can try OpenAI, then Ollama. **Multi-provider fallback** walks that list until one call succeeds.

This lab implements the fallback in a support API.

## 2. Goal

Create a .NET 10 Web API named `FallbackSupportApi`.

When the API is running, `POST /api/support` must return HTTP 200, the provider that succeeded, and a non-empty answer.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key or an OpenAI API key
- Ollama with `llama3.2:1b`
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
mkdir C:\LearnPath\Module07\Lab11
cd C:\LearnPath\Module07\Lab11
dotnet new webapi -n FallbackSupportApi -f net10.0 --use-controllers
cd FallbackSupportApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\FallbackSupportApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the fallback service

Create `Services\FallbackChatService.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

namespace FallbackSupportApi.Services;

public sealed class FallbackChatService
{
    public async Task<(string Provider, string Reply)> CompleteAsync(string prompt, CancellationToken cancellationToken)
    {
        foreach ((string name, IChatClient client) in CreateProviders())
        {
            try
            {
                ChatResponse response = await client.GetResponseAsync(prompt, cancellationToken: cancellationToken);
                if (!string.IsNullOrWhiteSpace(response.Text))
                {
                    return (name, response.Text);
                }
            }
            catch (Exception)
            {
                // Try the next provider.
            }
        }

        throw new InvalidOperationException("All providers failed.");
    }

    private static List<(string Name, IChatClient Client)> CreateProviders()
    {
        List<(string Name, IChatClient Client)> providers = [];
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
        {
            providers.Add(("Groq", new ChatClient(
                model: "openai/gpt-oss-20b",
                credential: new ApiKeyCredential(groqKey),
                options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") }).AsIChatClient()));
        }

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
        {
            providers.Add(("OpenAI", new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient()));
        }

        providers.Add(("Ollama", new ChatClient(
            model: "llama3.2:1b",
            credential: new ApiKeyCredential("ollama"),
            options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") }).AsIChatClient()));
        return providers;
    }
}
```

### Step 3 – Register the service and controller

Replace `Program.cs`:

```csharp
using FallbackSupportApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<FallbackChatService>();

var app = builder.Build();
app.MapControllers();
app.Run();
```

Create `Models\SupportRequest.cs`:

```csharp
namespace FallbackSupportApi.Models;

public sealed record SupportRequest(string Question);
```

Create `Controllers\SupportController.cs`:

```csharp
using FallbackSupportApi.Models;
using FallbackSupportApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace FallbackSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(FallbackChatService chat) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        (string provider, string reply) = await chat.CompleteAsync(
            $"Answer in one sentence about ORD-1001 total 32.08. Question: {request.Question}",
            cancellationToken);
        return Ok(new { provider, answer = reply });
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5410
```

Create `support.json`:

```json
{ "question": "What is the total for ORD-1001?" }
```

```powershell
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@support.json"
```

## 6. Expected Output

The answer varies. The response must include a provider name and a non-empty answer.

## 7. Verification

1. Confirm the first successful provider returns a non-empty answer.
2. Set `GROQ_API_KEY` to `invalid`, keep Ollama running, and confirm fallback still returns an answer.
3. Restore the valid Groq key.
4. Confirm Ollama is last in the provider list.
