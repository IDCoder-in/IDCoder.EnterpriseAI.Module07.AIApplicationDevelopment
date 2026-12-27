# Lab 12 – Implementing AI Rate Limiting and Resilience

## 1. Context

A public support API can be flooded. **Rate limiting** caps how many AI calls one client can make. Resilience still matters after the request is accepted: the model call uses a timeout. Redis stores the per-client counter so the limit survives a process-local dictionary.

This lab allows 5 support requests per minute and rejects the next request with HTTP 429.

## 2. Goal

Create a .NET 10 Web API named `RateLimitedSupportApi` that listens on `http://localhost:5411`.

When the API is running:

- The first support request for `ORD-1001` returns HTTP 200
- A Contoso Cafe request for `ORD-1002` returns HTTP 200 while permits remain
- An empty question returns HTTP 400
- Unknown order `ORD-9999` returns HTTP 404
- After the limit is exceeded, a later request returns HTTP 429

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-redis
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-redis -p 6379:6379 redis:7
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab is self-contained. Wait until SQL Server accepts connections on port `1433`.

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
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package StackExchange.Redis --version 2.8.16
```

### Step 2 – Create the order store and Redis limiter

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace RateLimitedSupportApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_12;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_12') IS NULL CREATE DATABASE [NorthwindApp07_12];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Orders') IS NULL
            CREATE TABLE dbo.Orders (
                OrderId nvarchar(20) PRIMARY KEY,
                CustomerName nvarchar(80) NOT NULL,
                Status nvarchar(40) NOT NULL,
                Total decimal(10,2) NOT NULL,
                Warehouse nvarchar(20) NOT NULL);
            DELETE FROM dbo.Orders;
            INSERT INTO dbo.Orders (OrderId, CustomerName, Status, Total, Warehouse) VALUES
            ('ORD-1001', 'Northwind Retail', 'Completed', 32.08, 'WH-NORTH'),
            ('ORD-1002', 'Contoso Cafe', 'Processing', 12.50, 'WH-NORTH');
            """, sql);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<OrderFact?> FindAsync(string orderId)
    {
        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT OrderId, CustomerName, Status, Total, Warehouse FROM dbo.Orders WHERE OrderId = @id", sql);
        command.Parameters.AddWithValue("@id", orderId);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return null;
        }

        return new OrderFact(reader.GetString(0), reader.GetString(1), reader.GetString(2), reader.GetDecimal(3), reader.GetString(4));
    }

    private static async Task WaitForSqlAsync()
    {
        for (int attempt = 0; attempt < 30; attempt++)
        {
            try
            {
                await using SqlConnection connection = new(Master);
                await connection.OpenAsync();
                return;
            }
            catch (SqlException)
            {
                await Task.Delay(1000);
            }
        }

        throw new InvalidOperationException("SQL Server did not accept connections on localhost,1433.");
    }
}
```

Create `Services\RedisRateLimiter.cs`:

```csharp
using StackExchange.Redis;

namespace RateLimitedSupportApi.Services;

public sealed class RedisRateLimiter
{
    private const string Key = "learnpath:module07:lab12:support";
    private readonly IDatabase _redis = ConnectionMultiplexer.Connect("localhost:6379").GetDatabase();

    public async Task ResetAsync() => await _redis.KeyDeleteAsync(Key);

    public async Task<bool> TryAcquireAsync()
    {
        long count = await _redis.StringIncrementAsync(Key);
        if (count == 1)
        {
            await _redis.KeyExpireAsync(Key, TimeSpan.FromMinutes(1));
        }

        return count <= 5;
    }
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using RateLimitedSupportApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<RedisRateLimiter>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<OrderStore>().InitializeAsync();
await app.Services.GetRequiredService<RedisRateLimiter>().ResetAsync();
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

### Step 4 – Create the controller

Create `Models\SupportRequest.cs`:

```csharp
namespace RateLimitedSupportApi.Models;

public sealed record SupportRequest(string OrderId, string Question);
```

Create `Controllers\SupportController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using RateLimitedSupportApi.Models;
using RateLimitedSupportApi.Services;

namespace RateLimitedSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(OrderStore store, RedisRateLimiter limiter, IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        if (!await limiter.TryAcquireAsync())
        {
            return StatusCode(StatusCodes.Status429TooManyRequests, new { message = "Rate limit exceeded." });
        }

        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        OrderFact? order = await store.FindAsync((request.OrderId ?? string.Empty).Trim());
        if (order is null)
        {
            return NotFound(new { message = $"Order {request.OrderId} was not found." });
        }

        using CancellationTokenSource timeout = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
        timeout.CancelAfter(TimeSpan.FromSeconds(45));
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Answer briefly about {order.OrderId} total {order.Total:0.00}. Question: {request.Question}",
            cancellationToken: timeout.Token);
        return Ok(new { orderId = order.OrderId, total = order.Total, answer = response.Text });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5411
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab12\RateLimitedSupportApi
```

Create `support-1001.json`:

```json
{ "orderId": "ORD-1001", "question": "What is the total for ORD-1001?" }
```

Create `support-1002.json`:

```json
{ "orderId": "ORD-1002", "question": "What is the Contoso Cafe total for ORD-1002?" }
```

Create `empty.json`:

```json
{ "orderId": "ORD-1001", "question": "" }
```

Create `unknown.json`:

```json
{ "orderId": "ORD-9999", "question": "What is the total?" }
```

```powershell
curl.exe -i -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@support-1001.json"
curl.exe -i -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@support-1002.json"
curl.exe -i -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@unknown.json"
1..3 | ForEach-Object { curl.exe -s -o - -w " %{http_code}`n" -X POST http://localhost:5411/api/support -H "Content-Type: application/json" --data-binary "@support-1001.json" }
```

The first four named requests consume four permits. The loop then sends three more `ORD-1001` requests. The fifth accepted call can still return 200. The next call returns 429.

## 6. Expected Output

The first `ORD-1001` request returns HTTP 200, total `32.08`, and a non-empty answer. The Contoso Cafe request returns HTTP 200 and total `12.50`. The empty question returns HTTP 400. Unknown order `ORD-9999` returns HTTP 404. After five accepted calls in the window, a later call returns HTTP 429.

## 7. Verification

1. Confirm the first request returns 200 and a non-empty answer.
2. Confirm the Contoso Cafe request returns 200 and total `12.50`.
3. Confirm the empty question returns HTTP 400 and the unknown order returns HTTP 404.
4. Confirm a request after the limit returns 429.
5. Restart the API to reset the Redis counter.
