# Ollama & Local AI

## What Is a Large Language Model (LLM)?

A Large Language Model is a neural network trained on massive amounts of text data. It learns statistical patterns in language — which words and phrases tend to follow which others — and uses those patterns to generate coherent text.

### How It Works (Simplified)

```
Input: "Create a transaction for 25 euros at Rewe"
                    ↓
            ┌──────────────┐
            │  Tokenizer   │  Splits text into tokens (subword pieces)
            │              │  "Create" → [4110], "transaction" → [7879, 1082], ...
            └──────┬───────┘
                   ↓
            ┌──────────────┐
            │  Transformer │  Neural network with "attention" mechanism
            │  Layers      │  Each layer refines understanding of context
            │  (32-80x)    │  "Rewe" + "25 euros" → likely a grocery expense
            └──────┬───────┘
                   ↓
            ┌──────────────┐
            │  Output Head │  Predicts next token, one at a time
            │              │  Probability distribution over vocabulary
            └──────┬───────┘
                   ↓
Output: "{\"title\": \"Rewe\", \"amount\": 25.00, \"type\": \"Expense\"}"
```

### Key Concepts

| Concept | Explanation |
|---------|-------------|
| **Token** | The smallest unit the model works with. Not always a full word — "transaction" might be split into "trans" + "action". A rule of thumb: 1 token ≈ 0.75 words. |
| **Context Window** | How many tokens the model can "see" at once (input + output combined). Llama 3.1 has a 128k token context window. |
| **Parameters** | The "knowledge" of the model — billions of learned weights. More parameters = more knowledge and reasoning ability, but more compute needed. |
| **Inference** | Running the model to generate output. Each token is generated one at a time (autoregressive). This is what your GPU does. |
| **Temperature** | Controls randomness. 0 = deterministic (always pick the most likely token), 1 = more creative/random. For data extraction, use low temperature (0-0.3). |
| **System Prompt** | Instructions that define the model's behavior. Sent before the user's message. This is how we tell the model "you are a finance assistant that extracts transactions." |

### Parameters and Model Sizes

The number after a model name indicates its parameter count:

| Model | Parameters | VRAM Needed | Quality | Speed |
|-------|-----------|-------------|---------|-------|
| `llama3.1:8b` | 8 billion | ~6 GB | Good for structured tasks | Fast |
| `llama3.1:70b` | 70 billion | ~40 GB | Excellent reasoning | Slower |
| `llama3.1:405b` | 405 billion | ~240 GB | State of the art | Very slow, needs multiple GPUs |

The RTX 5080 has 16 GB VRAM. The 8B model fits comfortably and runs fast. The 70B model would partially offload to system RAM (slower but usable).

### Quantization

Models are compressed to fit on consumer hardware. The original model uses 16-bit floats (FP16) per parameter — quantization reduces this:

| Quantization | Bits per Parameter | Size (8B model) | Quality Loss |
|-------------|-------------------|-----------------|-------------|
| FP16 | 16 bit | ~16 GB | None (original) |
| Q8_0 | 8 bit | ~8 GB | Negligible |
| **Q4_K_M** | **4 bit** | **~4.7 GB** | Minimal — default in Ollama |
| Q2_K | 2 bit | ~2.5 GB | Noticeable degradation |

When you `ollama pull llama3.1:8b`, you get the **Q4_K_M** quantized version by default. This is the sweet spot between size and quality.

### GPU vs. CPU Inference

| | GPU (CUDA) | CPU |
|--|-----------|-----|
| **Speed** | 50-100+ tokens/sec (RTX 5080) | 5-15 tokens/sec |
| **Why** | Thousands of cores doing matrix math in parallel | Few cores, sequential |
| **Requirement** | Model must fit in VRAM | Model loaded into RAM |

Ollama automatically uses your NVIDIA GPU via CUDA if the drivers are installed. If the model exceeds VRAM, it splits between GPU and CPU (partial offload).

## What Is Ollama?

Ollama is a **local LLM runtime** — it downloads, manages, and serves open-source language models on your machine. Think of it as "Docker for LLMs": you `pull` models and `run` them, and it handles all the complexity (quantization, GPU acceleration, memory management).

### Architecture

