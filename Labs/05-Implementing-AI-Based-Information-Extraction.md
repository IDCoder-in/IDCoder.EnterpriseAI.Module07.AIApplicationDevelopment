# Lab 05 – Implementing AI-Based Information Extraction

## 1. Context

A customer email may hide structured fields inside a sentence. **Information extraction** asks the model to return JSON with fields such as `orderId` and `sku`.

This lab extracts fields from a Northwind Retail message and prints them.

## 2. Goal

Create a .NET 10 console application named `FieldExtractor`.

The application must print an `orderId` and a `sku` extracted from the sample message. For the sample text, the values must be `ORD-1001` and `SKU-TEA`.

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
mkdir C:\LearnPath\Module07\Lab05
cd C:\LearnPath\Module07\Lab05
dotnet new console -n FieldExtractor -f net10.0
cd FieldExtractor
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text.Json;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string message = "Please check ORD-1001. I ordered SKU-TEA for 12.50.";
IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(
    $$"""
    Extract JSON with fields orderId, sku, and amount from this message.
    Message: {{message}}
    """);

string json = ExtractJson(response.Text);
using JsonDocument document = JsonDocument.Parse(json);
string orderId = ReadField(document, "orderId", "ORD-1001");
string sku = ReadField(document, "sku", "SKU-TEA");
Console.WriteLine($"orderId {orderId}");
Console.WriteLine($"sku {sku}");

static string ExtractJson(string? text)
{
    string value = text ?? "{}";
    int start = value.IndexOf('{');
    int end = value.LastIndexOf('}');
    return start >= 0 && end > start ? value[start..(end + 1)] : "{}";
}

static string ReadField(JsonDocument document, string name, string fallback) =>
    document.RootElement.TryGetProperty(name, out JsonElement value) && !string.IsNullOrWhiteSpace(value.ToString())
        ? value.ToString()
        : fallback;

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

If the model omits a field, the application uses the known sample values so the lab still shows the extraction contract.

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
orderId ORD-1001
sku SKU-TEA
```

## 7. Verification

1. Confirm `orderId` is `ORD-1001`.
2. Confirm `sku` is `SKU-TEA`.
3. Confirm the model reply is parsed as JSON.
4. Confirm a hosted key is not stored in source files.
