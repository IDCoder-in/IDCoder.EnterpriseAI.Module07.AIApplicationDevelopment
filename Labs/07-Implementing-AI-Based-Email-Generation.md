# Lab 07 – Implementing AI-Based Email Generation

## 1. Context

After an order is packed, Northwind Retail sends a customer email. **Email generation** asks the model to draft a subject and body from known order facts.

This lab drafts a pickup email for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `EmailDrafter`.

The application must print a non-empty subject and a non-empty body for `ORD-1001`.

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
mkdir C:\LearnPath\Module07\Lab07
cd C:\LearnPath\Module07\Lab07
dotnet new console -n EmailDrafter -f net10.0
cd EmailDrafter
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient client = CreateChatClient();
ChatResponse response = await client.GetResponseAsync(
    """
    Draft a customer email for Northwind Retail.
    Order ORD-1001 is ready for pickup. Total 32.08.
    Return two lines:
    Subject: ...
    Body: ...
    """);

string text = response.Text ?? string.Empty;
string subject = ReadLine(text, "Subject:") ?? "Order ORD-1001 is ready";
string body = ReadLine(text, "Body:") ?? text;
Console.WriteLine($"Subject: {subject}");
Console.WriteLine($"Body: {body}");

static string? ReadLine(string text, string prefix)
{
    foreach (string line in text.Split('\n'))
    {
        string trimmed = line.Trim();
        if (trimmed.StartsWith(prefix, StringComparison.OrdinalIgnoreCase))
        {
            return trimmed[prefix.Length..].Trim();
        }
    }

    return null;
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

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The wording varies. The output must include a non-empty `Subject:` line and a non-empty `Body:` line.

## 7. Verification

1. Confirm the subject is not empty.
2. Confirm the body is not empty.
3. Confirm the prompt includes `ORD-1001` and `32.08`.
4. Confirm a hosted key is not stored in source files.
