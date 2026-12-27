# Lab 08 – Implementing Image Understanding

## 1. Context

A packing-slip photo can answer a warehouse question that text alone cannot. **Image understanding** sends image bytes to a vision model and asks for the order ID. Northwind Retail prints `ORD-1001`. Contoso Cafe prints `ORD-1002`.

OpenAI chat models can accept an image. A Groq-only setup uses the local Ollama vision model `moondream`, because this LearnPath uses Groq for text chat. Groq is text-only.

## 2. Goal

Create a .NET 10 Web API named `ImageUnderstandingApi` that listens on `http://localhost:5407`.

When the API is running:

- The API writes `packing-slip-1001.bmp` and `packing-slip-1002.bmp`
- `POST /api/vision` for `PACK-1001` returns a non-empty vision reply
- `POST /api/vision` for Contoso Cafe slip `PACK-1002` returns a non-empty vision reply
- An empty question returns HTTP 400
- Missing image `PACK-MISSING` returns HTTP 404

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `moondream`
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull moondream
$env:OPENAI_API_KEY = "<your-openai-key>"
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull moondream
```

This lab is self-contained. Set `OPENAI_API_KEY` only when you want hosted vision. Otherwise the API calls Ollama `moondream`.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module07\Lab08
cd C:\LearnPath\Module07\Lab08
dotnet new webapi -n ImageUnderstandingApi -f net10.0 --use-controllers
cd ImageUnderstandingApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\ImageUnderstandingApi.http
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Create the packing-slip writer and vision service

Create `Services\PackingSlipImages.cs`:

```csharp
namespace ImageUnderstandingApi.Services;

public static class PackingSlipImages
{
    public static readonly Dictionary<string, string> Slips = new(StringComparer.OrdinalIgnoreCase)
    {
        ["PACK-1001"] = "ORD-1001",
        ["PACK-1002"] = "ORD-1002"
    };

    public static async Task WriteAllAsync()
    {
        Directory.CreateDirectory("output");
        foreach ((string imageId, string orderId) in Slips)
        {
            string path = Path.Combine("output", $"packing-slip-{orderId[^4..]}.bmp");
            await File.WriteAllBytesAsync(path, CreateBitmap(orderId));
        }
    }

    public static string? PathFor(string imageId)
    {
        if (!Slips.TryGetValue(imageId, out string? orderId))
        {
            return null;
        }

        return Path.Combine("output", $"packing-slip-{orderId[^4..]}.bmp");
    }

    public static byte[] CreateBitmap(string text)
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

        DrawText(bmp, rowSize, height, 12, 16, text);
        return bmp;
    }

    private static void DrawText(byte[] bmp, int rowSize, int height, int startX, int startY, string text)
    {
        Dictionary<char, string[]> glyphs = new()
        {
            ['O'] = ["01110", "10001", "10001", "10001", "01110"],
            ['R'] = ["11110", "10001", "11110", "10100", "10010"],
            ['D'] = ["11110", "10001", "10001", "10001", "11110"],
            ['-'] = ["00000", "00000", "11111", "00000", "00000"],
            ['0'] = ["01110", "10001", "10001", "10001", "01110"],
            ['1'] = ["00100", "01100", "00100", "00100", "01110"],
            ['2'] = ["11110", "00001", "01110", "10000", "11111"]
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
}
```

Create `Services\VisionService.cs`:

```csharp
using System.Text;
using System.Text.Json;
using Microsoft.Extensions.AI;
using OpenAI.Chat;

namespace ImageUnderstandingApi.Services;

public sealed class VisionService
{
    public async Task<(string Provider, string Reply)> ReadAsync(byte[] imageBytes, string question, CancellationToken cancellationToken)
    {
        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
        {
            IChatClient client = new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
            ChatMessage message = new(ChatRole.User,
            [
                new TextContent(question),
                new DataContent(imageBytes, "image/bmp")
            ]);
            ChatResponse response = await client.GetResponseAsync([message], cancellationToken: cancellationToken);
            return ("OpenAI", response.Text ?? string.Empty);
        }

        string imageBase64 = Convert.ToBase64String(imageBytes);
        using HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
        var request = new
        {
            model = "moondream",
            stream = false,
            messages = new[]
            {
                new
                {
                    role = "user",
                    content = question,
                    images = new[] { imageBase64 }
                }
            }
        };
        using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
        using HttpResponseMessage response = await http.PostAsync("/api/chat", content, cancellationToken);
        response.EnsureSuccessStatusCode();
        using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync(cancellationToken));
        string reply = document.RootElement.GetProperty("message").GetProperty("content").GetString()?.Trim() ?? string.Empty;
        return ("Ollama", reply);
    }
}
```

### Step 3 – Register services

Replace `Program.cs`:

```csharp
using ImageUnderstandingApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSingleton<VisionService>();

