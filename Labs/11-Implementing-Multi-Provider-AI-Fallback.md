# Lab 11 – Implementing Multi-Provider AI Fallback

## 1. Context

If Groq is unavailable, Northwind Retail can try OpenAI, then Ollama. **Multi-provider fallback** walks that list until one call succeeds. Contoso Cafe questions use the same fallback path.

This lab implements the fallback in a support API and reads live order facts from SQL Server.

## 2. Goal

Create a .NET 10 Web API named `FallbackSupportApi` that listens on `http://localhost:5410`.

When the API is running:

- `POST /api/support` for `ORD-1001` returns HTTP 200, the provider that succeeded, and a non-empty answer
- The same endpoint for Contoso Cafe `ORD-1002` returns HTTP 200 and a non-empty answer
- A request that forces an invalid Groq key still returns an answer from the next provider
- An empty question returns HTTP 400
- Unknown order `ORD-9999` returns HTTP 404

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key or an OpenAI API key
- Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab is self-contained. Wait until SQL Server accepts connections on port `1433`. Keep Ollama running so fallback can reach the last provider.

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
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store and fallback service

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace FallbackSupportApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_11;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_11') IS NULL CREATE DATABASE [NorthwindApp07_11];", master);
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

Create `Services\FallbackChatService.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

namespace FallbackSupportApi.Services;

public sealed class FallbackChatService
{
    public async Task<(string Provider, string Reply, List<string> Attempted)> CompleteAsync(
        string prompt,
        bool forceInvalidGroq,
        CancellationToken cancellationToken)
    {
        List<string> attempted = [];
        foreach ((string name, IChatClient client) in CreateProviders(forceInvalidGroq))
        {
            attempted.Add(name);
            try
            {
                ChatResponse response = await client.GetResponseAsync(prompt, cancellationToken: cancellationToken);
                if (!string.IsNullOrWhiteSpace(response.Text))
                {
                    return (name, response.Text, attempted);
                }
            }
            catch (Exception)
            {
                // Try the next provider.
            }
        }

        throw new InvalidOperationException("All providers failed.");
    }

    private static List<(string Name, IChatClient Client)> CreateProviders(bool forceInvalidGroq)
    {
        List<(string Name, IChatClient Client)> providers = [];
        string groqKey = forceInvalidGroq
            ? "invalid"
            : Environment.GetEnvironmentVariable("GROQ_API_KEY") ?? string.Empty;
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
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<FallbackChatService>();

var app = builder.Build();
await app.Services.GetRequiredService<OrderStore>().InitializeAsync();
app.MapControllers();
app.Run();
```

Create `Models\SupportRequest.cs`:

```csharp
namespace FallbackSupportApi.Models;

public sealed record SupportRequest(string OrderId, string Question, bool ForceInvalidGroq);
```

Create `Controllers\SupportController.cs`:

```csharp
using FallbackSupportApi.Models;
using FallbackSupportApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace FallbackSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(OrderStore store, FallbackChatService chat) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(SupportRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        OrderFact? order = await store.FindAsync((request.OrderId ?? string.Empty).Trim());
        if (order is null)
        {
            return NotFound(new { message = $"Order {request.OrderId} was not found." });
        }

        (string provider, string reply, List<string> attempted) = await chat.CompleteAsync(
            $"Answer in one sentence about {order.OrderId} for {order.CustomerName} total {order.Total:0.00}. Question: {request.Question}",
            request.ForceInvalidGroq,
            cancellationToken);
        return Ok(new { orderId = order.OrderId, total = order.Total, provider, attempted, answer = reply });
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

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab11\FallbackSupportApi
```

Create `support-1001.json`:

```json
{ "orderId": "ORD-1001", "question": "What is the total for ORD-1001?", "forceInvalidGroq": false }
```

Create `support-1002.json`:

```json
{ "orderId": "ORD-1002", "question": "What is the Contoso Cafe total for ORD-1002?", "forceInvalidGroq": false }
```

Create `invalid-groq.json`:

```json
{ "orderId": "ORD-1001", "question": "What is the total for ORD-1001?", "forceInvalidGroq": true }
```

Create `empty.json`:

```json
{ "orderId": "ORD-1001", "question": "", "forceInvalidGroq": false }
```

Create `unknown.json`:

```json
{ "orderId": "ORD-9999", "question": "What is the total?", "forceInvalidGroq": false }
```

```powershell
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@support-1001.json"
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@support-1002.json"
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@invalid-groq.json"
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5410/api/support -H "Content-Type: application/json" --data-binary "@unknown.json"
```

## 6. Expected Output

The answers vary. Each successful response must include a provider name and a non-empty answer. The invalid Groq request must list `Groq` in `attempted` and then succeed with `OpenAI` or `Ollama`. The empty question must return HTTP 400. Unknown order `ORD-9999` must return HTTP 404.

## 7. Verification

1. Confirm the first successful provider returns a non-empty answer for `ORD-1001`.
2. Confirm Contoso Cafe order `ORD-1002` also returns a non-empty answer.
3. Confirm the invalid Groq key still returns an answer from the next provider.
4. Confirm the empty question returns HTTP 400.
5. Confirm unknown order `ORD-9999` returns HTTP 404.
