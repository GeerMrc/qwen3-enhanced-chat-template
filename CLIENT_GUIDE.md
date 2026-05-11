# Client Integration Guide

Practical guide for using the enhanced Qwen3.6 chat template with various clients and frameworks.

## Table of Contents

- [vLLM Integration](#vllm-integration)
- [OpenAI-Compatible API](#openai-compatible-api)
- [Thinking Mode Control](#thinking-mode-control)
- [Multimodal Input](#multimodal-input)
- [Tool Calling](#tool-calling)
- [Agent Frameworks](#agent-frameworks)
- [Common Errors & Fixes](#common-errors--fixes)

---

## vLLM Integration

### Configuration File

```yaml
# vllm-config.yaml
model: /path/to/Qwen3.6-27B-FP8
chat_template: /path/to/chat_template.jinja
tensor_parallel_size: 2
max_model_len: 262144
```

### CLI

```bash
vllm serve Qwen3.6-27B-FP8 \
    --chat-template /path/to/chat_template.jinja \
    --tensor-parallel-size 2
```

### Template Parameters

vLLM supports passing template variables via `chat_template_kwargs`:

```python
import openai

client = openai.OpenAI(
    base_url="http://localhost:8089/v1",
    api_key="your-key"
)

# Disable thinking for this request
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": False
        }
    }
)
```

---

## OpenAI-Compatible API

The enhanced template works with any OpenAI-compatible client:

```python
import openai

client = openai.OpenAI(
    base_url="http://your-vllm-endpoint/v1",
    api_key="your-key"
)

# Basic chat
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[
        {"role": "system", "content": "You are helpful."},
        {"role": "user", "content": "Hello"}
    ],
    max_tokens=512
)

# With thinking content visible (vLLM)
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{"role": "user", "content": "Solve: x^2 + 5x + 6 = 0"}],
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": True
        }
    }
)
# response.choices[0].message.reasoning_content contains the thinking
```

---

## Thinking Mode Control

### Method 1: Template Parameter (vLLM)

```python
# Global OFF — generation prompt includes <think\n\n</think to suppress thinking
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{"role": "user", "content": "Quick answer"}],
    extra_body={"chat_template_kwargs": {"enable_thinking": False}}
)
```

### Method 2: Special Tokens in Messages (Any Engine)

```python
# System-level toggle — OFF for entire conversation
messages = [
    {"role": "system", "content": "You are a coding assistant. <|think_off|>"},
    {"role": "user", "content": "What is 2+2?"}
]

# Per-turn toggle
messages = [
    {"role": "user", "content": "Quick: capital of France?"},           # thinking ON (default)
    {"role": "assistant", "content": "Paris"},
    {"role": "user", "content": "<|think_off|> 1+1=?"},                # thinking OFF
    {"role": "assistant", "content": "2"},
    {"role": "user", "content": "<|think_on|> Explain quantum mechanics"} # thinking ON
]
```

### Method 3: Client-Side System Prompt (Recommended for Agents)

For agent use cases where you want thinking OFF by default but ON for complex queries:

```python
SYSTEM_PROMPT = """You are an AI assistant.
Default: thinking OFF for speed. Use <|think_on|> for complex reasoning."""

messages = [
    {"role": "system", "content": SYSTEM_PROMPT + "<|think_off|>"},
    {"role": "user", "content": "Summarize this article"}              # fast, no thinking
]

# For complex tasks, the model can self-activate thinking via <|think_on|>
# or you can inject it:
messages = [
    {"role": "system", "content": SYSTEM_PROMPT + "<|think_off|>"},
    {"role": "user", "content": "Prove the Pythagorean theorem <|think_on|>"}
]
```

### Method 4: `preserve_thinking` for Agent Context

When building agent loops, you typically want to keep historical thinking blocks in context:

```python
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=full_conversation_history,
    extra_body={
        "chat_template_kwargs": {
            "preserve_thinking": True,   # keep thinking blocks in history
            "enable_thinking": True       # generate new thinking
        }
    }
)
```

---

## Multimodal Input

### Image Input

```python
import base64

# Method 1: URL
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": "https://example.com/image.jpg"}},
            {"type": "text", "text": "Describe this image"}
        ]
    }]
)

# Method 2: Base64
with open("photo.jpg", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{b64}"}},
            {"type": "text", "text": "What's in this image?"}
        ]
    }]
)
```

### Video Input

```python
# Video URL (enhanced template supports video_url key)
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{
        "role": "user",
        "content": [
            {"type": "video_url", "video_url": {"url": "https://example.com/video.mp4"}},
            {"type": "text", "text": "Summarize this video"}
        ]
    }]
)
```

---

## Tool Calling

### Basic Tool Use

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"}
            },
            "required": ["city"]
        }
    }
}]

response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}],
    tools=tools
)

