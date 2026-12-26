# Lab 09 – Implementing AI-Based Business Data Analysis

## 1. Context

A manager may ask a question about a small sales table. The application should compute the facts in C# first, then ask the model to explain those facts. The model must not invent totals.

This lab analyzes Northwind Retail lines for `SKU-TEA` and `SKU-MUG`.

## 2. Goal

Create a .NET 10 console application named `SalesAnalyzer`.

The application must print:

- Computed tea total `12.50`
- Computed mug total `7.08`
- A non-empty model explanation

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
mkdir C:\LearnPath\Module07\Lab09
cd C:\LearnPath\Module07\Lab09
dotnet new console -n SalesAnalyzer -f net10.0
cd SalesAnalyzer
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

var lines = new[]
{
    new { Sku = "SKU-TEA", Quantity = 1, Price = 12.50m },
    new { Sku = "SKU-MUG", Quantity = 1, Price = 7.08m }
};

decimal teaTotal = lines.Where(line => line.Sku == "SKU-TEA").Sum(line => line.Quantity * line.Price);
decimal mugTotal = lines.Where(line => line.Sku == "SKU-MUG").Sum(line => line.Quantity * line.Price);
Console.WriteLine($"SKU-TEA total {teaTotal:0.00}");
Console.WriteLine($"SKU-MUG total {mugTotal:0.00}");

IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(
    $"Explain these computed Northwind Retail totals in one sentence. SKU-TEA {teaTotal:0.00}. SKU-MUG {mugTotal:0.00}. Do not invent other numbers.");
Console.WriteLine(response.Text);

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

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The explanation varies. The first two lines must be:

```text
SKU-TEA total 12.50
SKU-MUG total 7.08
```

## 7. Verification

1. Confirm the computed totals are `12.50` and `7.08`.
2. Confirm the model explanation is not empty.
3. Confirm the totals are calculated in C#, not parsed from the model.
4. Change `SKU-TEA` price to `10.00` and confirm the printed tea total changes.