```
┌─────────────────────────────────────────────────┐
│                  Your PC (RTX 5080)              │
│                                                  │
│  ┌─────────────┐    ┌───────────────────────┐   │
│  │   Ollama     │    │   Model Storage       │   │
│  │   Server     │    │   ~/.ollama/models/   │   │
│  │              │    │                       │   │
│  │  REST API    │◄──►│  llama3.1:8b (4.7 GB) │   │
│  │  :11434      │    │  llava:13b (8 GB)     │   │
│  │              │    │  ...                   │   │
│  └──────┬───────┘    └───────────────────────┘   │
│         │                                        │
│         ▼                                        │
│  ┌─────────────┐                                 │
│  │   NVIDIA     │                                │
│  │   CUDA       │  Model loaded into VRAM        │
│  │   RTX 5080   │  for fast inference             │
│  └─────────────┘                                 │
└─────────────────────────────────────────────────┘
```

### How Ollama Manages Models

Models are stored in `~/.ollama/models/` (Windows: `C:\Users\<user>\.ollama\models\`). Ollama uses a **layered storage system** similar to Docker images — shared base layers between model variants are not duplicated.

When you run a model, Ollama:
1. Loads the model weights into VRAM (or RAM if no GPU)
2. Keeps the model loaded for ~5 minutes after the last request (configurable)
3. Unloads the model when idle to free memory
4. Only one model is loaded at a time by default

## Installation & Setup

### Verify Installation

```bash
# Check version
ollama --version

# Start the server (if not running via Desktop app)
ollama serve
```

The Ollama Desktop app (Windows tray icon) starts the server automatically on boot. If you prefer manual control, disable the autostart and run `ollama serve` when needed.

### Model Management

```bash
# Download a model
ollama pull llama3.1:8b

# List downloaded models
ollama list

# Show model details (parameters, quantization, size, system prompt)
ollama show llama3.1:8b

# Delete a model
ollama rm llama3.1:8b

# Download a vision model (for future receipt scanning)
ollama pull llava:13b
```

### Interactive Chat (Terminal)

```bash
# Start a chat session
ollama run llama3.1:8b

# With a system prompt
ollama run llama3.1:8b "Extract the amount from: I spent 42.50 at the grocery store"

# Multi-line input: use """ to start and end
```

Type `/bye` to exit a chat session.

## Ollama REST API

Ollama exposes a REST API on `http://localhost:11434`. This is how applications communicate with it.

### Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Chat completion (conversation with message history) |
| `/api/generate` | POST | Single-turn text generation |
| `/api/tags` | GET | List available models |
| `/api/show` | POST | Model information |
| `/api/pull` | POST | Download a model |
| `/v1/chat/completions` | POST | **OpenAI-compatible** endpoint |

### Chat Completion (`/api/chat`)

This is the primary endpoint for CHOAM. It takes a conversation (message history) and returns a response.

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.1:8b",
  "messages": [
    {
      "role": "system",
      "content": "You are a finance assistant. Extract transaction details from user messages. Respond in JSON format with: title, amount, type (Income/Expense/Investment), date, category."
    },
    {
      "role": "user",
      "content": "I paid 45.90 at Rewe yesterday for groceries"
    }
  ],
  "stream": false,
  "options": {
    "temperature": 0.1
  }
}'
```

**Response:**
```json
{
  "model": "llama3.1:8b",
  "message": {
    "role": "assistant",
    "content": "```json\n{\"title\": \"Rewe\", \"amount\": 45.90, \"type\": \"Expense\", \"date\": \"2026-04-04\", \"category\": \"Groceries\"}\n```"
  },
  "done": true,
  "total_duration": 1200000000,
  "eval_count": 52
}
```

### Streaming vs. Non-Streaming

| Mode | `stream` | Behavior | Use Case |
|------|----------|----------|----------|
| **Non-streaming** | `false` | Waits for full response, returns at once | Simple API calls, data extraction |
| **Streaming** | `true` (default) | Returns tokens as they are generated (Server-Sent Events) | Chat UI — user sees text appear word by word |

For the CHOAM chat interface, streaming provides a better UX:

```bash
# Streaming response — each line is a JSON object with one token
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.1:8b",
  "messages": [{"role": "user", "content": "Hello"}],
  "stream": true
}'

