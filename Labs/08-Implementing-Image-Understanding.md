# Lab 08 – Implementing Image Understanding

## 1. Context

Customers send photos: a broken mug, a label, a receipt. **Image understanding** turns such a picture into information that a program can use.

> **Concept – a witness and a clerk.** A witness says freely what they saw. A clerk then fills in a form with it. Small vision models are good witnesses but poor clerks: they describe well and fail at strict forms. So this lab uses **two steps**: a vision model *describes*, and a text model *fills in the form*.

```text
image ─▶ vision model ─▶ description ─▶ text model ─▶ C# object ─▶ your rules
         (the witness)                  (the clerk)
```

A strong hosted vision model can do both steps in one call.

## 2. Goal

- Get a description, and see the limits of narrow questions.
- Turn a description into typed data.
- Make images smaller before you send them.
- Compare what the model saw with what you expect.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- Local Ollama with a vision model and a text model (free, used for the outputs in this lab), or an OpenAI API key

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama   # first time only
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull moondream
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

Without a GPU, one image takes about half a minute. With `OPENAI_API_KEY` set, the lab uses `gpt-4.1-mini` for images, and the answers are much better. This lab stands alone.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab08
cd C:\LearnPath\Module07\Lab08
dotnet new console -n ImageUnderstanding -f net10.0
cd ImageUnderstanding
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package SkiaSharp --version 3.119.1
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

**Create:** `Vision.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Vision
{
    private static readonly IChatClient Client = Create();

    // One message with two parts: the text and the picture.
    public static async Task<string> AskAsync(string question, byte[] png)
    {
        ChatMessage message = new(ChatRole.User, [new TextContent(question), new DataContent(png, "image/png")]);
        ChatResponse r = await Client.GetResponseAsync([message], new ChatOptions { MaxOutputTokens = 60, Temperature = 0.1f });
        return r.Text.Trim().ReplaceLineEndings(" ");
    }

    private static IChatClient Create()
    {
        string? key = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(key))
            return new OpenAIClient(key).GetChatClient("gpt-4.1-mini").AsIChatClient();
        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1"), NetworkTimeout = TimeSpan.FromMinutes(4) };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local).GetChatClient("moondream").AsIChatClient();
    }
}
```

**Create:** `Pictures.cs`

```csharp
using SkiaSharp;

// Draws simple test pictures, so that we know the correct answer.
public static class Pictures
{
    public static byte[] Shape(string shape, SKColor color, int size = 300)
    {
        using SKBitmap bitmap = new(size, size);
        using SKCanvas canvas = new(bitmap);
        using SKPaint paint = new() { Color = color, IsAntialias = true };
        canvas.Clear(SKColors.White);
        if (shape == "circle") canvas.DrawCircle(size / 2f, size / 2f, size / 3f, paint);
        else canvas.DrawRect(size / 4f, size / 4f, size / 2f, size / 2f, paint);
        using SKData png = bitmap.Encode(SKEncodedImageFormat.Png, 100);
        return png.ToArray();
    }
}
```

### Step 2 – Open and narrow questions

**Create:** `Questions.cs`

```csharp
using SkiaSharp;

public static class Questions
{
    public static async Task RunAsync()
    {
        byte[] picture = Pictures.Shape("square", SKColors.Red);
        foreach (string question in new[] { "Describe this image.", "What color is the square?" })
        {
            string answer = await Vision.AskAsync(question, picture);
            Console.WriteLine($"{question}\n   {(answer.Length == 0 ? "(empty answer)" : answer)}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Questions.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Describe this image.
   The image features a square, red square, or square-like shape, which is the main focus. It is placed in the center of the frame, drawing attention to its bold color and geometric form. The background of the image is white, which contrasts with the red square and makes it stand

What color is the square?
   The image features a square-shaped red object, which appears to be a square-shaped red square. The square is the main focus of the image, and it is placed in the center. The background is white, which contrasts with the red color of the square and makes it stand out.
```

**Read the output.** We asked a question that needs one word, and got a whole description. The tiny model describes, whatever you ask. When we prepared this lab, the same kind of question sometimes even returned an **empty** text, without any error. So **always check for an empty answer**, and test your questions with the model that you will really use.

### Step 3 – From description to data

> **Concept.** The second model never sees the image. It works only with the description. So an error of the witness is copied into the form.

**Create:** `ToData.cs`

```csharp
using Microsoft.Extensions.AI;
using SkiaSharp;

public sealed record SeenObject(string Color, string Shape);

public static class ToData
{
    public static async Task<(string Description, SeenObject? Data)> ReadAsync(byte[] picture)
    {
        string description = await Vision.AskAsync("Describe this image.", picture);
        if (description.Length == 0) return ("", null);               // nothing seen: do not invent data

        ChatResponse<SeenObject> r = await Ai.Chat.GetResponseAsync<SeenObject>(
            $"From this image description, extract the color and the shape (circle or square) of the main object, not of the background. One word each, lower case.\n\nDescription: {description}", Ai.Options());
        return (description, r.TryGetResult(out SeenObject? data) ? data : null);
    }

    public static async Task RunAsync()
    {
        foreach (var (label, picture) in new[]
        {
            ("red square", Pictures.Shape("square", SKColors.Red)),
            ("blue circle", Pictures.Shape("circle", SKColors.Blue))
        })
        {
            var (description, data) = await ReadAsync(picture);
            Console.WriteLine($"real   : {label}\nwitness: {description}\nform   : color={data?.Color ?? "-"}, shape={data?.Shape ?? "-"}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ToData.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
real   : red square
witness: The image features a square-shaped red square that is the main focus. The square is slightly tilted to the left, giving it a unique appearance. The background of the image is white, which contrasts with the red square and makes it stand out. The square is the only object in the image
form   : color=red, shape=square

real   : blue circle
witness: The image features a large blue circle that is the main focus. The circle is outlined in white, making it stand out against the white background. The circle is the only object in the image, and it occupies most of the frame. The simplicity of the image, with the circle being the only
form   : color=blue, shape=circle
```

