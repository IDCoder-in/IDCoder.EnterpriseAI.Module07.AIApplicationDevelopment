# Lab 03 – Implementing Conversation and Context Management

## 1. Context

Support conversations need both chat history and business context. History remembers what the customer already said. Context injects live SQL Server facts such as `ORD-1001` and total `32.08` so the model does not invent them.

This lab stores conversation turns in Redis and always adds the current order facts as a system message. Contoso Cafe uses a second conversation for `ORD-1002`.

## 2. Goal

Create a .NET 10 Web API named `SupportConversationApi` that listens on `http://localhost:5402`.

When the API is running:

- Two turns in conversation `S-100` for `ORD-1001` both return non-empty replies
- A Contoso Cafe turn in conversation `S-200` for `ORD-1002` returns a non-empty reply
- `GET /api/conversations/S-100` returns the stored turns, including `ORD-1001`
- An empty message returns HTTP 400
- Unknown conversation `S-999` returns HTTP 404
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
mkdir C:\LearnPath\Module07\Lab03
cd C:\LearnPath\Module07\Lab03
dotnet new webapi -n SupportConversationApi -f net10.0 --use-controllers
cd SupportConversationApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\SupportConversationApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
dotnet add package StackExchange.Redis --version 2.8.16
```

### Step 2 – Create the order store and Redis conversation store

Create `Services\OrderStore.cs`:

```csharp
using Microsoft.Data.SqlClient;

namespace SupportConversationApi.Services;

public sealed record OrderFact(string OrderId, string CustomerName, string Status, decimal Total, string Warehouse);

public sealed class OrderStore
{
    private const string Master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    private const string Database = "Server=localhost,1433;Database=NorthwindApp07_03;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";

    public async Task InitializeAsync()
    {
        await WaitForSqlAsync();
        await using (SqlConnection master = new(Master))
        {
            await master.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindApp07_03') IS NULL CREATE DATABASE [NorthwindApp07_03];", master);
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

Create `Services\ConversationStore.cs`:

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;
using StackExchange.Redis;

namespace SupportConversationApi.Services;

public sealed record StoredTurn(string Role, string Text);

public sealed class ConversationStore
{
    private readonly IDatabase _redis = ConnectionMultiplexer.Connect("localhost:6379").GetDatabase();

    public async Task<List<ChatMessage>?> GetAsync(string conversationId)
    {
        RedisValue value = await _redis.StringGetAsync(Key(conversationId));
        if (value.IsNullOrEmpty)
        {
            return null;
        }

        List<StoredTurn> turns = JsonSerializer.Deserialize<List<StoredTurn>>(value.ToString()) ?? [];
        return turns.Select(turn => new ChatMessage(new ChatRole(turn.Role), turn.Text)).ToList();
    }

    public async Task SaveAsync(string conversationId, List<ChatMessage> history)
    {
        List<StoredTurn> turns = history.Select(message => new StoredTurn(message.Role.Value, message.Text ?? string.Empty)).ToList();
        await _redis.StringSetAsync(Key(conversationId), JsonSerializer.Serialize(turns));
    }

    public async Task ClearLabKeysAsync()
    {
        await _redis.KeyDeleteAsync(Key("S-100"));
        await _redis.KeyDeleteAsync(Key("S-200"));
    }

    private static string Key(string conversationId) => $"learnpath:module07:lab03:{conversationId}";
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using SupportConversationApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<ConversationStore>();
builder.Services.AddSingleton<IChatClient>(_ => CreateChatClient());

var app = builder.Build();
await app.Services.GetRequiredService<OrderStore>().InitializeAsync();
await app.Services.GetRequiredService<ConversationStore>().ClearLabKeysAsync();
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

Create `Models\MessageRequest.cs`:

```csharp
namespace SupportConversationApi.Models;

public sealed record MessageRequest(string OrderId, string Text);
```

Create `Controllers\ConversationsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.AI;
using SupportConversationApi.Models;
using SupportConversationApi.Services;

namespace SupportConversationApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ConversationsController(ConversationStore store, OrderStore orders, IChatClient chatClient) : ControllerBase
{
    [HttpPost("{conversationId}/messages")]
    public async Task<IActionResult> Post(string conversationId, MessageRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Text))
        {
            return BadRequest(new { message = "Text is required." });
        }

        OrderFact? order = await orders.FindAsync((request.OrderId ?? string.Empty).Trim());
        if (order is null)
        {
            return NotFound(new { message = $"Order {request.OrderId} was not found." });
        }

        List<ChatMessage> history = await store.GetAsync(conversationId) ??
        [
            new ChatMessage(ChatRole.System,
                $"Northwind Retail context: {order.OrderId}, customer {order.CustomerName}, status {order.Status}, total {order.Total:0.00}, warehouse {order.Warehouse}.")
        ];

        history.Add(new ChatMessage(ChatRole.User, request.Text));
        ChatResponse response = await chatClient.GetResponseAsync(history, cancellationToken: cancellationToken);
        history.Add(new ChatMessage(ChatRole.Assistant, response.Text ?? string.Empty));
        await store.SaveAsync(conversationId, history);
        return Ok(new { conversationId, orderId = order.OrderId, reply = response.Text, messageCount = history.Count });
    }

    [HttpGet("{conversationId}")]
    public async Task<IActionResult> Get(string conversationId)
    {
        List<ChatMessage>? history = await store.GetAsync(conversationId);
        if (history is null)
        {
            return NotFound(new { message = $"Conversation {conversationId} was not found." });
        }

        return Ok(history.Select(message => new { role = message.Role.Value, text = message.Text }));
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5402
```

Wait until the API is listening. In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab03\SupportConversationApi
```

Create `turn1.json`:

```json
{ "orderId": "ORD-1001", "text": "Can you check my order?" }
```

Create `turn2.json`:

```json
{ "orderId": "ORD-1001", "text": "What is the total?" }
```

Create `contoso.json`:

```json
{ "orderId": "ORD-1002", "text": "Has Contoso Cafe order ORD-1002 left WH-NORTH?" }
```

Create `empty.json`:

```json
{ "orderId": "ORD-1001", "text": "  " }
```

Create `unknown-order.json`:

```json
{ "orderId": "ORD-9999", "text": "What is the total?" }
```

```powershell
curl.exe -s -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@turn1.json"
curl.exe -s -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@turn2.json"
curl.exe -s http://localhost:5402/api/conversations/S-100
curl.exe -s -X POST http://localhost:5402/api/conversations/S-200/messages -H "Content-Type: application/json" --data-binary "@contoso.json"
curl.exe -i -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5402/api/conversations/S-100/messages -H "Content-Type: application/json" --data-binary "@unknown-order.json"
curl.exe -i http://localhost:5402/api/conversations/S-999
```

## 6. Expected Output

Both `S-100` replies are non-empty. After two turns, `messageCount` must be `5`. The GET body includes the system context with `ORD-1001` and `32.08`, plus the later user turns. The Contoso Cafe `S-200` reply is non-empty. The empty message returns HTTP 400. Unknown order `ORD-9999` and unknown conversation `S-999` return HTTP 404.

## 7. Verification

1. Confirm both `S-100` replies are not empty.
2. Confirm the stored history includes `ORD-1001` and the second user question.
3. Confirm the Contoso Cafe conversation `S-200` returns a non-empty reply.
4. Confirm the empty message returns HTTP 400.
5. Confirm unknown order `ORD-9999` and unknown conversation `S-999` return HTTP 404.
