# Lab 01 – Building an AI-Powered Customer Support Application

## 1. Context

A customer support assistant looks like a chat with a model. In reality, the model is only **one** of several steps. This lab shows the **pattern** behind such an application, one step at a time, with very small examples. You will not build a complete product.

> **Concept – a new employee at the help desk.** On the first day, a new employee is friendly and writes well, but does not know your rules or your orders. You give them a handbook, access to the order system, and one instruction: "If you are not sure, ask a colleague". An AI assistant needs exactly the same three things.

| What the employee needs | In the application |
|---|---|
| Handbook | **Policies** added to the prompt |
| Order system | **Order data**, looked up by your C# code |
| "Ask a colleague" | **Handover** to a person |

> **Concept – grounding.** Giving the model the facts it must use for an answer is called *grounding*. An answer without grounding is a guess in polite words.

## 2. Goal

- Compare an assistant with and without company facts.
- Look up order data safely in C#.
- Decide when a person must take over.
- See the steps work together for different customers.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab01
cd C:\LearnPath\Module07\Lab01
dotnet new console -n SupportPattern -f net10.0
cd SupportPattern
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – Without and with company facts

**Create:** `Grounding.cs`

```csharp
public static class Grounding
{
    public const string Policies = """
        - Returns are possible within 14 days.
        - Delivery takes 3 working days.
        - Broken items are replaced free of charge.
        """;

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How many days do I have to return a mug?", "How long does delivery take?", "Do you have a shop in Oslo?" })
        {
            string without = await Ai.AskAsync(question, "You are a support assistant of Northwind Tea. Answer in one short sentence.", maxTokens: 60);
            string with = await Ai.AskAsync(question, $"""
                You are a support assistant of Northwind Tea. Answer in one short sentence.
                Use only these policies. If they do not contain the answer, say: I do not know, I will ask a colleague.
                {Policies}
                """, maxTokens: 60);
            Console.WriteLine($"Q      : {question}\nWITHOUT: {without}\nWITH   : {with}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Grounding.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q      : How many days do I have to return a mug?
WITHOUT: Northwind Tea does not specify return policies for mugs or any other products. For accurate information, please contact Northwind Tea's customer service directly.
WITH   : You have 14 days to return a mug.

Q      : How long does delivery take?
WITHOUT: Delivery times can vary and are determined by your location and the shipping method chosen. Please check your order confirmation for specific details.
WITH   : Delivery takes 3 working days.

Q      : Do you have a shop in Oslo?
WITHOUT: I don't sell tea in physical stores; our Northwind Tea is an online business.
WITH   : I do not know, I will ask a colleague.
```

**What changed?** Without facts, the best possible answer is "please ask somebody else", and that does not help the customer. The worst is an invention: for Oslo, our model claimed that Northwind Tea is an online business. Nobody told it that. With the policies, the answers are short, useful and correct. The third question is not covered by any policy. There, a good assistant admits that it does not know.

### Step 3 – Order data comes from C#

> **Concept.** The model must never decide *which* data a customer may see. Your code finds the order number, checks the owner, and passes on only the allowed facts.

**Create:** `OrderFacts.cs`

```csharp
using System.Text.RegularExpressions;

public static class OrderFacts
{
    // Stands in for a database table.
    private static readonly (string Id, string Customer, string Status)[] Orders =
    [
        ("ORD-1001", "Asha", "shipped, arrives on Friday"),
        ("ORD-1002", "Omar", "waiting for payment")
    ];

    public static string Find(string message, string signedInCustomer)
    {
        Match number = Regex.Match(message, @"ORD-\d{4}", RegexOptions.IgnoreCase);
        if (!number.Success) return "The customer did not name an order.";
        var order = Orders.FirstOrDefault(o => o.Id.Equals(number.Value, StringComparison.OrdinalIgnoreCase) && o.Customer == signedInCustomer);
        return order.Id is null ? $"There is no order {number.Value} for this customer." : $"Order {order.Id}: {order.Status}.";
    }

    public static Task RunAsync()
    {
        foreach (var (customer, message) in new[]
        {
            ("Asha", "Where is ord-1001?"),
            ("Asha", "Where is ORD-1002?"),          // belongs to Omar
            ("Omar", "Where is my parcel?")
        })
            Console.WriteLine($"{customer}: {message}\n   facts: {Find(message, customer)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OrderFacts.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Asha: Where is ord-1001?
   facts: Order ORD-1001: shipped, arrives on Friday.
Asha: Where is ORD-1002?
   facts: There is no order ORD-1002 for this customer.
Omar: Where is my parcel?
   facts: The customer did not name an order.
```

