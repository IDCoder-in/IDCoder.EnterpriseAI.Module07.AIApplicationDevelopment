# Lab 02 – Implementing Prompt Templates

## 1. Context

Copying a long prompt into every controller creates drift. A **prompt template** stores the wording once and fills placeholders such as `{orderId}` and `{total}` from live SQL Server facts.

This lab keeps Northwind Retail templates in C# and uses them for a support answer and a warehouse pickup note.

## 2. Goal

Create a .NET 10 Web API named `PromptTemplateApi` that listens on `http://localhost:5401`.

When the API is running:

- `POST /api/templates/render` with template `support` for `ORD-1001` returns the filled template, total `32.08`, and a non-empty reply
- Template `warehouse` for Contoso Cafe order `ORD-1002` returns a filled template that contains `WH-NORTH`
- An empty question returns HTTP 400
- Unknown order `ORD-9999` returns HTTP 404
- Unknown template `invoice` returns HTTP 400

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
mkdir C:\LearnPath\Module07\Lab02
cd C:\LearnPath\Module07\Lab02
dotnet new webapi -n PromptTemplateApi -f net10.0 --use-controllers
cd PromptTemplateApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PromptTemplateApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the order store and templates

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace PromptTemplateApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_02;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_02') IS NULL CREATE DATABASE [NorthwindApp07_02];", master);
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

Create `Services\PromptTemplates.cs`:

```csharp
namespace PromptTemplateApi.Services;

public static class PromptTemplates
{
    public const string Support = """
        You are a Northwind Retail support agent.
        Order {orderId} belongs to {customerName}, status {status}, totals {total}, warehouse {warehouse}.
        Answer in one sentence: {question}
        """;

    public const string Warehouse = """
        You are a WH-NORTH warehouse clerk.
        Order {orderId} for {customerName} is {status} and totals {total}.
        Write one pickup sentence for: {question}
        """;

    public static string? Resolve(string name) => name.Trim().ToLowerInvariant() switch
    {
        "support" => Support,
        "warehouse" => Warehouse,
        _ => null
    };

    public static string Fill(string template, OrderFact order, string question) =>
        template
            .Replace("{orderId}", order.OrderId)
            .Replace("{customerName}", order.CustomerName)
            .Replace("{status}", order.Status)
            .Replace("{total}", order.Total.ToString("0.00"))
            .Replace("{warehouse}", order.Warehouse)
            .Replace("{question}", question);
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using PromptTemplateApi.Services;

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

### Step 4 – Create the template endpoint

Create `Models\TemplateRequest.cs`:

```csharp
namespace PromptTemplateApi.Models;

public sealed record TemplateRequest(string Template, string OrderId, string Question);
```

Create `Controllers\TemplatesController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using PromptTemplateApi.Models;
using PromptTemplateApi.Services;

namespace PromptTemplateApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class TemplatesController(OrderStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("render")]
    public async Task<IActionResult> Render(TemplateRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        string? template = PromptTemplates.Resolve(request.Template ?? string.Empty);
        if (template is null)
        {
            return BadRequest(new { message = "Template must be support or warehouse." });
        }

        OrderFact? order = await store.FindAsync((request.OrderId ?? string.Empty).Trim());
        if (order is null)
        {
            return NotFound(new { message = $"Order {request.OrderId} was not found." });
        }

        string filled = PromptTemplates.Fill(template, order, request.Question);
        ChatResponse response = await chatClient.GetResponseAsync(filled, cancellationToken: cancellationToken);
        return Ok(new
        {
            template = request.Template,
            orderId = order.OrderId,
            total = order.Total,
            filled,
            reply = response.Text
        });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5401
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab02\PromptTemplateApi
```

Create `support.json`:

```json
{ "template": "support", "orderId": "ORD-1001", "question": "What should the customer know about this order?" }
```

Create `warehouse.json`:

```json
{ "template": "warehouse", "orderId": "ORD-1002", "question": "Is Contoso Cafe ready for pickup at WH-NORTH?" }
```

Create `empty.json`:

```json
{ "template": "support", "orderId": "ORD-1001", "question": "" }
```

Create `unknown-order.json`:

```json
{ "template": "support", "orderId": "ORD-9999", "question": "What is the total?" }
```

Create `unknown-template.json`:

```json
{ "template": "invoice", "orderId": "ORD-1001", "question": "Draft the invoice." }
```

```powershell
curl.exe -i -X POST http://localhost:5401/api/templates/render -H "Content-Type: application/json" --data-binary "@support.json"
curl.exe -i -X POST http://localhost:5401/api/templates/render -H "Content-Type: application/json" --data-binary "@warehouse.json"
curl.exe -i -X POST http://localhost:5401/api/templates/render -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5401/api/templates/render -H "Content-Type: application/json" --data-binary "@unknown-order.json"
curl.exe -i -X POST http://localhost:5401/api/templates/render -H "Content-Type: application/json" --data-binary "@unknown-template.json"
```

## 6. Expected Output

The reply varies. The support response must include `ORD-1001`, `Northwind Retail`, and `32.08` in `filled`, plus a non-empty `reply`. The warehouse response must include `ORD-1002`, `Contoso Cafe`, and `WH-NORTH`. The empty question and unknown template must return HTTP 400. Unknown order `ORD-9999` must return HTTP 404.

## 7. Verification

1. Confirm the filled support template contains `ORD-1001`, `Northwind Retail`, and `32.08`.
2. Confirm the warehouse template fills Contoso Cafe order `ORD-1002`.
3. Confirm both replies are not empty.
4. Confirm the empty question and unknown template return HTTP 400.
5. Confirm unknown order `ORD-9999` returns HTTP 404.
