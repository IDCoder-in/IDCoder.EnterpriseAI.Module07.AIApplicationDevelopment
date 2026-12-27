# Lab 05 – Implementing AI-Based Information Extraction

## 1. Context

A customer email may hide structured fields inside a sentence. **Information extraction** asks the model to return JSON with fields such as `orderId` and `sku`. Contoso Cafe and Fabrikam Foods send two different messages.

This lab extracts fields from those messages. If the model returns invalid JSON, the API falls back to a safe parse of the original text.

## 2. Goal

Create a .NET 10 Web API named `FieldExtractorApi` that listens on `http://localhost:5404`.

When the API is running:

- The Contoso Cafe message extracts `ORD-1001` and `SKU-TEA`
- The Fabrikam Foods message extracts `ORD-1003` and `SKU-MUG`
- Simulated invalid JSON still returns `ORD-1001` and `SKU-TEA` from the fallback parse
- An empty message returns HTTP 400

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

This lab is self-contained. Wait until SQL Server accepts connections on port `1433`. SQL Server stores the catalog prices used to confirm extracted amounts.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module07\Lab05
cd C:\LearnPath\Module07\Lab05
dotnet new webapi -n FieldExtractorApi -f net10.0 --use-controllers
cd FieldExtractorApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\FieldExtractorApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the catalog store

Create `Services\CatalogStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace FieldExtractorApi.Services;

public sealed class CatalogStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_05;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_05') IS NULL CREATE DATABASE [NorthwindApp07_05];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Products') IS NULL
            CREATE TABLE dbo.Products (Sku nvarchar(20) PRIMARY KEY, Price decimal(10,2) NOT NULL);
            DELETE FROM dbo.Products;
            INSERT INTO dbo.Products (Sku, Price) VALUES ('SKU-TEA', 12.50), ('SKU-MUG', 7.08);
            """, sql);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<decimal?> FindPriceAsync(string sku)
    {
        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT Price FROM dbo.Products WHERE Sku = @sku", sql);
        command.Parameters.AddWithValue("@sku", sku);
        object? value = await command.ExecuteScalarAsync();
        return value is decimal price ? price : null;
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
using FieldExtractorApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<CatalogStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<CatalogStore>().InitializeAsync();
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

### Step 4 – Create the extraction endpoint

Create `Models\ExtractRequest.cs`:

```csharp
namespace FieldExtractorApi.Models;

public sealed record ExtractRequest(string Message, bool SimulateInvalidJson);
```

Create `Controllers\ExtractController.cs`:

```csharp
using System.Text.Json;
using System.Text.RegularExpressions;
using FieldExtractorApi.Models;
using FieldExtractorApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace FieldExtractorApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ExtractController(CatalogStore catalog, IChatClient chatClient) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(ExtractRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Message))
        {
            return BadRequest(new { message = "Message is required." });
        }

        string raw;
        if (request.SimulateInvalidJson)
        {
            raw = "order is ORD-1001 sku SKU-TEA amount twelve";
        }
        else
        {
            ChatResponse response = await chatClient.GetResponseAsync(
                $$"""
                Extract JSON with fields orderId, sku, and amount from this message.
                Reply with JSON only.
                Message: {{request.Message}}
                """,
                cancellationToken: cancellationToken);
            raw = response.Text ?? string.Empty;
        }

        bool parsed = TryReadJson(raw, out string orderId, out string sku, out string amount);
        if (!parsed)
        {
            orderId = Match(request.Message, @"ORD-\d+") ?? Match(raw, @"ORD-\d+") ?? string.Empty;
            sku = Match(request.Message, @"SKU-[A-Z]+") ?? Match(raw, @"SKU-[A-Z]+") ?? string.Empty;
            amount = Match(request.Message, @"\d+\.\d{2}") ?? string.Empty;
        }

        decimal? catalogPrice = string.IsNullOrWhiteSpace(sku) ? null : await catalog.FindPriceAsync(sku);
        return Ok(new
        {
            parsedJson = parsed,
            fallbackUsed = !parsed,
            orderId,
            sku,
            amount,
            catalogPrice
        });
    }

    private static bool TryReadJson(string text, out string orderId, out string sku, out string amount)
    {
        orderId = string.Empty;
        sku = string.Empty;
        amount = string.Empty;
        string json = ExtractJson(text);
        try
        {
            using JsonDocument document = JsonDocument.Parse(json);
            orderId = ReadField(document, "orderId");
            sku = ReadField(document, "sku");
            amount = ReadField(document, "amount");
            return !string.IsNullOrWhiteSpace(orderId) && !string.IsNullOrWhiteSpace(sku);
        }
        catch (JsonException)
        {
            return false;
        }
    }

    private static string ExtractJson(string text)
    {
        int start = text.IndexOf('{');
        int end = text.LastIndexOf('}');
        return start >= 0 && end > start ? text[start..(end + 1)] : "{}";
    }

    private static string ReadField(JsonDocument document, string name) =>
        document.RootElement.TryGetProperty(name, out JsonElement value) ? value.ToString() : string.Empty;

    private static string? Match(string text, string pattern)
    {
        Match match = Regex.Match(text, pattern);
        return match.Success ? match.Value : null;
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5404
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab05\FieldExtractorApi
```

Create `contoso.json`:

```json
{ "message": "Please check ORD-1001. Contoso Cafe ordered SKU-TEA for 12.50.", "simulateInvalidJson": false }
```

Create `fabrikam.json`:

```json
{ "message": "Fabrikam Foods needs SKU-MUG for ORD-1003 at 7.08.", "simulateInvalidJson": false }
```

Create `invalid-json.json`:

```json
{ "message": "Please check ORD-1001. Contoso Cafe ordered SKU-TEA for 12.50.", "simulateInvalidJson": true }
```

Create `empty.json`:

```json
{ "message": "   ", "simulateInvalidJson": false }
```

```powershell
curl.exe -i -X POST http://localhost:5404/api/extract -H "Content-Type: application/json" --data-binary "@contoso.json"
curl.exe -i -X POST http://localhost:5404/api/extract -H "Content-Type: application/json" --data-binary "@fabrikam.json"
curl.exe -i -X POST http://localhost:5404/api/extract -H "Content-Type: application/json" --data-binary "@invalid-json.json"
curl.exe -i -X POST http://localhost:5404/api/extract -H "Content-Type: application/json" --data-binary "@empty.json"
```

## 6. Expected Output

The Contoso Cafe response must include `orderId` `ORD-1001`, `sku` `SKU-TEA`, and catalog price `12.50`. The Fabrikam Foods response must include `ORD-1003`, `SKU-MUG`, and catalog price `7.08`. The invalid JSON request must return `fallbackUsed` `true` with `ORD-1001` and `SKU-TEA`. The empty message must return HTTP 400.

## 7. Verification

1. Confirm the Contoso Cafe extraction returns `ORD-1001` and `SKU-TEA`.
2. Confirm the Fabrikam Foods extraction returns `ORD-1003` and `SKU-MUG`.
3. Confirm simulated invalid JSON uses the fallback parse.
4. Confirm the empty message returns HTTP 400.
5. Confirm a hosted key is not stored in source files.
