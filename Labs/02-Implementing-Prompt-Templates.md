# Lab 02 – Implementing Prompt Templates

## 1. Context

Copying a long prompt into every controller creates drift. A **prompt template** stores the wording once and fills placeholders such as `{orderId}` and `{total}`.

This lab keeps Northwind Retail templates in C# and uses them for support answers.

## 2. Goal

Create a .NET 10 console application named `PromptTemplates`.

The application must print:

- The filled template
- A non-empty model reply about `ORD-1001`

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
mkdir C:\LearnPath\Module07\Lab02
cd C:\LearnPath\Module07\Lab02
dotnet new console -n PromptTemplates -f net10.0
cd PromptTemplates
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

const string SupportTemplate = """
    You are a Northwind Retail support agent.
    Order {orderId} belongs to {customerName} and totals {total}.
    Answer in one sentence: {question}
    """;

string prompt = SupportTemplate
    .Replace("{orderId}", "ORD-1001")
    .Replace("{customerName}", "Northwind Retail")
    .Replace("{total}", "32.08")
    .Replace("{question}", "What should the customer know about this order?");

Console.WriteLine("Filled template:");
Console.WriteLine(prompt);

IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(prompt);
Console.WriteLine("Reply:");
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

The reply varies. The filled template must include `ORD-1001` and `32.08`. The reply must be non-empty.

## 7. Verification

1. Confirm the filled template contains `ORD-1001`, `Northwind Retail`, and `32.08`.
2. Confirm the reply is not empty.
3. Change `{question}` and confirm the filled template changes.
4. Restore the original question.