var app = builder.Build();
await PackingSlipImages.WriteAllAsync();
app.MapControllers();
app.Run();
```

### Step 4 – Create the vision endpoint

Create `Models\VisionRequest.cs`:

```csharp
namespace ImageUnderstandingApi.Models;

public sealed record VisionRequest(string ImageId, string Question);
```

Create `Controllers\VisionController.cs`:

```csharp
using ImageUnderstandingApi.Models;
using ImageUnderstandingApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace ImageUnderstandingApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class VisionController(VisionService vision) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(VisionRequest request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { message = "Question is required." });
        }

        if (string.IsNullOrWhiteSpace(request.ImageId))
        {
            return BadRequest(new { message = "ImageId is required." });
        }

        string? path = PackingSlipImages.PathFor(request.ImageId.Trim());
        if (path is null || !File.Exists(path))
        {
            return NotFound(new { message = $"Image {request.ImageId} was not found." });
        }

        byte[] imageBytes = await File.ReadAllBytesAsync(path, cancellationToken);
        (string provider, string reply) = await vision.ReadAsync(imageBytes, request.Question, cancellationToken);
        return Ok(new
        {
            imageId = request.ImageId,
            expectedOrderId = PackingSlipImages.Slips[request.ImageId.Trim()],
            provider,
            reply
        });
    }
}
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5407
```

Wait until the API is listening. Confirm the files exist:

```powershell
dir C:\LearnPath\Module07\Lab08\ImageUnderstandingApi\output
```

In a second terminal:

```powershell
cd C:\LearnPath\Module07\Lab08\ImageUnderstandingApi
```

Create `pack-1001.json`:

```json
{ "imageId": "PACK-1001", "question": "Read the order ID in this packing slip image." }
```

Create `pack-1002.json`:

```json
{ "imageId": "PACK-1002", "question": "Read the Contoso Cafe order ID in this packing slip image." }
```

Create `empty.json`:

```json
{ "imageId": "PACK-1001", "question": "" }
```

Create `missing.json`:

```json
{ "imageId": "PACK-MISSING", "question": "Read the order ID in this packing slip image." }
```

```powershell
curl.exe -i -X POST http://localhost:5407/api/vision -H "Content-Type: application/json" --data-binary "@pack-1001.json"
curl.exe -i -X POST http://localhost:5407/api/vision -H "Content-Type: application/json" --data-binary "@pack-1002.json"
curl.exe -i -X POST http://localhost:5407/api/vision -H "Content-Type: application/json" --data-binary "@empty.json"
curl.exe -i -X POST http://localhost:5407/api/vision -H "Content-Type: application/json" --data-binary "@missing.json"
```

## 6. Expected Output

`output\packing-slip-1001.bmp` and `output\packing-slip-1002.bmp` must exist. Both vision replies vary and must be non-empty. The JSON includes `expectedOrderId` `ORD-1001` or `ORD-1002` and provider `OpenAI` or `Ollama`. The empty question must return HTTP 400. Missing image `PACK-MISSING` must return HTTP 404.

## 7. Verification

1. Confirm both packing-slip images exist.
2. Confirm both vision replies are not empty.
3. Confirm the empty question returns HTTP 400.
4. Confirm missing image `PACK-MISSING` returns HTTP 404.
5. Confirm Groq is not used for vision. Use OpenAI or Ollama `moondream`.
