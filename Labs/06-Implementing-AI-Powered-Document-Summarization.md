# Lab 06 – Implementing AI-Powered Document Summarization

## 1. Context

Warehouse notes can be longer than a support agent wants to read. **Summarization** asks the model to keep the facts and drop the extra wording. Northwind Retail stores a packing note for `ORD-1001`. Contoso Cafe stores a restock note for `SKU-TEA`.

This lab loads those documents from SQL Server and summarizes each one.

## 2. Goal

Create a .NET 10 Web API named `DocumentSummarizerApi` that listens on `http://localhost:5405`.

When the API is running:

- Document `DOC-PACK` returns a non-empty summary that should mention `ORD-1001` or `32.08`
- Document `DOC-CAFE` returns a non-empty Contoso Cafe summary
- An empty document id returns HTTP 400
- Missing document `DOC-MISSING` returns HTTP 404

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
mkdir C:\LearnPath\Module07\Lab06
cd C:\LearnPath\Module07\Lab06
dotnet new webapi -n DocumentSummarizerApi -f net10.0 --use-controllers
cd DocumentSummarizerApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\DocumentSummarizerApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Create the document store

Create `Services\DocumentStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace DocumentSummarizerApi.Services;

public sealed record DocumentFact(string DocumentId, string Title, string Body);

public sealed class DocumentStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_06;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_06') IS NULL CREATE DATABASE [NorthwindApp07_06];", master);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Documents') IS NULL
            CREATE TABLE dbo.Documents (
                DocumentId nvarchar(20) PRIMARY KEY,
                Title nvarchar(80) NOT NULL,
                Body nvarchar(1000) NOT NULL);
            DELETE FROM dbo.Documents;
            INSERT INTO dbo.Documents (DocumentId, Title, Body) VALUES
            ('DOC-PACK', 'ORD-1001 packing note',
             'Order ORD-1001 for Northwind Retail is Completed. The warehouse packed SKU-TEA at 12.50 and SKU-MUG at 7.08. Tax and handling brought the order total to 32.08. The parcel left WH-NORTH and is ready for customer pickup.'),
            ('DOC-CAFE', 'Contoso Cafe restock note',
             'Contoso Cafe requested a SKU-TEA restock at 12.50. WH-NORTH reserved one case. No SKU-MUG is on this delivery. The cafe asked support to confirm the restock before Friday.');
            """, sql);
        await seed.ExecuteNonQueryAsync();
    }

    public async Task<DocumentFact?> FindAsync(string documentId)
    {
        await using SqlConnection sql = new(Database);
        await sql.OpenAsync();
        await using SqlCommand command = new("SELECT DocumentId, Title, Body FROM dbo.Documents WHERE DocumentId = @id", sql);
        command.Parameters.AddWithValue("@id", documentId);
        await using SqlDataReader reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return null;
        }

        return new DocumentFact(reader.GetString(0), reader.GetString(1), reader.GetString(2));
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
using DocumentSummarizerApi.Services;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<DocumentStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<DocumentStore>().InitializeAsync();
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

### Step 4 – Create the summarizer endpoint

Create `Models\SummarizeRequest.cs`:

```csharp
namespace DocumentSummarizerApi.Models;

public sealed record SummarizeRequest(string DocumentId);
```

Create `Controllers\DocumentsController.cs`:

```csharp
using DocumentSummarizerApi.Models;
using DocumentSummarizerApi.Services;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;

namespace DocumentSummarizerApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class DocumentsController(DocumentStore store, IChatClient chatClient) : ControllerBase
{
    [HttpPost("summarize")]
    public async Task<IActionResult> Summarize(SummarizeRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.DocumentId))
        {
            return BadRequest(new { message = "DocumentId is required." });
        }

        DocumentFact? document = await store.FindAsync(request.DocumentId.Trim());
        if (document is null)
        {
            return NotFound(new { message = $"Document {request.DocumentId} was not found." });
        }

        ChatResponse response = await chatClient.GetResponseAsync(
            $"Summarize this Northwind Retail note in two sentences. Keep order ids, SKU names, and totals.\n{document.Body}",
            cancellationToken: cancellationToken);

        return Ok(new
        {
            documentId = document.DocumentId,
            title = document.Title,
            summary = response.Text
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
dotnet run --urls http://localhost:5405
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab06\DocumentSummarizerApi
```

Create `pack.json`:

```json
{ "documentId": "DOC-PACK" }
```

Create `cafe.json`:

```json
{ "documentId": "DOC-CAFE" }
```

Create `empty.json`:

```json
{ "documentId": "" }
```

Create `missing.json`:

```json
{ "documentId": "DOC-MISSING" }
```

```powershell
curl.exe -i -X POST http://localhost:5405/api/documents/summarize -H "Content-Type: application/json" --data-binary "@pack.json"
curl.exe -i -X POST http://localhost:5405/api/documents/summarize -H "Content-Type: application/json" --data-binary "@cafe.json"
curl.exe -i -X POST http://localhost:5405/api/documents/summarize -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5405/api/documents/summarize -H "Content-Type: application/json" --data-binary "@missing.json"
```

## 6. Expected Output

Both summaries vary and must be non-empty. The packing summary should mention `ORD-1001` or `32.08`. The Contoso Cafe summary should mention `SKU-TEA` or Contoso Cafe. The empty document id must return HTTP 400. Missing document `DOC-MISSING` must return HTTP 404.

## 7. Verification

1. Confirm the `DOC-PACK` summary is not empty.
2. Confirm the `DOC-CAFE` summary is not empty.
3. Confirm the empty document id returns HTTP 400.
4. Confirm missing document `DOC-MISSING` returns HTTP 404.
5. Confirm a hosted key is not stored in source files.
