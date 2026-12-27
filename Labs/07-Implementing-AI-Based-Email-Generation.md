# Lab 07 – Implementing AI-Based Email Generation

## 1. Context

After an order is packed, Northwind Retail sends a customer email. **Email generation** asks the model to draft a subject and body from known order facts. Contoso Cafe needs a second draft for `ORD-1002`.

This lab loads live order facts from SQL Server and drafts both emails.

## 2. Goal

Create a .NET 10 Web API named `EmailDrafterApi` that listens on `http://localhost:5406`.

When the API is running:

- `ORD-1001` returns a non-empty subject and body
- Contoso Cafe order `ORD-1002` returns a non-empty subject and body
- An empty order id returns HTTP 400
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
mkdir C:\LearnPath\Module07\Lab07
cd C:\LearnPath\Module07\Lab07
dotnet new webapi -n EmailDrafterApi -f net10.0 --use-controllers
cd EmailDrafterApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\EmailDrafterApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace EmailDrafterApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_07;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_07') IS NULL CREATE DATABASE [NorthwindApp07_07];", master);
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
using EmailDrafterApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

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

### Step 4 – Create the email endpoint

Create `Models\EmailRequest.cs`:

```csharp
namespace EmailDrafterApi.Models;

public sealed record EmailRequest(string OrderId);
```

Create `Controllers\EmailController.cs`:

```csharp
using EmailDrafterApi.Models;
using EmailDrafterApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace EmailDrafterApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class EmailController(OrderStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(EmailRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.OrderId))
        {
            return BadRequest(new { message = "OrderId is required." });
        }

        OrderFact? order = await store.FindAsync(request.OrderId.Trim());
        if (order is null)
        {
            return NotFound(new { message = $"Order {request.OrderId} was not found." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            $"""
            Draft a customer email for {order.CustomerName}.
            Order {order.OrderId} is {order.Status}. Total {order.Total:0.00}. Warehouse {order.Warehouse}.
            Return two lines:
            Subject: ...
            Body: ...
            """,
            cancellationToken: cancellationToken);

        string text = response.Text ?? string.Empty;
        string subject = ReadLine(text, "Subject:") ?? $"Order {order.OrderId} update";
        string body = ReadLine(text, "Body:") ?? text;
        if (string.IsNullOrWhiteSpace(body))
        {
            body = $"Order {order.OrderId} for {order.CustomerName} totals {order.Total:0.00}.";
        }

        return Ok(new
        {
            orderId = order.OrderId,
            customerName = order.CustomerName,
            total = order.Total,
            subject,
            body
        });
    }

    private static string? ReadLine(string text, string prefix)
    {
        foreach (string line in text.Split('\n'))
        {
            string trimmed = line.Trim();
            if (trimmed.StartsWith(prefix, StringComparison.OrdinalIgnoreCase))
            {
                return trimmed[prefix.Length..].Trim();
            }
        }

        return null;
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5406
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab07\EmailDrafterApi
```

Create `order-1001.json`:

```json
{ "orderId": "ORD-1001" }
```

Create `order-1002.json`:

```json
{ "orderId": "ORD-1002" }
```

Create `empty.json`:

```json
{ "orderId": "" }
```

Create `unknown.json`:

```json
{ "orderId": "ORD-9999" }
```

```powershell
curl.exe -i -X POST http://localhost:5406/api/email -H "Content-Type: application/json" --data-binary "@order-1001.json"
curl.exe -i -X POST http://localhost:5406/api/email -H "Content-Type: application/json" --data-binary "@order-1002.json"
curl.exe -i -X POST http://localhost:5406/api/email -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5406/api/email -H "Content-Type: application/json" --data-binary "@unknown.json"
```

## 6. Expected Output

The wording varies. The `ORD-1001` response must include total `32.08` and a non-empty `subject` and `body`. The Contoso Cafe `ORD-1002` response must include total `12.50` and a non-empty `subject` and `body`. The empty order id must return HTTP 400. Unknown order `ORD-9999` must return HTTP 404.

## 7. Verification

1. Confirm the `ORD-1001` subject and body are not empty.
2. Confirm the Contoso Cafe `ORD-1002` draft is not empty.
3. Confirm the empty order id returns HTTP 400.
4. Confirm unknown order `ORD-9999` returns HTTP 404.
5. Confirm a hosted key is not stored in source files.
