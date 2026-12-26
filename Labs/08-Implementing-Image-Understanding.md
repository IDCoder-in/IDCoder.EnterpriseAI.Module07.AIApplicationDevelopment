# Lab 08 – Implementing Image Understanding

## 1. Context

A packing-slip photo can answer a warehouse question that text alone cannot. **Image understanding** sends image bytes to a vision model and asks for the order ID.

OpenAI chat models can accept an image. A Groq-only setup uses the local Ollama vision model `moondream`, because this LearnPath uses Groq for text chat. The application still writes the same packing-slip image in both cases.

## 2. Goal

Create a .NET 10 console application named `ImageUnderstanding`.

When the application runs, it must:

- Write `packing-slip.bmp`
- Print a non-empty vision-model reply

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `moondream`
- PowerShell or another terminal

```powershell
dotnet --version
$env:OPENAI_API_KEY = "<your-openai-key>"
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull moondream
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module07\Lab08
cd C:\LearnPath\Module07\Lab08
dotnet new console -n ImageUnderstanding -f net10.0
cd ImageUnderstanding
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;
using OpenAI.Chat;

Directory.CreateDirectory("output");
string imagePath = Path.Combine("output", "packing-slip.bmp");
await File.WriteAllBytesAsync(imagePath, CreateBitmap());
byte[] imageBytes = await File.ReadAllBytesAsync(imagePath);

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
if (!string.IsNullOrWhiteSpace(openAiKey))
{
    ChatClient client = new("gpt-4.1-mini", openAiKey);
    ChatCompletion completion = await client.CompleteChatAsync(
    [
        new UserChatMessage(
            ChatMessageContentPart.CreateTextPart("Read the order ID in this packing slip image."),
            ChatMessageContentPart.CreateImagePart(BinaryData.FromBytes(imageBytes), "image/bmp"))
    ]);
    Console.WriteLine($"Vision: {completion.Content[0].Text}");
    return;
}

string imageBase64 = Convert.ToBase64String(imageBytes);
HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
var request = new
{
    model = "moondream",
    stream = false,
    messages = new[]
    {
        new
        {
            role = "user",
            content = "Read the order ID in this packing slip image.",
            images = new[] { imageBase64 }
        }
    }
};
using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
response.EnsureSuccessStatusCode();
using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
Console.WriteLine($"Vision: {document.RootElement.GetProperty("message").GetProperty("content").GetString()?.Trim()}");

static byte[] CreateBitmap()
{
    const int width = 220;
    const int height = 48;
    int rowSize = ((width * 3 + 3) / 4) * 4;
    int pixelSize = rowSize * height;
    byte[] bmp = new byte[54 + pixelSize];
    bmp[0] = (byte)'B';
    bmp[1] = (byte)'M';
    BitConverter.GetBytes(bmp.Length).CopyTo(bmp, 2);
    BitConverter.GetBytes(54).CopyTo(bmp, 10);
    BitConverter.GetBytes(40).CopyTo(bmp, 14);
    BitConverter.GetBytes(width).CopyTo(bmp, 18);
    BitConverter.GetBytes(height).CopyTo(bmp, 22);
    BitConverter.GetBytes((short)1).CopyTo(bmp, 26);
    BitConverter.GetBytes((short)24).CopyTo(bmp, 28);
    BitConverter.GetBytes(pixelSize).CopyTo(bmp, 34);

    for (int i = 54; i < bmp.Length; i++)
    {
        bmp[i] = 255;
    }

    DrawText(bmp, rowSize, height, 12, 16, "ORD-1001");
    return bmp;
}

static void DrawText(byte[] bmp, int rowSize, int height, int startX, int startY, string text)
{
    Dictionary<char, string[]> glyphs = new()
    {
        ['O'] = ["01110", "10001", "10001", "10001", "01110"],
        ['R'] = ["11110", "10001", "11110", "10100", "10010"],
        ['D'] = ["11110", "10001", "10001", "10001", "11110"],
        ['-'] = ["00000", "00000", "11111", "00000", "00000"],
        ['0'] = ["01110", "10001", "10001", "10001", "01110"],
        ['1'] = ["00100", "01100", "00100", "00100", "01110"]
    };

    int cursor = startX;
    foreach (char ch in text)
    {
        string[] glyph = glyphs[ch];
        for (int row = 0; row < glyph.Length; row++)
        {
            for (int col = 0; col < glyph[row].Length; col++)
            {
                if (glyph[row][col] != '1')
                {
                    continue;
                }

                for (int dy = 0; dy < 3; dy++)
                {
                    for (int dx = 0; dx < 3; dx++)
                    {
                        int x = cursor + col * 3 + dx;
                        int y = startY + row * 3 + dy;
                        int bmpY = height - 1 - y;
                        int offset = 54 + bmpY * rowSize + x * 3;
                        bmp[offset] = 0;
                        bmp[offset + 1] = 0;
                        bmp[offset + 2] = 0;
                    }
                }
            }
        }

        cursor += 18;
    }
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

The vision reply varies and must be non-empty. `output\packing-slip.bmp` must exist.

## 7. Verification

1. Confirm `output\packing-slip.bmp` exists.
2. Confirm the vision reply is not empty.
3. Delete the output folder and rerun. The application must recreate the image.
4. If `OPENAI_API_KEY` is not set, stop Ollama and rerun. The vision call must fail.
