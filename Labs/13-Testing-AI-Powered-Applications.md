# Lab 13 – Testing AI-Powered Applications

## 1. Context

A normal test says: *input 2 + 3, expected output 5*. A model can answer the same question with different words, takes seconds, and costs money. So how do you test?

> **Concept – testing a restaurant.** You check the kitchen equipment with fixed tests: does the oven reach 200 degrees? Yes or no. You check the food differently: several people taste ten dishes, and nine should be good. An AI application needs both.

| | **Unit test** | **Evaluation** |
|---|---|---|
| Question | Is *my code* correct? | Are the *answers* good enough? |
| Model | Fake | Real |
| Speed | Milliseconds | Seconds to minutes |
| Result | Pass or fail | A score, for example 9 of 10 |
| When | After every change | After a change of prompt or model |

## 2. Goal

- Replace the model with a fake and test your own code.
- Check what your code **sends**.
- Test errors that are hard to produce in real life.
- Check answers with varying wording.
- Run a small evaluation with a real model.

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

Only the last step needs a model.

## 4. Step-by-Step Practice

### Step 1 – Create the test project

```powershell
mkdir C:\LearnPath\Module07\Lab13
cd C:\LearnPath\Module07\Lab13
dotnet new xunit -n AiTests -f net10.0
cd AiTests
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
Remove-Item UnitTest1.cs
```

`UnitTest1.cs` is an empty example, so we delete it. **xUnit** is a popular test library. A method with `[Fact]` is one test. A method with `[Theory]` runs once for each `[InlineData]` line.

### Step 2 – The code that we want to test

**Create:** `TicketClassifier.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class TicketClassifier(IChatClient chat)
{
    private static readonly string[] Labels = ["Delivery", "Damage", "Payment"];

    public async Task<string> ClassifyAsync(string ticket)
    {
        if (string.IsNullOrWhiteSpace(ticket)) return "Empty";
        try
        {
            ChatResponse r = await chat.GetResponseAsync($"""
                Classify the ticket. Reply with one label only.
                Delivery: where the parcel is, or when it arrives
                Damage: the product is broken or does not work
                Payment: charges, invoices, money back

                Ticket: {ticket}
                """, new ChatOptions { Temperature = 0 });
            string answer = r.Text.Trim().TrimEnd('.');
            return Labels.FirstOrDefault(l => l.Equals(answer, StringComparison.OrdinalIgnoreCase)) ?? "NeedsReview";
        }
        catch (HttpRequestException) { return "Unavailable"; }
    }
}
```

This class can be tested because it receives an `IChatClient` from outside. If it created its own `OpenAIClient`, you could not replace it.

### Step 3 – A fake model

> **Concept – fake.** A fake is a simple replacement that behaves exactly as the test needs. It also **writes down** what it received.

**Create:** `FakeChatClient.cs`

```csharp
using Microsoft.Extensions.AI;

public sealed class FakeChatClient(Func<string> answer) : IChatClient
{
    public List<string> Prompts { get; } = [];
    public ChatOptions? LastOptions { get; private set; }

    public Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        Prompts.Add(messages.Last().Text);
        LastOptions = options;
        return Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, answer())));
    }

    public IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        throw new NotSupportedException();
    public object? GetService(Type serviceType, object? serviceKey = null) => null;
    public void Dispose() { }
}
```

### Step 4 – Test your code

> **Concept.** We do not test whether the model is clever. We test: *if the model answers X, does my code do the right thing?*

**Create:** `ClassifierTests.cs`

