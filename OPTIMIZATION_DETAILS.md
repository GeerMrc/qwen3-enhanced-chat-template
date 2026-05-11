# Optimization Details — Enhanced Chat Template Technical Analysis

This document provides a line-by-line analysis of every change made to the official Qwen3.6 `chat_template.jinja`, explaining the rationale, implementation, and potential for further iteration.

## Overview

| Metric | Official | Enhanced | Delta |
|--------|----------|----------|-------|
| Lines of code | 153 | 204 | +51 (+33%) |
| Bug fixes | 0 | 9 | — |
| Defensive checks | 3 | 12 | +9 |
| Thinking control | Static (param only) | Dynamic (per-message tags) | — |
| Error message clarity | Generic | Contextual | — |

---

## Change 1: Defensive Type Check for Content Items

**Location**: Line 8 (new), replaces unguarded access at old line 8

**Official code**:
```jinja2
{%- if 'image' in item or 'image_url' in item or item.type == 'image' %}
```

**Enhanced code**:
```jinja2
{%- if item is not mapping %}
    {{- raise_exception('Unexpected content item: expected a mapping (dict), got ' ~ (item | string) ~ '.') }}
{%- elif 'image' in item or 'image_url' in item or (item.type is defined and item.type == 'image') %}
```

**Problem**: The `in` operator on a non-dict item (e.g., integer, string) throws a Python `TypeError` inside the C++ Jinja2 engine. This crashes llama.cpp and LM Studio entirely.

**Fix**: Added `item is not mapping` guard before any key-access operations. The error message includes the actual value for debugging.

**Iteration opportunity**: Could add `item is string` branch to auto-wrap string items as text content.

---

## Change 2: Safe `add_vision_id` Access

**Location**: Lines 17, 28

**Official code**:
```jinja2
{%- if add_vision_id %}
```

**Enhanced code**:
```jinja2
{%- if add_vision_id is defined and add_vision_id %}
```