# Output (one JSON per line):
# {"message":{"content":"Hello"},"done":false}
# {"message":{"content":"!"},"done":false}
# {"message":{"content":" How"},"done":false}
# ...
# {"message":{"content":""},"done":true,"total_duration":...}
```

### OpenAI-Compatible API (`/v1/`)

Ollama also exposes an OpenAI-compatible endpoint. This is useful because many libraries and tools are built for the OpenAI API format:

```bash
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "llama3.1:8b",
  "messages": [{"role": "user", "content": "Hello"}],
  "temperature": 0.1
}'
```

Same functionality, different JSON format. Libraries like `openai` (Python/JS) can point to Ollama by changing the base URL.

### Message Roles

| Role | Purpose | Example |
|------|---------|---------|
| `system` | Instructions for the model — defines behavior, output format, rules | "You are a finance assistant. Always respond in JSON." |
| `user` | The human's message | "I spent 25 euros at Rewe" |
| `assistant` | The model's previous response (for conversation context) | `{"title": "Rewe", "amount": 25.00}` |

A conversation is built by appending messages. The model sees the full history on every request (up to the context window limit). The backend must store and send the conversation history — the model itself is stateless.

### Options (Model Parameters)

```json
{
  "options": {
    "temperature": 0.1,
    "top_p": 0.9,
    "num_ctx": 4096,
    "num_predict": 512
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `temperature` | 0.8 | Randomness. Low (0-0.3) = precise, deterministic. High (0.7-1.0) = creative. **Use 0-0.2 for data extraction.** |
| `top_p` | 0.9 | Nucleus sampling — only consider tokens whose cumulative probability reaches this threshold. |
| `num_ctx` | 2048 | Context window size (tokens). Increase if conversations are long. Max 128k for Llama 3.1. Uses more VRAM. |
| `num_predict` | 128 | Maximum tokens to generate in the response. -1 = unlimited. |
| `seed` | random | Fixed seed for reproducible output (same input → same output). |

## Performance: Cold Start vs. Warm Model

When you send the first request after Ollama starts (or after the model was unloaded), the model must be loaded from disk into GPU VRAM. This is the **cold start**. Subsequent requests reuse the model already in memory.

### Measured on CHOAM (RTX 5080, llama3.1:8b Q4_K_M)

| | Cold Start (First Call) | Warm (Subsequent Calls) |
|--|------------------------|------------------------|
| **Total duration** | ~30 seconds | ~0.5 seconds |
| **Model load** | ~29 seconds (4.9 GB → VRAM) | ~0.06 seconds (already loaded) |
| **Prompt processing** | ~0.24 seconds | ~0.14 seconds |
| **Token generation** | ~0.26 seconds (40 tokens) | ~0.27 seconds (43 tokens) |

The cold start is a one-time cost. Once loaded, the model stays in VRAM for 5 minutes after the last request (configurable via `OLLAMA_KEEP_ALIVE`). In practice, during a chat session the user will always hit the warm path.

### Response Metadata

Every Ollama response includes timing information:

```json
{
  "total_duration": 492208100,
  "load_duration": 60563200,
  "prompt_eval_count": 119,
  "prompt_eval_duration": 137884900,
  "eval_count": 43,
  "eval_duration": 273074500
}
```

| Field | Unit | Meaning |
|-------|------|---------|
| `total_duration` | nanoseconds | Total time from request to response |
| `load_duration` | nanoseconds | Time to load model (high on cold start, low when warm) |
| `prompt_eval_count` | tokens | Number of input tokens processed (system + user messages) |
| `prompt_eval_duration` | nanoseconds | Time to process the input |
| `eval_count` | tokens | Number of output tokens generated |
| `eval_duration` | nanoseconds | Time to generate the output |

You can calculate tokens per second: `eval_count / eval_duration * 1e9`. In our test: 43 / 0.273s = **~157 tokens/sec** on the RTX 5080.

### UX Implications for CHOAM

- **Chat page load:** Send a lightweight "warmup" request when the user opens the chat page, so the model is loaded before they type their first message.
- **Keep-alive:** For active chat sessions, the 5-minute default is fine. For background availability, consider setting `OLLAMA_KEEP_ALIVE` higher (e.g., `30m` or `0` for always loaded — uses ~6 GB VRAM permanently).
- **Availability indicator:** The frontend should show whether the AI is available (Ollama reachable) and whether the model is loaded (warm) or will need a cold start.

## The System Prompt: Controlling Model Behavior

The system prompt is the most important tool for shaping how the model responds. It is sent as the first message in every conversation and acts as persistent instructions that the model follows throughout the session.

### How It Works

```
Messages sent to the model:
┌─────────────────────────────────────────────────────────────────┐
│ 1. system: "You are a finance assistant. Extract transactions   │ ← Always first
│            from user messages. Respond in JSON..."              │   Defines behavior
├─────────────────────────────────────────────────────────────────┤
│ 2. user: "Ich habe gestern 45.90 bei Rewe ausgegeben"          │ ← User's message
├─────────────────────────────────────────────────────────────────┤
│ 3. assistant: {"title": "Rewe", "amount": 45.90, ...}          │ ← Model's response
├─────────────────────────────────────────────────────────────────┤
│ 4. user: "Und 12 Euro bei Netflix"                              │ ← Next message
├─────────────────────────────────────────────────────────────────┤
│ 5. assistant: {"title": "Netflix", "amount": 12.00, ...}       │ ← Still follows
│                                                                 │   system instructions
└─────────────────────────────────────────────────────────────────┘
```

The model sees **all messages** on every request. The system prompt is re-read each time — the model has no persistent memory between requests. This is why the backend must send the full conversation history with every API call.

### What Makes a Good System Prompt

| Principle | Bad | Good |
|-----------|-----|------|
| **Be specific about output format** | "Respond with transaction info" | "Respond ONLY with a JSON object: {\"title\": \"...\", \"amount\": 0.00, ...}" |
| **Provide context the model lacks** | (no date context) | "Today's date is 2026-04-05. If the user says 'yesterday', calculate the actual date." |
| **Define edge cases** | (hope for the best) | "If the amount is ambiguous, ask for clarification. If no date is mentioned, use today." |
| **Set boundaries** | (no constraints) | "Respond ONLY with the JSON object. No additional text, no markdown code fences." |
| **Give examples** | (no examples) | "Example: User: '50 Euro Tanken' → {\"title\": \"Tanken\", \"amount\": 50.00, \"type\": \"Expense\"}" |

### Tested System Prompt for CHOAM

This prompt was tested against the local llama3.1:8b and produced correct results:

```
You are a finance assistant. Extract transaction details from user messages.
Today's date is {current_date}.

Respond ONLY with a JSON object:
{"title": "...", "amount": 0.00, "type": "Income|Expense|Investment", "date": "YYYY-MM-DD", "category": "..."}

Rules:
- If the user says "yesterday", "last Monday", etc., calculate the actual date
- Amount is always positive (type determines income vs. expense)
- If no date is mentioned, use today's date
- If the message is not about a transaction, respond normally as a helpful assistant
- No additional text outside the JSON
```

### Dynamic System Prompt

The system prompt is built **server-side** on each request. This allows injecting dynamic context:

- **Current date** — so the model can resolve "yesterday", "last week", etc.
- **User's categories** — so the model can pick from the user's actual category list instead of guessing
- **User's language** — German prompts produce better German responses

Example of a dynamic system prompt built by the backend:

```
You are the CHOAM Finance Assistant for user {username}.
Today's date is 2026-04-05.

Available categories: Lebensmittel, Transport, Unterhaltung, Gehalt, Miete, Uncategorized

When the user describes a transaction, extract:
{"title": "...", "amount": 0.00, "type": "Income|Expense|Investment", "date": "YYYY-MM-DD", "categoryId": 0}

Map the transaction to the closest matching category from the list above. Use the category ID, not the name.
```

This is why the CHOAM backend proxies Ollama rather than the frontend calling it directly — the system prompt contains server-side data (categories, user context) that the frontend shouldn't need to assemble.

## Custom Models (Modelfile)

Ollama lets you create custom model variants with a `Modelfile` — like a Dockerfile for models. This is useful for baking in a system prompt and parameters:

```dockerfile
# Modelfile.choam
FROM llama3.1:8b

SYSTEM """
You are the CHOAM Finance Assistant. Your job is to extract transaction details from user messages.

When a user describes a transaction, respond with a JSON object:
{
  "title": "Store or description",
  "amount": 0.00,
  "type": "Income" | "Expense" | "Investment",
  "date": "YYYY-MM-DD",
  "category": "best matching category"
}

Rules:
- If the user doesn't specify a date, use today's date
- Amount is always positive (type determines if it's income or expense)
- Respond ONLY with the JSON object, no additional text
- If the message is not about a transaction, respond normally as a helpful assistant
"""

PARAMETER temperature 0.1
PARAMETER num_ctx 4096
```

```bash
# Create the custom model
ollama create choam-finance -f Modelfile.choam

# Use it
ollama run choam-finance "I paid 89.90 at Media Markt for headphones"
```

The custom model inherits all weights from the base model — only the system prompt and parameters are different. It takes no extra disk space.

## Function Calling / Tool Use

Function calling lets the model request specific actions instead of just generating text. This is the key mechanism for the Human-in-the-Loop flow in CHOAM.

### How It Works

```
User: "I spent 32.50 at Edeka on groceries"
                    ↓
            ┌──────────────┐
            │    LLM       │  Recognizes this as a "create transaction" intent
            │              │  Instead of free text, returns a structured tool call
            └──────┬───────┘
                   ↓
Tool call: create_transaction({
  "title": "Edeka",
  "amount": 32.50,
  "type": "Expense",
  "date": "2026-04-05",
  "category": "Groceries"
})
                   ↓
            ┌──────────────┐
            │  CHOAM App   │  Shows preview to user
            │  (Frontend)  │  User confirms or edits
            └──────┬───────┘
                   ↓
            ┌──────────────┐
            │  CHOAM API   │  POST /api/transactions
            └──────────────┘
```

### Tool Definition (OpenAI Format)

Ollama supports tool definitions via the OpenAI-compatible API:

```json
{
  "model": "llama3.1:8b",
  "messages": [
    {"role": "system", "content": "You are a finance assistant for CHOAM."},
    {"role": "user", "content": "I spent 32.50 at Edeka on groceries"}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "create_transaction",
        "description": "Create a new financial transaction",
        "parameters": {
          "type": "object",
          "properties": {
            "title": {"type": "string", "description": "Store name or description"},
            "amount": {"type": "number", "description": "Amount in euros (positive)"},
            "type": {"type": "string", "enum": ["Income", "Expense", "Investment"]},
            "date": {"type": "string", "description": "Date in YYYY-MM-DD format"},
            "category": {"type": "string", "description": "Transaction category"}
          },
          "required": ["title", "amount", "type"]
        }
      }
    }
  ],
  "stream": false
}
```

The model responds with a `tool_calls` array instead of free text:

```json
{
  "message": {
    "role": "assistant",
    "tool_calls": [
      {
        "function": {
          "name": "create_transaction",
          "arguments": {
            "title": "Edeka",
            "amount": 32.50,
            "type": "Expense",
            "date": "2026-04-05",
            "category": "Groceries"
          }
        }
      }
    ]
  }
}
```

Not all models support tool use equally well. Llama 3.1 has been specifically trained for function calling and is one of the best open-source models for this.

## CHOAM Integration Architecture

### Overview

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│   Frontend      │     │   CHOAM API           │     │   Ollama        │
│   (Vue SPA)     │     │   (ASP.NET Core)      │     │   (Local PC)    │
│                 │     │                       │     │                 │
│  ChatPage.vue   │────►│  POST /api/chat       │────►│  /api/chat      │
│                 │     │                       │     │  llama3.1:8b    │
│  User types     │     │  - Auth (JWT)         │     │                 │
│  message        │     │  - Conversation store  │     │  Returns tool   │
│                 │◄────│  - Tool call handling  │◄────│  call or text   │
│  Shows preview  │     │  - Streams response    │     │                 │
│  User confirms  │     │                       │     │                 │
│       │         │     │  POST /api/transactions│     │                 │
│       └─────────│────►│  (existing endpoint)   │     │                 │
└─────────────────┘     └──────────────────────┘     └─────────────────┘
```

### Why the Backend Proxies Ollama

The frontend does **not** talk to Ollama directly. The CHOAM API acts as a proxy because:

1. **Authentication** — Ollama has no auth. The backend validates the JWT and ensures only authenticated users can use the AI.
2. **Conversation storage** — Chat history is stored server-side (DB), not in the browser.
3. **System prompt control** — The system prompt and tool definitions are managed server-side, not exposed to the client.
4. **Portability** — Swapping Ollama for a different LLM backend (cloud API, on-prem Ollama at work) only requires changing the backend config, not the frontend.
5. **Rate limiting** — The backend can limit requests per user.

### Human-in-the-Loop Flow

```
1. User sends message          → Frontend → Backend → Ollama
2. AI returns tool call        → Ollama → Backend → Frontend
3. Frontend shows preview card:
   ┌─────────────────────────────────────┐
   │  📝 New Transaction                 │
   │                                     │
   │  Title:     Edeka                   │
   │  Amount:    32.50 €                 │
   │  Type:      Expense                 │
   │  Date:      05.04.2026             │
   │  Category:  Groceries               │
   │                                     │
   │  [✓ Confirm]  [✎ Edit]  [✕ Cancel] │
   └─────────────────────────────────────┘
4a. Confirm → POST /api/transactions     → Created!
4b. Edit    → Opens pre-filled TransactionForm
4c. Cancel  → Discards, continues chat
```

The AI **never** creates, edits, or deletes data directly. Every action requires explicit user confirmation.

### Network: PC ↔ Raspberry Pi

Ollama runs on the local PC (RTX 5080), but the CHOAM API runs on the Raspberry Pi. They need to communicate:

```
┌──────────────┐         Tailscale / WireGuard         ┌──────────────┐
│  Raspberry Pi │◄────────────────────────────────────►│  Local PC     │
│               │         Private network tunnel        │               │
│  CHOAM API    │────► http://<pc-tailscale-ip>:11434  │  Ollama       │
│  (K3s)        │                                       │  :11434       │
│               │                                       │  RTX 5080     │
└──────────────┘                                       └──────────────┘
```

Options for the tunnel:
- **Tailscale** (recommended) — zero-config mesh VPN, each device gets a stable IP
- **WireGuard** — manual setup, lightweight, already common in homelab setups
- **Cloudflare Tunnel** — already used for external access, could add an internal route

The backend needs a config for the Ollama URL (`http://<pc-ip>:11434`), and a fallback when the PC is offline (AI features disabled, chat shows "AI unavailable").

## Useful Commands Reference

| Command | Purpose |
|---------|---------|
| `ollama serve` | Start the Ollama server |
| `ollama pull <model>` | Download a model |
| `ollama list` | List downloaded models |
| `ollama show <model>` | Show model details (size, quantization, parameters) |
| `ollama run <model>` | Interactive chat in terminal |
| `ollama run <model> "prompt"` | Single-shot prompt |
| `ollama create <name> -f Modelfile` | Create custom model from Modelfile |
| `ollama rm <model>` | Delete a model |
| `ollama ps` | Show currently loaded models (in VRAM) |
| `ollama cp <src> <dst>` | Copy/rename a model |

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `OLLAMA_HOST` | `127.0.0.1:11434` | Bind address. Set to `0.0.0.0:11434` to allow remote access (needed for Pi → PC). |
| `OLLAMA_MODELS` | `~/.ollama/models` | Model storage directory |
| `OLLAMA_NUM_PARALLEL` | 1 | Concurrent requests per model |
| `OLLAMA_MAX_LOADED_MODELS` | 1 | Models kept in VRAM simultaneously |
| `OLLAMA_KEEP_ALIVE` | `5m` | How long a model stays loaded after last request |

**Important for CHOAM:** To allow the Raspberry Pi to reach Ollama, set `OLLAMA_HOST=0.0.0.0:11434` (listen on all interfaces, not just localhost). On Windows, set this as a system environment variable or in the Ollama config.

## Models for CHOAM

| Phase | Model | Purpose | Size |
|-------|-------|---------|------|
| **Now** | `llama3.1:8b` | Text-based transaction extraction, chat | 4.7 GB |
| **Later** | `llava:13b` or `llama3.2-vision:11b` | Receipt/invoice scanning (image → text → transaction) | 8-13 GB |

Both fit on the RTX 5080 (16 GB VRAM), but only one is loaded at a time. Ollama automatically swaps models based on which is requested.
