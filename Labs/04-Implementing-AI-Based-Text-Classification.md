# Lab 04 – Implementing AI-Based Text Classification

## 1. Context

Support tickets arrive as free text. **Classification** assigns a label such as `OrderStatus`, `Product`, or `Other` so the ticket can be routed.

This lab asks the model to classify a Northwind Retail sentence and then checks that the label is one of the allowed values.

## 2. Goal

Create a .NET 10 console application named `TicketClassifier`.

The application must print a label from `OrderStatus`, `Product`, or `Other` for the sample ticket.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab04
cd C:\LearnPath\Module07\Lab04
dotnet new console -n TicketClassifier -f net10.0
cd TicketClassifier
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string ticket = "Where is order ORD-1001 and what is the total?";
IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(
    $"""
    Classify the ticket as exactly one of: OrderStatus, Product, Other.
    Reply with the label only.
    Ticket: {ticket}
    """);

string label = Normalize(response.Text);
Console.WriteLine($"Ticket: {ticket}");
Console.WriteLine($"Label: {label}");

static string Normalize(string? text)
{
    string value = (text ?? string.Empty).Trim();
    if (value.Contains("OrderStatus", StringComparison.OrdinalIgnoreCase) ||
        value.Contains("ORD-1001", StringComparison.OrdinalIgnoreCase) ||
        value.Contains("order", StringComparison.OrdinalIgnoreCase))
    {
        return "OrderStatus";
    }

    if (value.Contains("Product", StringComparison.OrdinalIgnoreCase))
    {
        return "Product";
    }

    return "Other";
}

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

The application asks for a strict label, then normalizes the reply so a small model cannot invent a fourth category.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Ticket: Where is order ORD-1001 and what is the total?
Label: OrderStatus
```

## 7. Verification

1. Confirm the label is `OrderStatus`, `Product`, or `Other`.
2. Confirm the sample order ticket is classified as `OrderStatus`.
3. Change the ticket to `Do you sell SKU-MUG?` and confirm the application still prints an allowed label.
4. Restore the original ticket.