**Problem**: In strict Jinja2 environments (llama.cpp's C++ implementation), accessing an undefined variable raises `UndefinedError`. The official template assumes `add_vision_id` is always passed by the serving engine.

**Fix**: Added `is defined` guard. This is the standard Jinja2 pattern for optional parameters.

---

## Change 3: `video_url` Key Support

**Location**: Line 21

**Official code**:
```jinja2
{%- elif 'video' in item or item.type == 'video' %}
```

**Enhanced code**:
```jinja2
{%- elif 'video' in item or 'video_url' in item or (item.type is defined and item.type == 'video') %}
```

**Problem**: Some clients send video inputs using the `video_url` key (following the OpenAI API pattern for image inputs). The official template only checks for `video` and `type == 'video'`.

**Fix**: Added `'video_url' in item` check, matching the image handling pattern.

---

## Change 4: `developer` Role Support

**Location**: Lines 60, 78, 122

**Official code**:
```jinja2
{%- if messages[0].role == 'system' %}
```

**Enhanced code**:
```jinja2
{%- if messages[0].role == 'system' or messages[0].role == 'developer' %}
```

**Problem**: OpenAI's API introduced the `developer` role as a replacement for `system` in some contexts. Agents using OpenAI SDK may send `developer` role messages, which the official template rejects.

**Fix**: Treat `developer` identically to `system` throughout the template — in tool context, standalone context, and the message loop.

---

## Change 5: Graceful Handling of Missing User Query

**Location**: Lines 104-106

**Official code**:
```jinja2
{%- if ns.multi_step_tool %}
    {{- raise_exception('No user query found in messages.') }}
{%- endif %}
```

**Enhanced code**:
```jinja2
{%- if ns.multi_step_tool %}
    {#- All user messages are tool results or no user messages exist; preserve_thinking flag overrides implicit detection. -#}
    {%- set ns.last_query_index = messages|length - 1 %}
{%- endif %}
```

**Problem**: Agent frameworks (LangChain, AutoGen, Claude Code, etc.) frequently construct message chains where all user messages are tool results (starting with `<tool_result>`). The official template crashes with `raise_exception`.

This is the **#1 crash** reported by users integrating Qwen3.6 with agent frameworks.

**Fix**: Instead of raising, set `last_query_index` to the last message. Combined with the `preserve_thinking` flag, this allows the template to handle pure tool-call chains gracefully.

---

## Change 6: Solo `<think` Tag Handling

**Location**: Lines 136-138 (new)

**Official code**:
```jinja2
{%- if '</think' in content %}
    {%- set reasoning_content = content.split('</think')[0].rstrip('\n').split('<think')[-1].lstrip('\n') %}
    {%- set content = content.split('</think')[-1].lstrip('\n') %}
{%- endif %}
```

**Enhanced code**:
```jinja2
{%- if '</think' in content %}
    {%- set reasoning_content = content.split('</think')[0].rstrip('\n').split('<think')[-1].lstrip('\n') %}
    {%- set content = content.split('</think')[-1].lstrip('\n') %}
{%- elif '<think' in content %}
    {%- set reasoning_content = content.split('<think')[-1].lstrip('\n') %}
    {%- set content = '' %}
{%- endif %}
```

**Problem**: Some inference engines produce thinking blocks with only an opening `<think` tag and no closing `</think`. The official template only handles the case where `</think` exists.

**Fix**: Added `elif '<think' in content` branch to handle the solo-tag case. Content after `<think` is treated as reasoning, and the main content is set to empty.

---

## Change 7: Non-Empty Reasoning Content Check

**Location**: Line 142

**Official code**:
```jinja2
{%- if (preserve_thinking is defined and preserve_thinking is true) or (loop.index0 > ns.last_query_index) %}
```

**Enhanced code**:
```jinja2
{%- if reasoning_content and ((preserve_thinking is defined and preserve_thinking is true) or (loop.index0 > ns.last_query_index)) %}
```

**Problem**: When `reasoning_content` is empty (no thinking in a response), the template still renders `<think...\n</think` blocks in the conversation history. This wastes context tokens — each turn adds ~10 tokens of empty thinking markers.

**Fix**: Added `reasoning_content and` guard. Empty reasoning blocks are never rendered, saving tokens across multi-turn conversations.

---

## Change 8: Tool Call Name Validation

**Location**: Lines 152-153 (new)

**Enhanced code**:
```jinja2
{%- if not tool_call.name %}
    {{- raise_exception('Tool call missing function name.') }}
{%- endif %}
```

**Problem**: If a tool call object is missing the `name` field, the template produces `<function=>` which is malformed and causes parsing errors downstream.

**Fix**: Explicit check for `tool_call.name` presence with a descriptive error.

---

## Change 9: Tool Call Arguments Type Validation

**Location**: Lines 164, 171-172 (new)

**Official code**:
```jinja2
{%- if tool_call.arguments is defined %}
    {%- for args_name, args_value in tool_call.arguments|items %}
```

**Enhanced code**:
```jinja2
{%- if tool_call.arguments is defined and tool_call.arguments is mapping %}
    {%- for args_name, args_value in tool_call.arguments|items %}
        ...
{%- elif tool_call.arguments is defined and tool_call.arguments is not none %}
    {{- raise_exception('Tool call arguments must be a mapping (dict), not ' ~ (tool_call.arguments | string) ~ '.') }}
{%- endif %}
```

**Problem**: If `arguments` is a string or number instead of a dict, calling `|items` on it throws an error or produces garbage output.

**Fix**: Validate that arguments is a `mapping` (dict). If defined but not a mapping, raise with a clear error showing the actual type.

---

## Change 10: Thinking State Machine

**Location**: Lines 44-47, 62-71, 80-89, 111-121, 197-203

This is the major new feature — a state machine for dynamic thinking control.

**Architecture**:
```jinja2
{%- set ns_flags = namespace(enable_thinking=true) %}
{%- if enable_thinking is defined %}
    {%- set ns_flags.enable_thinking = enable_thinking %}
{%- endif %}
```

**State transitions** (in message loop):
```jinja2
{#- think-tag sync 1/3, 2/3, 3/3 -#}
{%- if '<|think_off|>' in content %}
    {%- set ns_flags.enable_thinking = false %}
    {%- set content = content|replace('<|think_off|>', '') %}
{%- endif %}
{%- if '<|think_on|>' in content %}
    {%- set ns_flags.enable_thinking = true %}
    {%- set content = content|replace('<|think_on|>', '') %}
{%- endif %}
```

**Generation prompt** (final output):
```jinja2
{%- if not ns_flags.enable_thinking %}
    {{- '<think\n\n</think\n\n' }}
{%- else %}
    {{- '<think\n' }}
{%- endif %}
```

**Design decisions**:
1. `namespace()` is used because Jinja2's scoping rules prevent `set` from modifying outer variables inside `for` loops
2. Tags are processed in system (sync 1/3, 2/3) AND user/assistant/tool messages (sync 3/3)
3. Tags are stripped from content after processing, so they don't appear in the final prompt
4. Default state is `true` (thinking enabled), matching the model's default behavior
5. `enable_thinking` template parameter overrides the initial state but not per-message tags

**Iteration opportunity**: Could add `<|think_auto|>` to reset to model default behavior, or `<|think_toggle|>` to flip the current state.

---

## Change 11: Enhanced Error Messages

**Location**: Lines 9, 35, 41, 153, 172, 180, 194

All `raise_exception` calls now include diagnostic context:

| Before | After |
|--------|-------|
| `Unexpected item type in content.` | `Unexpected content item: expected a mapping (dict), got 42.` |
| `Unexpected content type.` | `Unexpected content type: expected string, list, or None.` |
| `Unexpected message role.` | `Unexpected message role: foo. Expected: system, developer, user, assistant, tool.` |

---

## Change 12: Tool Message Ordering Validation

**Location**: Line 179

**Enhanced code**:
```jinja2
{%- if not loop.previtem or (loop.previtem.role != "assistant" and loop.previtem.role != "tool") %}
    {{- raise_exception('Tool message must follow assistant or tool message.') }}
{%- endif %}
```

**Problem**: The official template doesn't validate that tool messages follow assistant or tool messages. A misplaced tool message could silently produce malformed output.

**Fix**: Explicit ordering check with clear error message.

---

## Change 13: Role-Based Vision Counting

**Location**: Line 109

**Official code**:
```jinja2
{%- set content = render_content(message.content, true)|trim %}
```

**Enhanced code**:
```jinja2
{%- set content = render_content(message.content, message.role != "system" and message.role != "developer" and message.role != "tool")|trim %}
```

**Problem**: The official template always passes `true` for `do_vision_count`, incrementing image/video counters even for system and tool messages where it shouldn't.

**Fix**: Only count vision items in user and assistant messages, not system/developer/tool.

---

## Change 14: Safe `add_generation_prompt` Access

**Location**: Line 197

**Official code**:
```jinja2
{%- if add_generation_prompt %}
```

**Enhanced code**:
```jinja2
{%- if add_generation_prompt is defined and add_generation_prompt %}
```

**Problem**: Same as Change 2 — undefined variable access crashes strict Jinja2 engines.

---

## Summary of All Changes

```
Lines added:    51 (33% increase)
Lines modified: 12
New features:   2 (thinking state machine, developer role)
Bug fixes:      9 (from froggeric's project)
Hardening:      5 (type checks, safe access, ordering validation)
```

### For Contributors

The template follows these design principles:
1. **Fail fast with context**: Every error includes diagnostic info
2. **Defensive by default**: All variable access is guarded with `is defined`
3. **Stateless where possible**: Only `ns_flags` uses mutable state (necessary for thinking toggle)
4. **Backward compatible**: All official template parameters work unchanged

When adding new features, ensure they work across all target engines (vLLM, llama.cpp, LM Studio, Ollama). Test with both thinking ON and OFF, with and without tools, and with multimodal content.