```csharp
public class ClassifierTests
{
    // Different model answers, and what our code must make of them
    [Theory]
    [InlineData("Damage", "Damage")]
    [InlineData("damage.", "Damage")]
    [InlineData("  Payment\n", "Payment")]
    [InlineData("It is probably about a delivery", "NeedsReview")]
    [InlineData("", "NeedsReview")]
    public async Task Handles_model_answers(string modelAnswer, string expected)
    {
        TicketClassifier classifier = new(new FakeChatClient(() => modelAnswer));
        Assert.Equal(expected, await classifier.ClassifyAsync("any ticket"));
    }

    // What did we send?
    [Fact]
    public async Task Sends_ticket_and_temperature_zero()
    {
        FakeChatClient fake = new(() => "Damage");
        await new TicketClassifier(fake).ClassifyAsync("The mug is broken");
        Assert.Contains("The mug is broken", Assert.Single(fake.Prompts));
        Assert.Equal(0f, fake.LastOptions?.Temperature);
    }

    // No useless costs
    [Fact]
    public async Task Empty_ticket_does_not_call_the_model()
    {
        FakeChatClient fake = new(() => "Damage");
        Assert.Equal("Empty", await new TicketClassifier(fake).ClassifyAsync("  "));
        Assert.Empty(fake.Prompts);
    }

    // An error that is difficult to produce with a real provider
    [Fact]
    public async Task Provider_error_becomes_a_safe_result()
    {
        FakeChatClient fake = new(() => throw new HttpRequestException("no connection"));
        Assert.Equal("Unavailable", await new TicketClassifier(fake).ClassifyAsync("The mug is broken"));
    }
}
```

```powershell
dotnet test --filter ClassifierTests
```

Output (the last lines):

```text
Passed!  - Failed:     0, Passed:     8, Skipped:     0, Total:     8 - AiTests.dll (net10.0)
```

Eight tests, no model, no cost. `[Theory]` counted as five.

**See a test fail.** A test that can never fail is useless. In `TicketClassifier.cs`, remove `.TrimEnd('.')` and run again:

```text
  Failed ClassifierTests.Handles_model_answers(modelAnswer: "damage.", expected: "Damage") [61 ms]
  Error Message:
   Assert.Equal() Failure: Strings differ
           ↓ (pos 0)
Expected: "Damage"
Actual:   "NeedsReview"
           ↑ (pos 0)

Failed!  - Failed:     1, Passed:     7, Skipped:     0, Total:     8 - AiTests.dll (net10.0)
```

The message names the test, the expected value and the real value. Put `.TrimEnd('.')` back.

### Step 5 – Check answers with varying wording

> **Concept.** For free text, an exact comparison is the wrong tool. Both "It arrives on Friday." and "You will get it Friday!" are correct. Check **properties**: which facts must be there, what must not be there, and how long it may be.

**Create:** `AnswerCheckTests.cs`

```csharp
public static class AnswerCheck
{
    public static bool IsGood(string answer) =>
        answer.Contains("Friday", StringComparison.OrdinalIgnoreCase)            // must-have fact
        && !answer.Contains("refund", StringComparison.OrdinalIgnoreCase)        // forbidden
        && answer.Length is > 0 and <= 120;                                      // length
}

public class AnswerCheckTests
{
    [Theory]
    [InlineData("It arrives on Friday.", true)]
    [InlineData("Good news! You will get your parcel this FRIDAY.", true)]
    [InlineData("It arrives soon.", false)]
    [InlineData("It arrives on Friday, or you get a refund.", false)]
    public void Accepts_different_wording(string answer, bool expected) =>
        Assert.Equal(expected, AnswerCheck.IsGood(answer));

    [Fact]
    public void Exact_comparison_would_be_wrong() =>
        Assert.NotEqual("It arrives on Friday.", "It will arrive on Friday.");   // same meaning, different text
}
```

```powershell
dotnet test --filter AnswerCheckTests
```

```text
Passed!  - Failed:     0, Passed:     5, Skipped:     0, Total:     5 - AiTests.dll (net10.0)
```

Here we test the **checker** itself, with good and bad examples. You can then use it on real answers.

### Step 6 – Evaluate the real model

> **Concept – evaluation.** Collect typical tickets with the correct label. Ask the real model, and calculate a **score**. Set a minimum that fits the risk. 100% is not realistic, and one wrong answer is not a broken program.