There is no model in this step. Asha gets no information about Omar's order, and no clever sentence can change that.

### Step 4 – When must a person take over?

> **Concept – human handover.** Some messages are too important for an automatic answer: injuries, legal threats, or a customer who asks for a person. A simple rule in C# is better here than a model, because it is always the same and easy to check.

**Create:** `Handover.cs`

```csharp
public static class Handover
{
    private static readonly string[] Words = ["lawyer", "injured", "burned", "human", "real person"];

    public static string? Reason(string message) =>
        Words.FirstOrDefault(w => message.Contains(w, StringComparison.OrdinalIgnoreCase));

    public static Task RunAsync()
    {
        foreach (string message in new[]
        {
            "Where is my parcel?",
            "I burned my hand because the mug broke!",
            "Let me talk to a human.",
            "The hot tea hurt my daughter."
        })
            Console.WriteLine($"{(Reason(message) is string word ? $"PERSON ('{word}')" : "assistant"),-18} <- {message}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Handover.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
assistant          <- Where is my parcel?
PERSON ('burned')  <- I burned my hand because the mug broke!
PERSON ('human')   <- Let me talk to a human.
assistant          <- The hot tea hurt my daughter.
```

The last message is serious too, but no word from the list appears. That is the limit of word lists. Real systems combine such rules with AI classification (Lab 04).

### Step 5 – The steps together

> **Concept.** The order matters: *check for handover → collect facts → ask the model*. The model comes **last**, when everything it needs is ready.

**Create:** `Together.cs`

```csharp
public static class Together
{
    private static async Task<string> AnswerAsync(string customer, string message)
    {
        if (Handover.Reason(message) is not null)
            return "A colleague will contact you as soon as possible.";        // no model call

        string facts = OrderFacts.Find(message, customer);
        return await Ai.AskAsync(message, $"""
            You are a friendly support assistant of Northwind Tea. The customer is {customer}.
            Answer in at most two short sentences. Use only the facts below.
            If they do not contain the answer, say: I do not know, I will ask a colleague.

            Order facts: {facts}
            Policies:
            {Grounding.Policies}
            """, maxTokens: 80);
    }

    public static async Task RunAsync()
    {
        foreach (var (customer, message) in new[]
        {
            ("Asha", "Hello, when will ORD-1001 arrive?"),
            ("Omar", "Why is ORD-1002 not here yet?"),
            ("Asha", "My mug arrived broken. What now?"),
            ("Omar", "I will call my lawyer!")
        })
            Console.WriteLine($"{customer}: {message}\nAI: {await AnswerAsync(customer, message)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Together.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Asha: Hello, when will ORD-1001 arrive?
AI: Order ORD-1001 arrives on Friday.

Omar: Why is ORD-1002 not here yet?
AI: ORD-1002 is waiting for payment, so the delivery process has not started yet.

Asha: My mug arrived broken. What now?
AI: Since the mug is broken, you can return it free of charge according to our policies.

Omar: I will call my lawyer!
AI: A colleague will contact you as soon as possible.
```

**Read the output.** Four customers, four situations, one short method. Check each answer against the facts from Step 2 and Step 3. Look closely at the broken mug: our policy says that broken items are **replaced** free of charge. The small model wrote that the customer can **return** it. That is close, friendly and not our rule. Grounding makes such errors rarer, and it does not remove them. Lab 10 shows how to check answers.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await Grounding.RunAsync();
if (only is "all" or "2") await OrderFacts.RunAsync();
if (only is "all" or "3") await Handover.RunAsync();
if (only is "all" or "4") await Together.RunAsync();
```

## 6. Expected Output

Parts 2 and 3 are exact. The wording of parts 1 and 4 depends on the model.

| Task | Who does it? |
|---|---|
| Find the order, check the owner | C# |
| Decide about injuries and legal matters | C# rule, then a person |
| Understand the question, write a friendly answer | Model |

## 7. Verification

1. Part 1: with policies, the return period is 14 days.
2. Part 2: Asha cannot see `ORD-1002`.
3. Part 4: the lawyer message never reaches the model.
4. **Try it.** Add the policy "Gift wrapping costs 2.00", and ask about it. You changed no code, only a fact.
5. **Try it.** Add words to the handover list, so that the last message of part 3 is found.
6. **Think.** Why does the program not store the policies *inside* the model? (They change. A fact in the prompt can be corrected in a minute.)

**Key takeaways**

- A support application is mostly normal code around one model call.
- Facts come from your system, and language comes from the model.
- Always offer a way to a person.

Next: [Lab 02 – Implementing Prompt Templates](02-Implementing-Prompt-Templates.md)
