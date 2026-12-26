# Lab 06 – Implementing AI-Powered Document Summarization

## 1. Context

Warehouse notes can be longer than a support agent wants to read. **Summarization** asks the model to keep the facts and drop the extra wording.

This lab summarizes a short Northwind Retail packing note for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `DocumentSummarizer`.

The application must print a non-empty summary of the sample note.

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
mkdir C:\LearnPath\Module07\Lab06
cd C:\LearnPath\Module07\Lab06
dotnet new console -n DocumentSummarizer -f net10.0
cd DocumentSummarizer
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string document = """
    Order ORD-1001 for Northwind Retail is Completed.
    The warehouse packed SKU-TEA at 12.50 and SKU-MUG at 7.08.
    Tax and handling brought the order total to 32.08.
    The parcel left WH-NORTH and is ready for customer pickup.
    """;

IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(
    $"Summarize this Northwind Retail note in two sentences. Keep the order ID and total.\n{document}");

Console.WriteLine("Summary:");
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

The summary varies. It must be non-empty and should mention `ORD-1001` or `32.08`.

## 7. Verification

1. Confirm the summary is not empty.
2. Confirm the source note includes `SKU-TEA` and `SKU-MUG`.
3. Shorten the note and confirm the application still prints a summary.
4. Restore the original note.
