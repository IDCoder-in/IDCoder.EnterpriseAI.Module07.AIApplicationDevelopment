# Lab 10 – Implementing AI Response Validation

## 1. Context

A model reply can omit the order ID or invent a total. **Response validation** checks the reply before the API returns it to a customer. If validation fails, the API returns a safe fallback sentence built from known SQL Server order data.

This lab requires the reply to mention the live order id and total. Contoso Cafe order `ORD-1002` uses the same validator.

## 2. Goal

Create a .NET 10 Web API named `ValidatedSupportApi` that listens on `http://localhost:5409`.

When the API is running:

- `POST /api/support` for `ORD-1001` returns HTTP 200 and an `answer` that contains `ORD-1001` and `32.08`
- The same endpoint for Contoso Cafe `ORD-1002` returns an answer that contains `ORD-1002` and `12.50`
- A simulated invalid reply returns `validated` `false` and the fallback sentence
- An empty question returns HTTP 400
- Unknown order `ORD-9999` returns HTTP 404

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
mkdir C:\LearnPath\Module07\Lab10
cd C:\LearnPath\Module07\Lab10
dotnet new webapi -n ValidatedSupportApi -f net10.0 --use-controllers
cd ValidatedSupportApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ValidatedSupportApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace ValidatedSupportApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_10;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_10') IS NULL CREATE DATABASE [NorthwindApp07_10];", master);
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

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ValidatedSupportApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<OrderStore>().InitializeAsync();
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
namespace ValidatedSupportApi.Models;

public sealed record SupportRequest(string OrderId, string Question, bool SimulateInvalidReply);
```

Create `Controllers\SupportController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using ValidatedSupportApi.Models;
using ValidatedSupportApi.Services;

namespace ValidatedSupportApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SupportController(OrderStore store, IChatClient chatClient) : ControllerBase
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

        string answer;
        if (request.SimulateInvalidReply)
        {
            answer = "Your order is on the way.";
        }
        else
        {
            ChatResponse response = await chatClient.GetResponseAsync(
                $"Answer the customer. Order {order.OrderId} totals {order.Total:0.00}. Include both values. Question: {request.Question}",
                cancellationToken: cancellationToken);
            answer = response.Text ?? string.Empty;
        }

        string totalText = order.Total.ToString("0.00");
        bool validated = answer.Contains(order.OrderId, StringComparison.OrdinalIgnoreCase)
            && answer.Contains(totalText, StringComparison.OrdinalIgnoreCase);

        if (!validated)
        {
            answer = $"Order {order.OrderId} for {order.CustomerName} totals {totalText}.";
        }

        return Ok(new { orderId = order.OrderId, total = order.Total, validated, answer });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5409
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab10\ValidatedSupportApi
```

Create `support-1001.json`:

```json
{ "orderId": "ORD-1001", "question": "What is the total for ORD-1001?", "simulateInvalidReply": false }
```

Create `support-1002.json`:

```json
{ "orderId": "ORD-1002", "question": "What is the Contoso Cafe total for ORD-1002?", "simulateInvalidReply": false }
```

Create `invalid-reply.json`:

```json
{ "orderId": "ORD-1001", "question": "What is the total for ORD-1001?", "simulateInvalidReply": true }
```

Create `empty.json`:

```json
{ "orderId": "ORD-1001", "question": "  ", "simulateInvalidReply": false }
```

Create `unknown.json`:

```json
{ "orderId": "ORD-9999", "question": "What is the total?", "simulateInvalidReply": false }
```

```powershell
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@support-1001.json"
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@support-1002.json"
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@invalid-reply.json"
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5409/api/support -H "Content-Type: application/json" --data-binary "@unknown.json"
```

## 6. Expected Output

The `ORD-1001` answer must contain `ORD-1001` and `32.08`. The Contoso Cafe answer must contain `ORD-1002` and `12.50`. The simulated invalid reply must return `validated` `false` and the fallback sentence `Order ORD-1001 for Northwind Retail totals 32.08.` The empty question must return HTTP 400. Unknown order `ORD-9999` must return HTTP 404.

## 7. Verification

1. Confirm the `ORD-1001` answer contains `ORD-1001` and `32.08`.
2. Confirm the Contoso Cafe answer contains `ORD-1002` and `12.50`.
3. Confirm the simulated invalid reply uses the fallback sentence and `validated` `false`.
4. Confirm the empty question returns HTTP 400.
5. Confirm unknown order `ORD-9999` returns HTTP 404.
