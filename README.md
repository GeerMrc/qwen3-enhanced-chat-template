# Qwen3.6 Enhanced Chat Template

**[中文文档](README_CN.md)** | English

An enhanced and hardened [Qwen3.6](https://huggingface.co/collections/Qwen/qwen36-67e4c11b407c) Jinja2 chat template that fixes **9 bugs** from the official template and adds **dynamic thinking toggle**, **defensive type checking**, and **multi-engine compatibility**.

Based on the excellent [Qwen-Fixed-Chat-Templates](https://github.com/froggeric/Qwen-Fixed-Chat-Templates) project by froggeric, with additional hardening and enhancements.

## Quick Start

### vLLM

```yaml
# In your vLLM config YAML
chat_template: /path/to/chat_template.jinja
```

Or via CLI:
```bash
vllm serve Qwen3.6-27B-FP8 --chat_template /path/to/chat_template.jinja
```

### llama.cpp / LM Studio

Place `chat_template.jinja` alongside your model files, or set `tokenizer_config.json` → `chat_template` to the file contents.

## What's Fixed

| # | Bug | Impact | Fix |
|---|-----|--------|-----|
| 1 | No defensive type check on content items | Non-dict items crash the C++ engine (llama.cpp/LM Studio) | Added `item is not mapping` guard with descriptive error |
| 2 | `add_vision_id` accessed without `is defined` check | Crashes when variable is not set | Safe access: `add_vision_id is defined and add_vision_id` |
| 3 | `developer` role not accepted | OpenAI-compatible API calls with `developer` role fail | Added `developer` as accepted role alongside `system` |
| 4 | No `video_url` key support | Video inputs via `video_url` key are ignored | Added `'video_url' in item` detection |
| 5 | `raise_exception('No user query found')` on all-tool-result messages | Agent frameworks that inject tool-only message chains crash | Graceful handling + `preserve_thinking` flag override |
| 6 | Solo `<think` tag without closing `</think` | Incomplete thinking block causes parsing errors | Handle standalone `<think` by splitting and extracting content |
| 7 | Empty reasoning_content rendered even when empty | Wastes context tokens with empty `<think...\n</think` blocks | Added `reasoning_content and (...)` non-empty check |
| 8 | No tool call name validation | Missing function names produce malformed output | Added `tool_call.name` presence check |
| 9 | No tool call arguments type validation | Non-dict arguments cause silent malformation | Added `arguments is mapping` check with clear error |

## New Features

### Dynamic Thinking Toggle

Switch thinking mode on/off at runtime using special tokens in any message:

```python
# Disable thinking for fast responses
messages = [
    {"role": "system", "content": "You are helpful. <|think_off|>"},
    {"role": "user", "content": "What is 2+2?"}
]

# Re-enable thinking for complex queries
messages = [
    {"role": "system", "content": "You are helpful. <|think_off|>"},
    {"role": "user", "content": "Quick: what is 2+2?"},           # no thinking
    {"role": "assistant", "content": "4"},
    {"role": "user", "content": "<|think_on|> Prove Fermat's theorem"}  # thinking ON
]
```

### `developer` Role Support

Fully compatible with OpenAI API's `developer` role:

```python
messages = [
    {"role": "developer", "content": "You are a code assistant."},
    {"role": "user", "content": "Write a function"}
]
```

### Enhanced Error Messages

All `raise_exception` calls now include context about what went wrong, making debugging significantly easier:

```
# Before (official template):
Unexpected item type in content.

# After (enhanced):
Unexpected content item: expected a mapping (dict), got 42.
```

### Tool Call Validation

- Function name presence check
- Arguments type validation (must be a dict/mapping)
- Tool message ordering validation (must follow `assistant` or `tool`)

## Thinking Mode Control

| Method | How | Scope |
|--------|-----|-------|
| `<|think_off|>` in message content | Insert in any message | All subsequent turns |
| `<|think_on|>` in message content | Insert in any message | All subsequent turns |
| `enable_thinking: false` (vLLM) | Template parameter | Generation prompt only |
| `preserve_thinking: true` (vLLM) | Template parameter | History thinking blocks preserved |

The template uses a state machine (`ns_flags.enable_thinking`) that persists across all messages, allowing fine-grained per-turn control.

## Compatibility

| Engine | Status | Notes |
|--------|--------|-------|
| vLLM >= 0.6 | Tested | Primary testing platform |
| llama.cpp | Compatible | Defensive checks prevent C++ engine crashes |
| LM Studio | Compatible | Same as llama.cpp |
| Ollama | Compatible | Uses same Jinja2 engine |
| SGLang | Should work | Same Jinja2 template engine |

## File Structure

```
chat_template.jinja       # The enhanced template (204 lines vs official 153 lines)
README.md                 # This file (English)
README_CN.md              # Chinese documentation
OPTIMIZATION_DETAILS.md   # Detailed technical analysis of all changes
CLIENT_GUIDE.md           # Client integration guide with examples
LICENSE                   # MIT License
```

## Credits

- **Base fixes**: [froggeric/Qwen-Fixed-Chat-Templates](https://github.com/froggeric/Qwen-Fixed-Chat-Templates) — 9 bug fixes from the community
- **Additional hardening**: Defensive type checking, dynamic thinking toggle, tool call validation, `video_url` support, enhanced error messages
- **Testing**: 2x RTX 3090, vLLM v0.20.1rc1.dev36, Qwen3.6-27B-FP8

## License

MIT License — see [LICENSE](LICENSE).
