# Lab 04 – Implementing AI-Based Text Classification

## 1. Context

Support tickets arrive as free text. **Classification** assigns a label such as `OrderStatus`, `Product`, or `Other` so the ticket can be routed. Contoso Cafe asks about `ORD-1001`. Fabrikam Foods asks about `SKU-MUG`.

This lab loads tickets from SQL Server, asks the model to classify the text, and normalizes any invented label back to the allowed set.

## 2. Goal

Create a .NET 10 Web API named `TicketClassifierApi` that listens on `http://localhost:5403`.

When the API is running:

- Contoso Cafe ticket `TCK-1001` is classified as `OrderStatus`
- Fabrikam Foods ticket `TCK-1002` is classified as `Product` or another allowed label
- A simulated invented label `ShippingDelay` is normalized to an allowed value
- An empty ticket id returns HTTP 400
- Unknown ticket `TCK-9999` returns HTTP 404

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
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

This lab is self-contained. Wait until SQL Server accepts connections on port `1433`.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module07\Lab04
cd C:\LearnPath\Module07\Lab04
dotnet new webapi -n TicketClassifierApi -f net10.0 --use-controllers
cd TicketClassifierApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\TicketClassifierApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the ticket store

Create `Services\TicketStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace TicketClassifierApi.Services;

public sealed record TicketFact(string TicketId, string CustomerName, string Body);

public sealed class TicketStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_04;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_04') IS NULL CREATE DATABASE [NorthwindApp07_04];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Tickets') IS NULL
            CREATE TABLE dbo.Tickets (
                TicketId nvarchar(20) PRIMARY KEY,
                CustomerName nvarchar(80) NOT NULL,
                Body nvarchar(400) NOT NULL);
            DELETE FROM dbo.Tickets;
            INSERT INTO dbo.Tickets (TicketId, CustomerName, Body) VALUES
            ('TCK-1001', 'Contoso Cafe', 'Where is order ORD-1001 and what is the total?'),
            ('TCK-1002', 'Fabrikam Foods', 'Do you sell SKU-MUG and what is the mug price?');
            """, sql);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<TicketFact?> FindAsync(string ticketId)
    {
        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT TicketId, CustomerName, Body FROM dbo.Tickets WHERE TicketId = @id", sql);
        command.Parameters.AddWithValue("@id", ticketId);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return null;
        }

        return new TicketFact(reader.GetString(0), reader.GetString(1), reader.GetString(2));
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

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using TicketClassifierApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<TicketStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<TicketStore>().InitializeAsync();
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

### Step 4 – Create the classifier endpoint

Create `Models\ClassifyRequest.cs`:

```csharp
namespace TicketClassifierApi.Models;

public sealed record ClassifyRequest(string TicketId, bool SimulateInventedLabel);
```

Create `Controllers\TicketsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using TicketClassifierApi.Models;
using TicketClassifierApi.Services;

namespace TicketClassifierApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class TicketsController(TicketStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("classify")]
    public async Task<IActionResult> Classify(ClassifyRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.TicketId))
        {
            return BadRequest(new { message = "TicketId is required." });
        }

        TicketFact? ticket = await store.FindAsync(request.TicketId.Trim());
        if (ticket is null)
        {
            return NotFound(new { message = $"Ticket {request.TicketId} was not found." });
        }

        string rawLabel;
        if (request.SimulateInventedLabel)
        {
            rawLabel = "ShippingDelay";
        }
        else
        {
            ChatResponse response = await chatClient.GetResponseAsync(
                $"""
                Classify the ticket as exactly one of: OrderStatus, Product, Other.
                Reply with the label only.
                Ticket: {ticket.Body}
                """,
                cancellationToken: cancellationToken);
            rawLabel = response.Text ?? string.Empty;
        }

        string label = Normalize(rawLabel, ticket.Body);
        return Ok(new
        {
            ticketId = ticket.TicketId,
            customerName = ticket.CustomerName,
            body = ticket.Body,
            rawLabel,
            label
        });
    }

    private static string Normalize(string? text, string ticketBody)
    {
        string value = (text ?? string.Empty).Trim();
        if (value.Equals("OrderStatus", StringComparison.OrdinalIgnoreCase) ||
            value.Equals("Product", StringComparison.OrdinalIgnoreCase) ||
            value.Equals("Other", StringComparison.OrdinalIgnoreCase))
        {
            return value.Equals("OrderStatus", StringComparison.OrdinalIgnoreCase) ? "OrderStatus"
                : value.Equals("Product", StringComparison.OrdinalIgnoreCase) ? "Product"
                : "Other";
        }

        if (ticketBody.Contains("ORD-", StringComparison.OrdinalIgnoreCase) ||
            ticketBody.Contains("order", StringComparison.OrdinalIgnoreCase))
        {
            return "OrderStatus";
        }

        if (ticketBody.Contains("SKU-", StringComparison.OrdinalIgnoreCase) ||
            ticketBody.Contains("sell", StringComparison.OrdinalIgnoreCase))
        {
            return "Product";
        }

        return "Other";
    }
}
```

The application asks for a strict label, then normalizes the reply so a small model cannot invent a fourth category. `simulateInventedLabel` feeds the invented value `ShippingDelay` through the same normalizer.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5403
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab04\TicketClassifierApi
```

Create `contoso.json`:

```json
{ "ticketId": "TCK-1001", "simulateInventedLabel": false }
```

Create `fabrikam.json`:

```json
{ "ticketId": "TCK-1002", "simulateInventedLabel": false }
```

Create `invented.json`:

```json
{ "ticketId": "TCK-1001", "simulateInventedLabel": true }
```

Create `empty.json`:

```json
{ "ticketId": "  ", "simulateInventedLabel": false }
```

Create `unknown.json`:

```json
{ "ticketId": "TCK-9999", "simulateInventedLabel": false }
```

```powershell
curl.exe -i -X POST http://localhost:5403/api/tickets/classify -H "Content-Type: application/json" --data-binary "@contoso.json"
curl.exe -i -X POST http://localhost:5403/api/tickets/classify -H "Content-Type: application/json" --data-binary "@fabrikam.json"
curl.exe -i -X POST http://localhost:5403/api/tickets/classify -H "Content-Type: application/json" --data-binary "@invented.json"
curl.exe -i -X POST http://localhost:5403/api/tickets/classify -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5403/api/tickets/classify -H "Content-Type: application/json" --data-binary "@unknown.json"
```

## 6. Expected Output

The Contoso Cafe ticket must return HTTP 200 and label `OrderStatus`. The Fabrikam Foods ticket must return HTTP 200 and a label from `OrderStatus`, `Product`, or `Other`. The invented-label request must return `rawLabel` `ShippingDelay` and normalized label `OrderStatus` because the ticket body still names `ORD-1001`. The empty ticket id must return HTTP 400. Unknown ticket `TCK-9999` must return HTTP 404.

## 7. Verification

1. Confirm `TCK-1001` is classified as `OrderStatus`.
2. Confirm `TCK-1002` prints an allowed label.
3. Confirm invented label `ShippingDelay` is normalized to an allowed value.
4. Confirm the empty ticket id returns HTTP 400.
5. Confirm unknown ticket `TCK-9999` returns HTTP 404.
