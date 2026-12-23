<div align="center">

<img src="https://raw.githubusercontent.com/wiroai/Swift-QuickStart/main/.github/assets/wiro-logo.png" alt="Wiro AI" width="240">

# WiroKit for iOS: Swift SDK for the Wiro AI API

Run image, video, audio and LLM models from iOS apps in Swift with the Wiro AI API: typed requests, live task tracking and file uploads.

[![SwiftPM](https://img.shields.io/github/v/release/wiroai/Swift-QuickStart?style=for-the-badge&color=111111&label=SwiftPM&logo=swift&logoColor=white)](https://github.com/wiroai/Swift-QuickStart/releases) [![Swift 6.0+](https://img.shields.io/badge/Swift-6.0%2B-111111?style=for-the-badge&color=111111&logo=swift&logoColor=white)](https://swift.org) [![iOS 17+](https://img.shields.io/badge/iOS-17%2B-111111?style=for-the-badge&color=111111&logo=apple&logoColor=white)](https://developer.apple.com/ios/) [![CI](https://img.shields.io/github/actions/workflow/status/wiroai/Swift-QuickStart/ci.yml?branch=main&style=for-the-badge&color=111111&label=CI&logo=githubactions&logoColor=white)](https://github.com/wiroai/Swift-QuickStart/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-111111?style=for-the-badge&color=111111)](LICENSE)

[Website](https://wiro.ai) · [Models](https://wiro.ai/models) · [Docs](https://wiro.ai/docs/code-examples) · [Dashboard](https://wiro.ai/panel)

</div>

WiroKit is the official Swift package for calling the [Wiro AI](https://wiro.ai)
model API from iOS 17+ apps. It runs any model in the Wiro AI catalog, through
typed request factories for popular image, video and music models or through
`Wiro.model` with a parameter map, and follows each task by polling or over a
WebSocket until the outputs are ready. It is written in Swift 6 with
async/await and has no third-party dependencies.

## Features

- Typed request factories for popular image, video, and audio models
- Dynamic model requests with `Wiro.model("owner/project", parameters:)`
- Model search, explore, and schema validation
- `subscribe` / `run` / `subscribeStream` task lifecycle APIs
- Automatic file uploads for device-local inputs
- Polling and WebSocket task tracking
- Task cancel / kill
- Retry with exponential backoff, timeouts, and structured logging
- API key, HMAC signature, and proxy authentication
- Zero third-party dependencies (Foundation, URLSession, CryptoKit)

## Requirements

- iOS 17.0+
- Swift 6 (Xcode 16 or later)
- A [Wiro AI project and API key](https://wiro.ai/panel/project/new)

## Installation

### Swift Package Manager

Add WiroKit to your `Package.swift`:

```swift
dependencies: [
    .package(
        url: "https://github.com/wiroai/Swift-QuickStart.git",
        from: "0.1.1"
    ),
],
```

Or in Xcode choose **File > Add Package Dependencies...** and enter the
repository URL, then link the `WiroKit` product.

## Quick start

```swift
import WiroKit

let client = try WiroClient(apiKey: "your-api-key")

let result = try await client.subscribe(
    Wiro.flux2Pro(
        prompt: "A cinematic mountain lake",
        width: 1024,
        height: 1024
    )
)

switch result {
case .success(let task):
    print(task.outputs.first?.url as Any)
case .failure(_, let reason):
    print("Failed:", reason)
}
```

> **Mobile tip:** Prefer `WiroClient(proxyURL:headers:)` in shipped apps so
> long-lived API secrets never ship inside the binary.

## Authentication

### API key

```swift
let client = try WiroClient(apiKey: "your-api-key")
```

### API key + HMAC signature

```swift
let client = try WiroClient(
    apiKey: "your-api-key",
    apiSecret: "your-api-secret"
)
```

Signature mode sends `x-api-key`, `x-nonce`, and an HMAC-SHA256
`x-signature` header. The configured credentials must match the
authentication type selected for the Wiro AI project.

### Proxy (recommended for production)

```swift
let client = try WiroClient(
    proxyURL: URL(string: "https://api.myapp.com/wiro/v1")!,
    headers: ["Authorization": "Bearer \(sessionToken)"]
)
```

Your backend attaches Wiro AI credentials server-side. The SDK never stores an
API key in proxy mode. Task WebSocket streams still connect directly to
Wiro AI because they authenticate with per-task tokens.

## Which call do I need?

| I want to... | Call |
| --- | --- |
| Generate with a supported model | `client.subscribe(Wiro.flux2Pro(...))` |
| Run any other model | `client.subscribe(Wiro.model("owner/project", parameters: [...]))` |
| Fire-and-forget then wait | `run` / `runModel`, then `waitForTask` |
| Stream live status updates | `subscribeStream(...)` |
| Find a model | `searchModels(search:)` / `explore()` |
| Inspect parameters | `getModelSchema(...)`, then `schema.validate(...)` |
| Send device bytes | `WiroFileInput.data(bytes, fileName: "photo.png")` |
| Send a hosted file | `WiroFileInput.url(url)` |
| Stop work | Cancel the Swift `Task`, or `cancelTask` / `killTask` |

## Typed and dynamic requests

Typed factories check required parameters and select options at compile
time, and throw `WiroError.validation` when a value is out of range. Type
`Wiro.` in Xcode to list them.

| Category | Models |
| --- | --- |
| Image | FLUX.2 Pro, GPT Image 2.6 Sunburst, Nano Banana Pro, Seedream v4, Grok Imagine Image |
| Video | Runway Gen-4.5, Seedance 2.0, Kling V3, Veo 3.1, Hailuo 2.3 Fast, Grok Imagine Video |
| Music | Lyria 3 |

```swift
// Typed
let request = try Wiro.flux2Pro(
    prompt: "Sunset over the bay",
    width: 1024,
    height: 1024
)

// Dynamic
let dynamic = try Wiro.model(
    "black-forest-labs/flux-2-pro",
    parameters: [
        "prompt": "Sunset over the bay",
        "width": 1024,
        "height": 1024,
    ]
)
```

Read the accepted parameters before running a model:

```swift
let schema = try await client.getModelSchema(
    WiroModelID(parsing: "google/veo3-1")!
)
let problems = schema.validate([
    "prompt": "A cinematic mountain lake",
    "durationSeconds": "4",
])
```

`validate` returns human-readable problems and an empty array when the
parameters satisfy the schema: a missing required value, an option the model
does not have, or a number outside its limits. `schema.parameters` carries each
setting's default, limits and options.

## What a run costs

Before a run, `schema.model.dynamicPrice` holds the model's price rows as JSON
text ([format](https://wiro.ai/docs/pricing)). `approximateCost` is `0` for a
model that has price rows. These are list prices: `schema.model.discount` is the
percent that comes off, and at `100` the run is free.

After a run, `task.chargedCost` is what your wallet paid, and `0` for a free,
failed or cancelled run. It is `nil` until the charge is booked, a second or two
after the run ends, so read the task again:

```swift
try await Task.sleep(for: .seconds(2))
let task = try await client.getTask(token) // run.taskToken
print(task.chargedCost as Any)
```

`task.totalCost` is the list price, also on a failed run.

## Polling and WebSocket tracking

Polling is the default tracking mode:

```swift
let result = try await client.subscribe(
    Wiro.flux2Pro(prompt: "A cinematic mountain lake"),
    onUpdate: { update in
        print(update.status as Any)
    }
)
```

Use WebSocket tracking for realtime events:

```swift
let result = try await client.subscribe(
    Wiro.flux2Pro(prompt: "A cinematic mountain lake"),
    trackingMode: .webSocket
)
```

Use `subscribeStream` when a `for try await` loop is more convenient than a
callback:

```swift
for try await update in try await client.subscribeStream(
    Wiro.flux2Pro(prompt: "A cinematic mountain lake")
) {
    print(update.status as Any)
}
```

WebSocket tracking falls back to polling when the socket closes before a
terminal event. To manage submission and tracking separately:

```swift
let run = try await client.run(
    Wiro.flux2Pro(prompt: "A cinematic mountain lake")
)
guard let token = run.taskToken else { return }
let task = try await client.waitForTask(token)
```

## Uploads

File parameters take `WiroFileInput` values. Unresolved file inputs are
uploaded automatically before `/Run`.

```swift
// Device-local bytes
let input = WiroFileInput.data(imageData, fileName: "photo.png")

// Already-hosted file
let hosted = WiroFileInput.url(
    URL(string: "https://example.com/photo.png")!
)

let result = try await client.subscribe(
    Wiro.model("owner/project", parameters: ["image": .fileInput(input)])
)
```

To manage uploads yourself, call `uploadFile(_:fileName:)` for in-memory
bytes, or `uploadFile(at:fileName:)` to stream a local file from disk
without loading it fully into memory:

```swift
let upload = try await client.uploadFile(imageData, fileName: "photo.png")
let url = upload.files.first?.url
```

## Task cancellation and lifecycle

- Cancel the Swift `Task` that awaits a call to stop local work
  immediately; the SDK surfaces `WiroError.cancelled`.
- Call `cancelTask(taskID)` when a queued task id is known.
- Call `killTask(token)` or `killTask(taskID)` to stop a remote worker.
- Tie tracking to the owning view or model lifetime so navigation does not
  leak work. Do not auto-restart a billable run after a relaunch unless the
  user explicitly taps Generate again.

Model runs and file uploads are never retried automatically because they can
create duplicate billable work. Retries apply to read-like operations such as
model and task lookup, and rate-limit retries respect `Retry-After`.

## Errors

```swift
do {
    _ = try await client.explore()
} catch let error as WiroError {
    switch error {
    case .apiResult(let message, let code, _, _):
        print(code as Any, message)
    case .authentication:
        break
    case .validation, .schemaValidation:
        break
    case .rateLimited(_, _, let retryAfter, _):
        print(retryAfter as Any)
    case .network, .webSocket, .timedOut:
        break
    case .cancelled:
        break
    case .unknownAPI(let message, let statusCode, _):
        print(statusCode, message)
    }
}
```

The Wiro AI API can report application-level failures with HTTP 2xx and
`"result": false`. Those responses surface as `WiroError.apiResult`.

## Security guidance

- Ship App Store builds in proxy mode.
- Never log API keys, secrets, proxy tokens, or raw response bodies.
- Error descriptions exclude credentials, headers, and request bodies; use
  `responseBody` only for local diagnostics.
- Do not commit credentials to the repository.

## Example app

```bash
open Example/WiroExample.xcodeproj
```

Configure an API key or proxy URL in **Settings**, enter a prompt, and tap
**Generate**. See [`Example/README.md`](Example/README.md).

## Agent skill

This repository includes an agent skill, `wiro-swift`, in [`skills/wiro-swift/SKILL.md`](./skills/wiro-swift/SKILL.md). It shows coding agents such as Claude Code, Codex and Cursor how to use WiroKit in iOS apps. Add it to your agent with:

```bash
npx skills add wiroai/Swift-QuickStart --skill wiro-swift
```

## Documentation

- Product docs: [https://wiro.ai/docs](https://wiro.ai/docs)
- Available models: [https://wiro.ai/models](https://wiro.ai/models)
- DocC catalog: `Sources/WiroKit/WiroKit.docc`
- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- Security policy: [`SECURITY.md`](SECURITY.md)
- Contributing guide: [`CONTRIBUTING.md`](CONTRIBUTING.md)

## Development

```bash
xcodebuild test -scheme WiroKit \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -enableCodeCoverage YES

xcodebuild docbuild -scheme WiroKit \
  -destination 'generic/platform=iOS'

xcodebuild build -project Example/WiroExample.xcodeproj \
  -scheme WiroExample \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  CODE_SIGNING_ALLOWED=NO
```

## More from Wiro AI

| Repository | What it is |
| --- | --- |
| [Wiro-MCP](https://github.com/wiroai/Wiro-MCP) | Official MCP server for Wiro AI, [`@wiro-ai/wiro-mcp` on npm](https://www.npmjs.com/package/@wiro-ai/wiro-mcp) |
| [Wiro-Agent-Connectors](https://github.com/wiroai/Wiro-Agent-Connectors) | MCP connectors for Gmail, Shopify, YouTube, Notion and other services without an official MCP server, [`@wiro-ai/wiro-agent-connectors` on npm](https://www.npmjs.com/package/@wiro-ai/wiro-agent-connectors) |
| [Wiro-LLM](https://github.com/wiroai/Wiro-LLM) | Vercel AI SDK provider for chat, images, speech, transcription and video, [`@wiro-ai/wiro-llm` on npm](https://www.npmjs.com/package/@wiro-ai/wiro-llm) |
| [Wiro-Chromium-Extension](https://github.com/wiroai/Wiro-Chromium-Extension) | Wiro AI extension for Chrome, Edge, Opera and Brave |
| [Wiro-Firefox-Extension](https://github.com/wiroai/Wiro-Firefox-Extension) | Wiro AI add-on for Firefox |
| [Wiro-Safari-Extension](https://github.com/wiroai/Wiro-Safari-Extension) | Wiro AI extension for Safari on the Mac |
| [Wiro-Plugin](https://github.com/wiroai/Wiro-Plugin) | Wiro AI plugin for Cursor, Claude Code, Gemini CLI, Devin, Antigravity and Kiro |
| [Wiro-Skills](https://github.com/wiroai/Wiro-Skills) | Agent skills for images, image edits, video, music, speech, transcripts, 3D and model search |
| [Kotlin-QuickStart](https://github.com/wiroai/Kotlin-QuickStart) | WiroKit, the Wiro AI SDK for Android |
| [Dart-QuickStart](https://github.com/wiroai/Dart-QuickStart) | Wiro AI SDK for Dart and Flutter, [`wiro` on pub.dev](https://pub.dev/packages/wiro) |
| [ReactNative-QuickStart](https://github.com/wiroai/ReactNative-QuickStart) | Wiro AI SDK for React Native and Expo, [`@wiro-ai/wiro-react-native` on npm](https://www.npmjs.com/package/@wiro-ai/wiro-react-native) |
| [Swift-Realtime](https://github.com/wiroai/Swift-Realtime) | Realtime voice AI example for iOS |
| [Kotlin-Realtime](https://github.com/wiroai/Kotlin-Realtime) | Realtime voice AI example for Android |
| [Dart-Realtime](https://github.com/wiroai/Dart-Realtime) | Realtime voice AI example for Flutter |
| [ReactNative-Realtime](https://github.com/wiroai/ReactNative-Realtime) | Realtime voice AI example for React Native |
| [n8n-nodes-wiro](https://github.com/wiroai/n8n-nodes-wiro) | One Wiro AI node for n8n with a searchable model picker, [`@wiro-ai/n8n-nodes-wiro` on npm](https://www.npmjs.com/package/@wiro-ai/n8n-nodes-wiro) |
| [Wiro-Dify-Plugin](https://github.com/wiroai/Wiro-Dify-Plugin) | Wiro AI plugins for Dify: the LLM gateway as a model provider, plus image, video, speech and music tools |
| [Wiro-ComfyUI](https://github.com/wiroai/Wiro-ComfyUI) | Wiro AI nodes for ComfyUI |
| [Wiro-Hermes](https://github.com/wiroai/Wiro-Hermes) | Wiro AI plugins for Hermes Agent: image, video, audio and 3D tools, plus the LLM gateway as a model provider |
| [Wiro-Zed](https://github.com/wiroai/Wiro-Zed) | Wiro AI MCP server extension for Zed |
| [Wiro-Action](https://github.com/wiroai/Wiro-Action) | GitHub Action for Wiro AI models and the LLM gateway, [on the GitHub Marketplace](https://github.com/marketplace/actions/wiro-ai-action) |
| [Wiro-Raycast](https://github.com/wiroai/Wiro-Raycast) | Wiro AI extension for Raycast: image and video generation, LLM chat and model search |
| [Wiro-WordPress](https://github.com/wiroai/Wiro-WordPress) | Wiro AI plugin for WordPress: featured images, image edits, alt text, narration and SEO suggestions |
| [Wiro-Obsidian](https://github.com/wiroai/Wiro-Obsidian) | Wiro AI plugin for Obsidian: images, video, speech, music, transcription and text tools |
| [Wiro-Blender](https://github.com/wiroai/Wiro-Blender) | Wiro AI add-on for Blender: text to 3D, image to 3D and textures |
| [Wiro-Figma](https://github.com/wiroai/Wiro-Figma) | Wiro AI plugin for Figma: images, vectors, image edits and text |
| [Wiro-Next-Starter](https://github.com/wiroai/Wiro-Next-Starter) | Next.js starter for Wiro AI: Playground, image, video and audio tools, and LLM chat, ready for Vercel and Railway |
| [Wiro-Docs](https://github.com/wiroai/Wiro-Docs) | Source of the Wiro AI API docs |
| [wiroai.github.io](https://wiroai.github.io) | Every open-source project from Wiro AI on one page, with a page for each repository |

[Website](https://wiro.ai) · [Models](https://wiro.ai/models) · [Docs](https://wiro.ai/docs) · [X](https://x.com/wiroai)

## License

MIT. See [LICENSE](LICENSE).

<div align="center">

<img src="https://wiro.ai/images/koala/accent-heavy-koala.png" alt="Wiro AI koala mascot" width="80">

</div>
