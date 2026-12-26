# Lab 12 – Implementing AI Rate Limiting and Resilience

## 1. Context

A public support API can be flooded. **Rate limiting** caps how many AI calls one client can make. Resilience still matters after the request is accepted: the model call uses a timeout.

This lab allows 5 support requests per minute and rejects the next request with HTTP 429.

## 2. Goal

Create a .NET 10 Web API named `RateLimitedSupportApi`.

When the API is running:

- The first support request returns HTTP 200
- After the limit is exceeded, a later request returns HTTP 429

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
mkdir C:\LearnPath\Module07\Lab12
cd C:\LearnPath\Module07\Lab12
dotnet new webapi -n RateLimitedSupportApi -f net10.0 --use-controllers
cd RateLimitedSupportApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\RateLimitedSupportApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Add rate limiting

Replace `Program.cs`:

```csharp
using System.ClientModel;
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("support", limiter =>
    {
        limiter.PermitLimit = 5;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueLimit = 0;
    });
});
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
app.UseRateLimiter();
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
namespace RateLimitedSupportApi.Models;

public sealed record SupportRequest(string Question);
```

Create `Controllers\SupportController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.RateLimiting;
using Microsoft.Extensions.AI;
using RateLimitedSupportApi.Models;

namespace RateLimitedSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
[EnableRateLimiting("support")]
public class SupportController(IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        using CancellationTokenSource timeout = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
        timeout.CancelAfter(TimeSpan.FromSeconds(45));
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer briefly about ORD-1001 total 32.08. Question: {request.Question}",
            cancellationToken: timeout.Token);
        return Ok(new { answer = response.Text });
    }
}
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5411
```

Create `support.json`:

```json
{ "question": "What is the total for ORD-1001?" }
```

```powershell
1..6 | ForEach-Object { curl.exe -s -o - -w " %{http_code}`n" -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@support.json" }
```

## 6. Expected Output

The first accepted requests return HTTP 200. After five accepted calls in the window, a later call returns HTTP 429.

## 7. Verification

1. Confirm the first request returns 200 and a non-empty answer.
2. Confirm a request after the limit returns 429.
3. Confirm the controller uses a timeout.
4. Restart the API to reset the in-memory limiter.