**Create:** `Evaluation.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using Xunit.Abstractions;

[Trait("Category", "Evaluation")]                     // lets us run it separately
public class Evaluation(ITestOutputHelper output)
{
    [Fact]
    public async Task Classifier_reaches_the_minimum_score()
    {
        string? groq = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        (string address, string key, string model) = string.IsNullOrWhiteSpace(groq)
            ? ("http://localhost:11434/v1", "ollama", "qwen2.5:3b")
            : ("https://api.groq.com/openai/v1", groq, "openai/gpt-oss-20b");
        IChatClient chat = new OpenAIClient(new ApiKeyCredential(key),
            new OpenAIClientOptions { Endpoint = new Uri(address), NetworkTimeout = TimeSpan.FromMinutes(3) }).GetChatClient(model).AsIChatClient();

        (string Ticket, string Expected)[] cases =
        [
            ("Where is my parcel?", "Delivery"),
            ("The tracking page shows nothing.", "Delivery"),
            ("The mug has a crack.", "Damage"),
            ("The kettle does not turn on.", "Damage"),
            ("I was charged twice.", "Payment"),
            ("Please send me an invoice.", "Payment")
        ];

        TicketClassifier classifier = new(chat);
        int correct = 0;
        foreach (var (ticket, expected) in cases)
        {
            string got = await classifier.ClassifyAsync(ticket);
            if (got == expected) correct++;
            output.WriteLine($"{(got == expected ? "OK   " : "WRONG")} expected {expected,-8} got {got,-11} {ticket}");
        }
        output.WriteLine($"Score with {model}: {correct} of {cases.Length}");
        Assert.True(correct >= 4, $"Score {correct} is below the minimum of 4.");
    }
}
```

```powershell
dotnet test --filter Category=Evaluation --logger "console;verbosity=detailed"
```

```text
  Passed Evaluation.Classifier_reaches_the_minimum_score [10 s]
  Standard Output Messages:
 OK    expected Delivery got Delivery    Where is my parcel?
 OK    expected Delivery got Delivery    The tracking page shows nothing.
 OK    expected Damage   got Damage      The mug has a crack.
 OK    expected Damage   got Damage      The kettle does not turn on.
 OK    expected Payment  got Payment     I was charged twice.
 OK    expected Payment  got Payment     Please send me an invoice.
 Score with qwen2.5:3b: 6 of 6
```

Run this after each change of the prompt or the model. Six cases are enough to learn the idea. A real set has many more, and includes difficult cases.

## 5. Execution

The fast tests, after every change:

```powershell
dotnet test --filter Category!=Evaluation
```

```text
Passed!  - Failed:     0, Passed:    13, Skipped:     0, Total:    13 - AiTests.dll (net10.0)
```

The evaluation, before you publish a new prompt or model:

```powershell
dotnet test --filter Category=Evaluation
```

## 6. Expected Output

The fast tests always give the same result. The score of the evaluation depends on the model.

| What changed? | Run |
|---|---|
| C# code | Unit tests |
| Prompt or model | Unit tests and evaluation |
| A customer found a wrong answer | Add this case to the evaluation |

## 7. Verification

1. The fast tests pass without a running model. Try it with `docker stop learnpath-ollama`, and start it again afterwards.
2. You saw one test fail, and repaired it.
3. The evaluation prints a score.
4. **Try it.** Make the prompt in `TicketClassifier` worse by removing the three descriptions. What happens to the unit tests and to the score? (The unit tests stay green. Only the evaluation can see the difference.)
5. **Try it.** Write a test: a ticket with 10,000 characters must not be sent. It fails first. Then change the class.

**Key takeaways**

- Unit tests with a fake check your code. Evaluations check the quality.
- Compare properties, not exact sentences.
- Turn every reported mistake into a new test case.

You have finished Module 07.
