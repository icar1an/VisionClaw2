# DIY AI Smart Glasses: ESP32-S3 + VisionClaw2 Architecture Guide

## Target Hardware

- **Board:** [Waveshare ESP32-S3-AUDIO-Board](https://www.waveshare.com/esp32-s3-audio-board.htm) (~$16-25)
  - ESP32-S3 dual-core 240MHz, 8MB PSRAM, 16MB flash
  - ES8311 DAC (speaker) + ES7210 ADC (dual mic array, echo cancellation)
  - DVP camera interface, WiFi 802.11 b/g/n, BLE 5
  - 3.7V LiPo battery connector with charging circuit, MicroSD slot
- **Camera:** OV5640 (5MP, hardware JPEG compression, up to 2592x1944)
- **Framework:** ESP-IDF v5.4+ (required for ESP-ADF and ESP-SR)

---

## Part 1: How OpenClaw Works Today

### The Execute Tool

VisionClaw2 declares a single tool to Gemini called `execute`. It is the only way the AI can take action in the world:

```
Tool: execute
Description: "Your only way to take action. You have no memory, storage,
or ability to do anything on your own -- use this tool for everything:
sending messages, searching the web, adding to lists, setting reminders,
creating notes, research, drafts, scheduling, smart home control, app
interactions, or any request that goes beyond answering a question."

Parameters:
  task: string (required) — "Clear, detailed description of what to do.
  Include all relevant context: names, content, platforms, quantities, etc."

Behavior: BLOCKING (Gemini waits for the result before continuing)
```

Source: `samples/CameraAccess/CameraAccess/OpenClaw/ToolCallModels.swift:85-106`

### Full Request/Response Lifecycle

```
User speaks: "Order me a latte from this menu"
     │
     │  ──── Gemini Live WebSocket ────
     ▼
[1] Gemini sees camera frame + hears speech
    Decides to call the execute tool
    Sends WebSocket message:
    {
      "toolCall": {
        "functionCalls": [{
          "id": "call_abc123",
          "name": "execute",
          "args": {
            "task": "Order a latte from the coffee menu
                     shown in the camera image"
          }
        }]
      }
    }
     │
     ▼
[2] GeminiLiveService.handleMessage() parses the JSON
    Detects "toolCall" key
    Creates GeminiFunctionCall(id, name, args)
    Fires onToolCall callback
     │
     ▼
[3] GeminiSessionViewModel receives callback
    Iterates through functionCalls array
    Calls toolCallRouter.handleToolCall() for each
     │
     ▼
[4] ToolCallRouter.handleToolCall()
    - Extracts task string from call.args["task"]
    - Launches async Task
    - Stores task in inFlightTasks[callId] for cancellation support
    - Calls: bridge.delegateTask(task: taskDesc, toolName: "execute")
     │
     ▼
[5] OpenClawBridge.delegateTask()
    a. Appends {"role": "user", "content": task} to conversationHistory
    b. Trims history to last 20 messages (10 turns) if exceeded
    c. Constructs HTTP POST:

       POST /v1/chat/completions
       Host: {openClawHost}:{openClawPort}
       Authorization: Bearer {openClawGatewayToken}
       Content-Type: application/json
       x-openclaw-session-key: agent:main:glass:2026-03-08T14:30:00Z

       {
         "model": "openclaw",
         "messages": [
           {"role": "user", "content": "Order a latte from..."},
           ... (up to 20 messages of history)
         ],
         "stream": false
       }

    d. Sends request, waits up to 120 seconds
     │
     │  ──── HTTP to OpenClaw server ────
     ▼
[6] OpenClaw agent executes the task
    (web search, API calls, purchases, messaging, etc.)
    Returns standard OpenAI-compatible response:

    {
      "choices": [{
        "message": {
          "role": "assistant",
          "content": "I've placed your order for a latte.
                      Order #4521, estimated 5 minutes."
        }
      }]
    }
     │
     ▼
[7] OpenClawBridge parses response
    - Extracts choices[0].message.content
    - Appends {"role": "assistant", "content": result} to history
    - Returns ToolResult.success(content)
     │
     ▼
[8] ToolCallRouter builds toolResponse JSON:
    {
      "toolResponse": {
        "functionResponses": [{
          "id": "call_abc123",
          "name": "execute",
          "response": {
            "result": "I've placed your order for a latte..."
          }
        }]
      }
    }
    Sends via sendResponse callback
     │
     ▼
[9] GeminiLiveService.sendToolResponse()
    Queues on sendQueue (DispatchQueue, QoS: userInitiated)
    Serializes to JSON string
    Sends over WebSocket
     │
     │  ──── Gemini Live WebSocket ────
     ▼
[10] Gemini receives tool result
     Synthesizes audio response
     Speaks: "I've placed your order for a latte.
              Order number 4521, estimated 5 minutes."
```

### Key Design Decisions

**Single generic tool:** Instead of declaring many specific tools (search, order, message, etc.), VisionClaw2 uses one `execute` tool with a natural language task description. Gemini decides what to delegate and formulates the task. OpenClaw figures out how to do it.

**Conversation history:** The bridge maintains up to 20 messages (10 user + 10 assistant turns) and sends the full history with every request via the `x-openclaw-session-key` header. This lets OpenClaw reference previous context ("cancel my last order").

**No streaming:** `"stream": false` — the bridge waits for the complete response. No partial results, no progress updates.

**No retries:** Single attempt per tool call. Failure is returned directly to Gemini as `{"error": "..."}` and Gemini tells the user.

**Cancellation support:** Gemini can send `toolCallCancellation` messages with call IDs. The router cancels the corresponding Swift Task and skips sending the response.

### Source Files

| File | Lines | Purpose |
|------|-------|---------|
| `OpenClaw/OpenClawBridge.swift` | 142 | HTTP client, conversation history, session management |
| `OpenClaw/ToolCallRouter.swift` | 85 | Routes tool calls, manages in-flight tasks, builds responses |
| `OpenClaw/ToolCallModels.swift` | 107 | Data models, tool declarations, result types, UI status |

---

## Part 2: Latency Analysis for DIY Glasses

### Latency by Use Case

#### A. Direct Q&A — "What's on this menu?" (No Tool Call)

| Step | Time | Notes |
|------|------|-------|
| Button press + OV5640 JPEG capture | ~80ms | Hardware JPEG compression at QVGA/VGA |
| WiFi POST to Gemini REST (upload ~40KB) | ~200-500ms | Depends on network quality |
| Gemini processes image + generates text | **800-2000ms** | **Primary bottleneck** |
| Response JSON parsing | ~5ms | On ESP32 or phone |
| TTS synthesis (Google Cloud or local) | ~100-300ms | First word latency |
| Audio playback start | ~20ms | ES8311 DAC |
| **Total to first spoken word** | **~1.2-3s** | |

#### B. Agent Action — "Order me a latte" (Tool Call Required)

| Step | Time | Notes |
|------|------|-------|
| Image + speech → Gemini | ~1-2s | Same as above |
| Gemini decides to call `execute` | ~500-1500ms | Model reasoning time |
| HTTP POST to OpenClaw | ~100-200ms | Network RTT |
| **OpenClaw executes task** | **2-30s** | **Highly variable** — web search ~2-5s, purchases ~10-30s |
| Result → Gemini → text response | ~500-1000ms | Gemini formulates answer |
| TTS + playback | ~200ms | |
| **Total** | **~4-35s** | Dominated by OpenClaw execution time |

#### C. Contextual Q&A — "What did they just say about X?" (Conversation Buffer)

| Step | Time | Notes |
|------|------|-------|
| Wake word detection (ESP-SR) | ~200-500ms | On-device, low power |
| Bundle last 30s of transcribed text | ~10ms | Local buffer on ESP32 |
| Send text context → Gemini REST | ~200-500ms | Small payload, no image |
| Gemini generates answer | **800-1500ms** | Text-only is faster than multimodal |
| TTS + playback | ~200ms | |
| **Total** | **~1.5-2.7s** | |

#### D. Live Tutoring — "Explain this diagram" (Image + Context)

| Step | Time | Notes |
|------|------|-------|
| Capture textbook page (OV5640 JPEG) | ~80ms | |
| Append to conversation context | ~5ms | Last 5 Q&A exchanges |
| Send image + context + question → Gemini | ~300-600ms | Slightly larger payload |
| Gemini analyzes image in context | **1000-2000ms** | Vision + text reasoning |
| TTS + playback | ~200ms | |
| **Total** | **~1.6-2.9s** | Feels natural for a tutor response time |

### Can You Get Near-Instant Responses?

**For Q&A and tutoring (no tool calls): ~1.5s is achievable.** This feels responsive.

**For agent actions: No.** The OpenClaw round-trip is irreducible — a remote AI agent doing multi-step work (browsing, API calls, purchases) takes 2-30 seconds. But you can make it *feel* faster:

### Latency Optimization Strategies

| Strategy | Latency Saved | Implementation |
|----------|--------------|----------------|
| **Use Gemini Flash** instead of Pro | ~500-800ms | Change model string in config |
| **Optimistic ack** — say "On it" before OpenClaw completes | Perceived: ~1.5s | System prompt instructs Gemini to acknowledge before waiting |
| **Stream Gemini response** to TTS | Start speaking ~1s earlier | Use REST streaming + incremental TTS |
| **Pre-warm HTTP connections** | ~100-200ms per request | HTTP keep-alive, connection pooling |
| **Local tool handlers** for simple ops | Eliminates network entirely | Timer, calculator, unit conversion done on-device |
| **Cache common queries** | ~0ms for repeated questions | Local key-value store on MicroSD |
| **Batch context updates** | Reduces API calls | Only send new context when content changes |

---

## Part 3: ESP32-S3 Implementation Plan

### Architecture

```
┌──────────────────────────────────────┐
│       ESP32-S3 Audio Board           │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │ OV5640   │  │ ES7210 Dual Mic  │  │
│  │ Camera   │  │ (VAD listening)  │  │
│  └────┬─────┘  └────────┬─────────┘  │
│       │ DVP             │ I2S        │
│       ▼                 ▼            │
│  ┌──────────────────────────────┐    │
│  │     ESP32-S3 Main Core      │    │
│  │                              │    │
│  │  camera.c   — JPEG capture   │    │
│  │  audio.c    — mic/speaker    │    │
│  │  vad.c      — wake word      │    │
│  │  gemini.c   — REST API call  │    │    WiFi (HTTPS)
│  │  openclaw.c — tool routing   │────┼──────────────►  Gemini API
│  │  memory.c   — conv buffer    │────┼──────────────►  OpenClaw
│  │  tts.c      — audio output   │────┼──────────────►  Google TTS
│  │  power.c    — sleep mgmt     │    │
│  └──────────────────────────────┘    │
│       │ I2S                          │
│       ▼                              │
│  ┌──────────┐  ┌──────────────────┐  │
│  │ ES8311   │  │ MicroSD          │  │
│  │ Speaker  │  │ (conv history)   │  │
│  └──────────┘  └──────────────────┘  │
│                                      │
│  [3.7V LiPo Battery]                │
└──────────────────────────────────────┘
```

### Option A: ESP32 Direct to Cloud (Recommended for MVP)

No phone app needed. ESP32 talks directly to Gemini and OpenClaw over WiFi.

**Pros:** Simpler, no phone dependency, fewer moving parts
**Cons:** Needs WiFi (not cellular), ESP32 handles TLS (it can, with 8MB PSRAM)

### Option B: ESP32 → Phone App → Cloud

ESP32 sends images/audio to phone over BLE/WiFi; phone app calls APIs.

**Pros:** Phone handles TLS, cellular connectivity, richer UI for settings/history
**Cons:** More components, phone must be nearby, more battery on both devices

### Firmware Structure

```
firmware/
├── CMakeLists.txt
├── sdkconfig.defaults
├── main/
│   ├── main.c                 — App entry, task orchestration
│   ├── camera.c/.h            — OV5640 init, JPEG snapshot capture
│   ├── audio_capture.c/.h     — ES7210 mic → PCM buffer via I2S
│   ├── audio_playback.c/.h    — PCM/MP3 → ES8311 speaker via I2S
│   ├── vad.c/.h               — Voice activity detection (ESP-SR)
│   ├── wifi.c/.h              — WiFi STA connection, reconnection
│   ├── gemini_client.c/.h     — HTTPS POST to generateContent
│   ├── openclaw_client.c/.h   — HTTPS POST to /v1/chat/completions
│   ├── tts_client.c/.h        — Google Cloud TTS API (or local piper)
│   ├── conversation.c/.h      — Rolling context buffer, MicroSD persistence
│   ├── power.c/.h             — Light sleep, camera power gating
│   └── config.h               — API keys, endpoints, tuning params
├── components/
│   ├── esp32-camera/          — Espressif camera driver (component)
│   └── cJSON/                 — JSON parsing (lightweight)
```

### What Carries Over From VisionClaw2

| VisionClaw2 Component | Reuse | How |
|------------------------|-------|-----|
| **Tool declaration schema** (`ToolDeclarations`) | Direct port | Same JSON structure for Gemini REST `tools` parameter |
| **OpenClaw bridge logic** (`OpenClawBridge`) | Direct port | Same HTTP POST to `/v1/chat/completions`, same headers, same conversation history pattern |
| **System prompt design** (`GeminiConfig`) | Direct reuse | Same prompt text, adapted for glasses context |
| **Image quality settings** | Direct reuse | 50% JPEG quality, same compression approach |
| **Tool call response format** | Direct port | Same `toolResponse` JSON structure |
| **Session key pattern** | Direct reuse | Same `agent:main:glass:{timestamp}` format |

### What's New (Not in VisionClaw2)

| Component | Complexity | Notes |
|-----------|-----------|-------|
| **ESP32 firmware (entire thing)** | High | VisionClaw2 is iOS/Android only, zero embedded code |
| **Gemini REST client** (replaces WebSocket) | Medium | HTTPS POST instead of WebSocket streaming |
| **On-device VAD / wake word** | Low | ESP-SR provides this out of the box |
| **TTS pipeline** | Medium | Gemini REST returns text, not audio — need TTS |
| **Conversation memory** | Medium | Rolling buffer + MicroSD persistence |
| **Power management** | Medium | Light sleep, camera gating, WiFi duty cycling |
| **Camera power gating** | Low | Disable OV5640 internal regulator when not capturing |

### Gemini REST API Call (Core of the Integration)

This replaces the entire `GeminiLiveService` WebSocket layer:

```c
// Pseudocode for the ESP32 Gemini client
// This is the equivalent of GeminiLiveService + GeminiSessionViewModel

#define GEMINI_HOST "generativelanguage.googleapis.com"
#define GEMINI_PATH "/v1beta/models/gemini-2.0-flash:generateContent"

esp_err_t query_gemini(
    const uint8_t *jpeg_buf, size_t jpeg_len,  // Camera frame
    const char *user_text,                      // Transcribed speech
    const char *system_prompt,                  // Tutor/assistant persona
    const char *conversation_context,           // Last N exchanges
    char *response_buf, size_t response_max     // Output buffer
) {
    // 1. Base64 encode the JPEG
    char *b64_jpeg = base64_encode(jpeg_buf, jpeg_len);

    // 2. Build request JSON
    // Same structure Gemini expects — matches what VisionClaw2 sends
    // but via REST instead of WebSocket
    cJSON *root = cJSON_CreateObject();
    cJSON *contents = cJSON_AddArrayToObject(root, "contents");
    cJSON *content = cJSON_CreateObject();
    cJSON *parts = cJSON_AddArrayToObject(content, "parts");

    // Image part (same as VisionClaw2's sendVideoFrame)
    cJSON *image_part = cJSON_CreateObject();
    cJSON *inline_data = cJSON_AddObjectToObject(image_part, "inline_data");
    cJSON_AddStringToObject(inline_data, "mime_type", "image/jpeg");
    cJSON_AddStringToObject(inline_data, "data", b64_jpeg);
    cJSON_AddItemToArray(parts, image_part);

    // Text part (user question + conversation context)
    cJSON *text_part = cJSON_CreateObject();
    char full_text[4096];
    snprintf(full_text, sizeof(full_text),
             "Recent conversation:\n%s\n\nUser says: %s",
             conversation_context, user_text);
    cJSON_AddStringToObject(text_part, "text", full_text);
    cJSON_AddItemToArray(parts, text_part);

    cJSON_AddItemToArray(contents, content);

    // System instruction (same as GeminiConfig.systemInstruction)
    cJSON *sys = cJSON_AddObjectToObject(root, "system_instruction");
    cJSON *sys_parts = cJSON_AddArrayToObject(sys, "parts");
    cJSON *sys_text = cJSON_CreateObject();
    cJSON_AddStringToObject(sys_text, "text", system_prompt);
    cJSON_AddItemToArray(sys_parts, sys_text);

    // Tool declarations (same as ToolDeclarations.allDeclarations())
    cJSON *tools = cJSON_AddArrayToObject(root, "tools");
    // ... add execute tool declaration ...

    // 3. HTTPS POST
    char url[256];
    snprintf(url, sizeof(url), "https://%s%s?key=%s",
             GEMINI_HOST, GEMINI_PATH, api_key);

    esp_http_client_config_t config = {
        .url = url,
        .method = HTTP_METHOD_POST,
        .timeout_ms = 30000,
    };
    // ... send request, parse response ...

    // 4. Check for tool calls in response
    // Same structure as GeminiToolCall parsing in ToolCallModels.swift
    // If present, route to openclaw_delegate_task()

    free(b64_jpeg);
    return ESP_OK;
}
```

### OpenClaw Client (Direct Port from OpenClawBridge.swift)

```c
// This is a direct C port of OpenClawBridge.delegateTask()
// Same endpoint, same headers, same conversation history pattern

#define MAX_HISTORY_TURNS 10
#define MAX_MESSAGES (MAX_HISTORY_TURNS * 2)

typedef struct {
    char role[16];        // "user" or "assistant"
    char content[2048];   // message text
} chat_message_t;

static chat_message_t history[MAX_MESSAGES];
static int history_count = 0;
static char session_key[64];  // "agent:main:glass:{timestamp}"

esp_err_t openclaw_delegate_task(
    const char *task,
    char *result_buf, size_t result_max
) {
    // 1. Append user message (same as OpenClawBridge line 85)
    append_message("user", task);

    // 2. Trim history (same as OpenClawBridge lines 87-90)
    trim_history();

    // 3. Build request — identical to OpenClawBridge lines 98-102
    cJSON *body = cJSON_CreateObject();
    cJSON_AddStringToObject(body, "model", "openclaw");
    cJSON_AddBoolToObject(body, "stream", false);
    cJSON *messages = history_to_json();
    cJSON_AddItemToObject(body, "messages", messages);

    // 4. POST with same headers as OpenClawBridge lines 92-96
    //    Authorization: Bearer {token}
    //    Content-Type: application/json
    //    x-openclaw-session-key: {session_key}

    // 5. Parse response — same as OpenClawBridge lines 119-123
    //    Extract choices[0].message.content

    // 6. Append assistant response to history (line 125)
    append_message("assistant", content);

    return ESP_OK;
}
```

### Power Budget

| Component | Active (mA) | Duty Cycle | Average (mA) |
|-----------|-------------|------------|---------------|
| ESP32-S3 (WiFi TX burst) | ~240 | 5% | ~12 |
| ESP32-S3 (idle/light sleep) | ~5 | 80% | ~4 |
| OV5640 (capturing) | ~120 | 2% | ~2.4 |
| OV5640 (power gated) | ~0.1 | 98% | ~0.1 |
| ES7210 mic (VAD listening) | ~10 | 100% | ~10 |
| ES8311 speaker (playing) | ~30 | 3% | ~0.9 |
| **Total average** | | | **~30mA** |

- **500mAh LiPo:** ~16h standby, ~4-6h active use
- **1000mAh LiPo:** ~33h standby, ~8-12h active use

### Build Phases

**Phase 1: Image → Text (1-2 weeks)**
```
OV5640 captures JPEG → WiFi HTTPS POST to Gemini REST →
parse text response → print to serial
```
Validates: camera driver, WiFi, TLS, Gemini API, JSON parsing.
~200-300 lines of C.

**Phase 2: Audio I/O (1 week)**
```
ESP-SR wake word → ES7210 records 3s audio →
send to Whisper API or Gemini (audio input) →
response text → Google Cloud TTS → ES8311 playback
```
Validates: full audio pipeline, wake word, TTS.

**Phase 3: Tool Calls / OpenClaw (1 week)**
```
Parse execute tool calls from Gemini response →
HTTP POST to OpenClaw /v1/chat/completions →
feed result back to Gemini → speak response
```
Direct port of OpenClawBridge logic.

**Phase 4: Conversation Memory + Tutoring Mode (1-2 weeks)**
```
Store Q&A exchanges on MicroSD →
inject context into system prompt →
periodic image capture in study mode →
page change detection (local JPEG diff) →
subject-aware prompting
```

**Phase 5: Glasses Form Factor (ongoing)**
```
3D-printed frame → battery integration →
bone conduction speaker or earbud →
camera mounted on frame → physical button/touch sensor
```

### ESP-IDF Components Needed

| Component | Source | Purpose |
|-----------|--------|---------|
| `esp32-camera` | [espressif/esp32-camera](https://components.espressif.com/components/espressif/esp32-camera) | OV5640 JPEG capture |
| `esp-sr` | [espressif/esp-sr](https://github.com/espressif/esp-sr) | Wake word detection, VAD |
| `esp-adf` | [espressif/esp-adf](https://github.com/espressif/esp-adf) | Audio codec drivers (ES8311, ES7210), I2S pipeline |
| `esp-tls` | Built into ESP-IDF | HTTPS client for Gemini/OpenClaw/TTS |
| `cJSON` | Built into ESP-IDF | JSON parsing/building |
| `mbedtls` | Built into ESP-IDF | TLS for HTTPS connections |
| `fatfs` | Built into ESP-IDF | MicroSD card access for conversation persistence |

### DVP Camera Pin Mapping (Waveshare ESP32-S3-AUDIO-Board)

```c
static camera_config_t camera_config = {
    .pin_d0       = 2,
    .pin_d1       = 17,
    .pin_d2       = 18,
    .pin_d3       = 39,
    .pin_d4       = 45,
    .pin_d5       = 46,
    .pin_d6       = 47,
    .pin_d7       = 48,
    .pin_href     = 1,
    .pin_pclk     = 44,   // or 19 via EXIO6
    .pin_xclk     = 43,   // or 20 via EXIO6
    .pin_pwdn     = -1,   // EXIO5 (GPIO expander)
    .pin_reset    = -1,

    .xclk_freq_hz = 20000000,
    .pixel_format = PIXFORMAT_JPEG,
    .frame_size   = FRAMESIZE_VGA,     // 640x480 — good balance
    .jpeg_quality = 12,                // 0-63, lower = better quality
    .fb_count     = 1,                 // Single buffer (saves RAM)
    .fb_location  = CAMERA_FB_IN_PSRAM,
    .grab_mode    = CAMERA_GRAB_WHEN_EMPTY,
};
```

### Audio Codec Configuration

```c
// ES7210 (Microphone ADC) — matches VisionClaw2's 16kHz input
i2s_config_t mic_config = {
    .sample_rate    = 16000,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format  = I2S_CHANNEL_FMT_ONLY_LEFT,  // Mono
};

// ES8311 (Speaker DAC) — for TTS playback
i2s_config_t spk_config = {
    .sample_rate    = 22050,  // Common TTS output rate
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format  = I2S_CHANNEL_FMT_ONLY_LEFT,
};

// I2C for codec control (both codecs share the bus)
#define I2C_SCL_PIN  10
#define I2C_SDA_PIN  11
```