# The enhanced template validates tool calls — missing names or bad arguments
# will raise clear errors instead of producing malformed output
```

### Multi-Step Tool Calling (Agent Pattern)

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Check weather in Tokyo and New York"},
]

# Step 1: Model requests tools
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=messages,
    tools=tools
)

# Step 2: Add tool results
tool_calls = response.choices[0].message.tool_calls
messages.append(response.choices[0].message)

for tc in tool_calls:
    messages.append({
        "role": "tool",
        "content": f"Weather in {tc.function.arguments}: Sunny, 25°C",
        "tool_call_id": tc.id
    })

# Step 3: Model summarizes
response = client.chat.completions.create(
    model="Qwen3.6-27B-FP8",
    messages=messages,
    tools=tools,
    extra_body={"chat_template_kwargs": {"preserve_thinking": True}}
)
```

---

## Agent Frameworks

### Claude Code / Cursor / Continue

The enhanced template is designed for agent use cases:

```python
# Agent with thinking disabled by default for speed
agent_system = """You are a coding assistant.
Respond concisely. Use <|think_on|> only for complex debugging or architecture decisions."""

messages = [
    {"role": "system", "content": agent_system + "<|think_off|>"},
    # ... tool call chain ...
]
```

### LangChain

```python
from langchain_community.chat_models import ChatOpenAI

llm = ChatOpenAI(
    model="Qwen3.6-27B-FP8",
    base_url="http://localhost:8089/v1",
    api_key="your-key",
    model_kwargs={
        "chat_template_kwargs": {
            "enable_thinking": True,
            "preserve_thinking": True
        }
    }
)
```

---

## Common Errors & Fixes

### 1. `No user query found in messages`

**Cause**: Agent framework sends only tool results, no direct user messages.

**Fix**: The enhanced template handles this gracefully. If you still see this error, you're using the official template — switch to the enhanced version.

### 2. `Unexpected content item: expected a mapping (dict)`

**Cause**: Client sends a content array with non-dict items (e.g., bare strings).

**Fix**: Ensure all items in `content` arrays are dicts:
```python
# Wrong
content = ["hello", {"type": "text", "text": "world"}]

# Correct
content = [{"type": "text", "text": "hello"}, {"type": "text", "text": "world"}]
```

### 3. `System message must be at the beginning`

**Cause**: Agent framework injects a system message mid-conversation.

**Fix**: Only one system/developer message is allowed, and it must be the first message. Restructure your message chain.

### 4. `Tool message must follow assistant or tool message`

**Cause**: Tool result messages are not immediately after the assistant's tool call.

**Fix**: Ensure tool results follow the assistant message that contains the `tool_calls`.

### 5. `Tool call missing function name`

**Cause**: Tool call object is missing the `name` field.

**Fix**: Ensure tool call format matches the OpenAI specification:
```python
# Correct
{"function": {"name": "get_weather", "arguments": {"city": "Tokyo"}}}

# Wrong (missing name)
{"function": {"arguments": {"city": "Tokyo"}}}
```

### 6. `Tool call arguments must be a mapping (dict)`

**Cause**: Arguments field is a string instead of a dict.

**Fix**: Pass arguments as a dict, not a JSON string:
```python
# Correct
{"arguments": {"city": "Tokyo"}}

# Wrong
{"arguments": '{"city": "Tokyo"}'}
```

### 7. Thinking blocks leak into tool parser

**Cause**: Using the official template, unclosed thinking blocks mix with tool call formatting.

**Fix**: The enhanced template properly handles solo `<think` tags and ensures thinking blocks are closed before tool calls. Upgrade to the enhanced version.

### 8. Empty thinking blocks waste context tokens

**Cause**: Official template renders empty `<think...\n</think` blocks for every history turn.

**Fix**: The enhanced template skips rendering empty reasoning blocks, saving ~10 tokens per turn.

---

## Performance Tips

### Context Length Optimization

```python
# For long conversations, disable thinking on simple turns to save tokens
messages = [
    {"role": "system", "content": "You are helpful. <|think_off|>"},
    # Simple turns don't generate thinking → save ~200-500 tokens each
    {"role": "user", "content": "Hi"},
    {"role": "assistant", "content": "Hello!"},
    # Complex turn re-enables thinking
    {"role": "user", "content": "<|think_on|> Analyze this code..."}
]
```

### Agent Mode Recommendation

For agent use cases (Claude Code, Cursor, etc.), we recommend:

```yaml
# vLLM profile settings
max_model_len: 155648        # 152K — enough for multi-turn agent context
enable_prefix_caching: false  # More context capacity (see note)
gpu_memory_utilization: 0.97  # Maximize available VRAM
```

System prompt template:
```
You are a {role}. {instructions}
<|think_off|>  # Default: no thinking for speed
# Use <|think_on|> when facing complex reasoning tasks
```

### Temperature Settings

| Use Case | Temperature | top_p | Notes |
|----------|------------|-------|-------|
| Code generation | 0.6 | 0.95 | Deterministic output |
| Agent reasoning | 0.6 | 0.95 | Consistent tool calls |
| General chat | 1.0 | 0.95 | Creative responses |
| Quick Q&A (no thinking) | 0.7 | 0.80 | Fast, concise answers |
