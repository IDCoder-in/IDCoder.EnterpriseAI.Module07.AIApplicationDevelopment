# Lab 09 – Implementing AI-Based Business Data Analysis

## 1. Context

A manager may ask a question about a small sales table. The application should compute the facts in C# first, then ask the model to explain those facts. The model must not invent totals. Northwind Retail sold `SKU-TEA` at `12.50` and `SKU-MUG` at `7.08`. Fabrikam Foods bought only the mug.

This lab loads order lines from SQL Server, computes SKU totals, and asks the model to explain two manager questions.

## 2. Goal

Create a .NET 10 Web API named `SalesAnalyzerApi` that listens on `http://localhost:5408`.

When the API is running:

- Analysis of `SKU-TEA` prints unit price `12.50` and a non-empty explanation
- Analysis of `SKU-MUG` prints unit price `7.08` and a non-empty explanation
- An empty question returns HTTP 400
- Unknown SKU `SKU-UNKNOWN` returns HTTP 404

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
mkdir C:\LearnPath\Module07\Lab09
cd C:\LearnPath\Module07\Lab09
dotnet new webapi -n SalesAnalyzerApi -f net10.0 --use-controllers
cd SalesAnalyzerApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\SalesAnalyzerApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the sales store

Create `Services\SalesStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace SalesAnalyzerApi.Services;

public sealed record SalesLine(string OrderId, string CustomerName, string Sku, int Quantity, decimal Price);

public sealed class SalesStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_09;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_09') IS NULL CREATE DATABASE [NorthwindApp07_09];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.SalesLines') IS NULL
            CREATE TABLE dbo.SalesLines (
                LineId int IDENTITY PRIMARY KEY,
                OrderId nvarchar(20) NOT NULL,
                CustomerName nvarchar(80) NOT NULL,
                Sku nvarchar(20) NOT NULL,
                Quantity int NOT NULL,
                Price decimal(10,2) NOT NULL);
            DELETE FROM dbo.SalesLines;
            INSERT INTO dbo.SalesLines (OrderId, CustomerName, Sku, Quantity, Price) VALUES
            ('ORD-1001', 'Northwind Retail', 'SKU-TEA', 1, 12.50),
            ('ORD-1001', 'Northwind Retail', 'SKU-MUG', 1, 7.08),
            ('ORD-1003', 'Fabrikam Foods', 'SKU-MUG', 1, 7.08);
            """, sql);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<List<SalesLine>> ReadSkuAsync(string sku)
    {
        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT OrderId, CustomerName, Sku, Quantity, Price FROM dbo.SalesLines WHERE Sku = @sku", sql);
        command.Parameters.AddWithValue("@sku", sku);
        List<SalesLine> lines = [];
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            lines.Add(new SalesLine(reader.GetString(0), reader.GetString(1), reader.GetString(2), reader.GetInt32(3), reader.GetDecimal(4)));
        }

        return lines;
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
using SalesAnalyzerApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<SalesStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<SalesStore>().InitializeAsync();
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

### Step 4 – Create the analysis endpoint

Create `Models\AnalyzeRequest.cs`:

```csharp
namespace SalesAnalyzerApi.Models;

public sealed record AnalyzeRequest(string Sku, string Question);
```

Create `Controllers\SalesController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using SalesAnalyzerApi.Models;
using SalesAnalyzerApi.Services;

namespace SalesAnalyzerApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SalesController(SalesStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("analyze")]
    public async Task<IActionResult> Analyze(AnalyzeRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        if (string.IsNullOrWhiteSpace(request.Sku))
        {
            return BadRequest(new { message = "Sku is required." });
        }

        List<SalesLine> lines = await store.ReadSkuAsync(request.Sku.Trim());
        if (lines.Count == 0)
        {
            return NotFound(new { message = $"SKU {request.Sku} was not found." });
        }

        decimal unitPrice = lines[0].Price;
        decimal computedTotal = lines.Sum(line => line.Quantity * line.Price);
        string customers = string.Join(", ", lines.Select(line => line.CustomerName).Distinct());
        ChatResponse response = await chatClient.GetResponseAsync(
            $"Explain these computed Northwind Retail totals in one sentence. {request.Sku} unit price {unitPrice:0.00}. Line total {computedTotal:0.00}. Customers: {customers}. Question: {request.Question}. Do not invent other numbers.",
            cancellationToken: cancellationToken);

        return Ok(new
        {
            sku = request.Sku,
            unitPrice,
            computedTotal,
            lineCount = lines.Count,
            explanation = response.Text
        });
    }
}
```

The totals are calculated in C# from SQL Server rows. The model only explains the computed number.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5408
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab09\SalesAnalyzerApi
```

Create `tea.json`:

```json
{ "sku": "SKU-TEA", "question": "How much tea revenue did Northwind Retail record?" }
```

Create `mug.json`:

```json
{ "sku": "SKU-MUG", "question": "How much mug revenue came from Northwind Retail and Fabrikam Foods?" }
```

Create `empty.json`:

```json
{ "sku": "SKU-TEA", "question": "" }
```

Create `unknown.json`:

```json
{ "sku": "SKU-UNKNOWN", "question": "What is the total?" }
```

```powershell
curl.exe -i -X POST http://localhost:5408/api/sales/analyze -H "Content-Type: application/json" --data-binary "@tea.json"
curl.exe -i -X POST http://localhost:5408/api/sales/analyze -H "Content-Type: application/json" --data-binary "@mug.json"
curl.exe -i -X POST http://localhost:5408/api/sales/analyze -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5408/api/sales/analyze -H "Content-Type: application/json" --data-binary "@unknown.json"
```

## 6. Expected Output

The explanations vary. The tea response must include `unitPrice` `12.50` and `computedTotal` `12.50`. The mug response must include `unitPrice` `7.08`. `SKU-MUG` appears on `ORD-1001` and the Fabrikam Foods line, so the mug `computedTotal` must be `14.16`. The empty question must return HTTP 400. Unknown SKU `SKU-UNKNOWN` must return HTTP 404.

## 7. Verification

1. Confirm the tea unit price and computed total are `12.50`.
2. Confirm the mug unit price is `7.08` and the computed mug total is `14.16` from the two mug lines.
3. Confirm both explanations are not empty.
4. Confirm the empty question returns HTTP 400.
5. Confirm unknown SKU `SKU-UNKNOWN` returns HTTP 404.