Compare the three lines for each picture. The witness may add details that are not there, for example a "slightly tilted" square. The form asks only for colour and shape, so these inventions disappear. The form is now something that a C# program can use in an `if`.

### Step 4 – Smaller images

> **Concept.** A phone photo often has 4000 × 3000 pixels. Models reduce large images anyway. If you resize first, you send less data, and with many hosted models you pay less. Do not go too small, or text in the image becomes unreadable.

**Create:** `Smaller.cs`

```csharp
using SkiaSharp;

public static class Smaller
{
    private static byte[] Resize(byte[] image, int longestSide)
    {
        using SKCodec codec = SKCodec.Create(new MemoryStream(image)) ?? throw new InvalidDataException("Not a readable image.");
        using SKBitmap original = SKBitmap.Decode(codec);
        double factor = Math.Min(1.0, (double)longestSide / Math.Max(original.Width, original.Height));   // never enlarge
        SKImageInfo size = new(Math.Max(1, (int)(original.Width * factor)), Math.Max(1, (int)(original.Height * factor)));
        using SKBitmap small = original.Resize(size, new SKSamplingOptions(SKCubicResampler.Mitchell));
        using SKData png = small.Encode(SKEncodedImageFormat.Png, 100);
        return png.ToArray();
    }

    private static string Info(byte[] image)
    {
        using SKBitmap b = SKBitmap.Decode(image);
        return $"{b.Width} x {b.Height}, {image.Length / 1024.0:0.0} KB";
    }

    public static Task RunAsync()
    {
        byte[] large = Pictures.Shape("circle", SKColors.Blue, 3000);
        Console.WriteLine($"original        : {Info(large)}");
        Console.WriteLine($"longest side 768: {Info(Resize(large, 768))}");
        byte[] tiny = Pictures.Shape("circle", SKColors.Blue, 200);
        Console.WriteLine($"small image     : {Info(tiny)} -> {Info(Resize(tiny, 768))} (not enlarged)");
        try { Resize("not an image"u8.ToArray(), 768); }
        catch (InvalidDataException ex) { Console.WriteLine($"text file       : {ex.Message}"); }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Smaller.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
original        : 3000 x 3000, 79.2 KB
longest side 768: 768 x 768, 10.8 KB
small image     : 200 x 200, 3.0 KB -> 200 x 200, 3.0 KB (not enlarged)
text file       : Not a readable image.
```

A real photo has many colours and is much larger than our simple drawing, so the saving there is greater. Resizing also proves that the file is a real image.

### Step 5 – Does the picture match?

> **Concept.** Do not let the model decide about money. Let it report **what it sees**. Your C# rule compares this with the order and decides about the next step.

**Create:** `MatchOrder.cs`

```csharp
using SkiaSharp;

public static class MatchOrder
{
    public static async Task RunAsync()
    {
        const string orderedColor = "red";
        foreach (var (label, picture) in new[]
        {
            ("customer sends a red item", Pictures.Shape("square", SKColors.Red)),
            ("customer sends a green item", Pictures.Shape("square", SKColors.Green))
        })
        {
            var (_, data) = await ToData.ReadAsync(picture);
            string decision = data is null ? "no information, a person must look at the photo"
                : data.Color.Contains(orderedColor, StringComparison.OrdinalIgnoreCase) ? "matches the order"
                : $"saw '{data.Color}', ordered '{orderedColor}': a person must look at the photo";
            Console.WriteLine($"{label}: {decision}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await MatchOrder.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
customer sends a red item: matches the order
customer sends a green item: saw 'green', ordered 'red': a person must look at the photo
```

In every unclear case, the result is "a person must look", and never "refused".

> **Privacy.** Photos often show more than intended: faces, addresses, screens, and in the file data even the place where the photo was taken. Resizing as in Step 4 creates a new file without this hidden data. Ask only for the photos that you need, and delete them afterwards.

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

if (only is "all" or "1") await Questions.RunAsync();
if (only is "all" or "2") await ToData.RunAsync();
if (only is "all" or "3") await Smaller.RunAsync();
if (only is "all" or "4") await MatchOrder.RunAsync();
```

## 6. Expected Output

Part 3 has fixed pixel sizes. Parts 1, 2 and 4 depend on the model, and the tiny model makes mistakes.

| Step | Typical error | Protection |
|---|---|---|
| Upload | Not an image, too large | Decode and resize |
| Description | Empty or invented | Check, better model |
| Form | Copies errors of the description | Compare with your data |
| Decision | Wrong refusal | A person looks at unclear cases |

## 7. Verification

1. Part 1: the open question returns a description.
2. Part 2: compare the form with the real shape and colour.
3. Part 3: the large image becomes 768 × 768, and the small one stays the same.
4. **Try it.** Load one of your own photos with `File.ReadAllBytesAsync`, resize it and describe it.
5. **Try it.** Print the word "BROKEN" on a picture. Does the model describe the object or repeat the word? (Text in an image can influence a model, like text in a prompt.)

**Key takeaways**

- Describe first, then structure.
- Check for empty answers, and resize before sending.
- The model reports, C# compares, and a person decides unclear cases.

Next: [Lab 09 – Implementing AI-Based Business Data Analysis](09-Implementing-AI-Based-Business-Data-Analysis.md)
