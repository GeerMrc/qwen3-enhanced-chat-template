# Qwen3.6 增强版 Chat Template

中文 | **[English](README.md)**

基于 [Qwen3.6](https://huggingface.co/collections/Qwen/qwen36-67e4c11b407c) 官方 Jinja2 Chat Template 的增强修复版本。修复了官方模板的 **9 个 Bug**，新增**动态思考模式切换**、**防御性类型检查**和**多引擎兼容**。

基于 froggeric 的优秀社区项目 [Qwen-Fixed-Chat-Templates](https://github.com/froggeric/Qwen-Fixed-Chat-Templates)，并进行了额外的防御性增强和功能扩展。

## 快速开始

### vLLM

```yaml
# 在 vLLM 配置 YAML 中
chat_template: /path/to/chat_template.jinja
```

或通过命令行：
```bash
vllm serve Qwen3.6-27B-FP8 --chat_template /path/to/chat_template.jinja
```

### llama.cpp / LM Studio

将 `chat_template.jinja` 放在模型文件旁边，或设置 `tokenizer_config.json` → `chat_template` 为文件内容。

## 修复的 9 个 Bug

| # | Bug | 影响 | 修复方式 |
|---|-----|------|----------|
| 1 | `\|items` filter 缺少防御性类型检查 | 非 dict 类型 content item 导致 C++ 引擎崩溃（llama.cpp/LM Studio） | 增加 `item is not mapping` 守卫检查 |
| 2 | `add_vision_id` 变量未做 `is defined` 检查 | 变量未定义时崩溃 | 安全访问: `add_vision_id is defined and add_vision_id` |
| 3 | `developer` role 被拒绝 | OpenAI 兼容 API 的 `developer` role 报错 | 将 `developer` 与 `system` 同等处理 |
| 4 | 不支持 `video_url` key | 通过 `video_url` 传入的视频被忽略 | 增加 `'video_url' in item` 检测 |
| 5 | 无用户消息时 `raise_exception` | Agent 框架注入纯工具调用链时崩溃 | 优雅处理 + `preserve_thinking` 标志覆盖 |
| 6 | 独立 `<think` 标签无闭合 | 不完整 thinking 块导致解析错误 | 处理独立 `<think` 标签的情况 |
| 7 | 空推理内容也被渲染 | 空的 `<think...\n</think` 浪费上下文 token | 增加 `reasoning_content and (...)` 非空检查 |
| 8 | 工具调用缺少名称校验 | 缺少函数名导致输出格式错误 | 增加 `tool_call.name` 存在性检查 |
| 9 | 工具调用参数无类型校验 | 非 dict 参数静默导致格式错误 | 增加 `arguments is mapping` 检查并给出清晰错误 |

## 新增功能

### 动态思考模式切换

使用特殊 token 在任意消息中动态开关思考模式：

```python
# 关闭思考 — 快速回答
messages = [
    {"role": "system", "content": "你是一个助手。<|think_off|>"},
    {"role": "user", "content": "2+2等于多少？"}
]

# 重新开启思考 — 复杂推理
messages = [
    {"role": "system", "content": "你是一个助手。<|think_off|>"},
    {"role": "user", "content": "快速回答: 2+2等于多少？"},  # 不思考
    {"role": "assistant", "content": "4"},
    {"role": "user", "content": "<|think_on|> 证明费马大定理"}  # 思考开启
]
```

### `developer` Role 支持

完全兼容 OpenAI API 的 `developer` role：

```python
messages = [
    {"role": "developer", "content": "你是一个代码助手。"},
    {"role": "user", "content": "写一个函数"}
]
```

### 增强的错误信息

所有 `raise_exception` 调用现在包含详细的上下文信息：

```
# 官方模板：
Unexpected item type in content.

# 增强版：
Unexpected content item: expected a mapping (dict), got 42.
```

### 工具调用验证

- 函数名称存在性检查
- 参数类型验证（必须是 dict/mapping）
- 工具消息顺序验证（必须在 `assistant` 或 `tool` 消息之后）

## 思考模式控制

| 方法 | 使用方式 | 作用范围 |
|------|----------|----------|
| 消息中的 `<|think_off|>` | 在任意消息中插入 | 后续所有轮次 |
| 消息中的 `<|think_on|>` | 在任意消息中插入 | 后续所有轮次 |
| `enable_thinking: false` (vLLM) | 模板参数 | 仅影响生成提示 |
| `preserve_thinking: true` (vLLM) | 模板参数 | 保留历史 thinking 块 |

模板使用状态机 (`ns_flags.enable_thinking`) 在所有消息间持久化，允许细粒度的逐轮控制。

## 兼容性

| 引擎 | 状态 | 备注 |
|------|------|------|
| vLLM >= 0.6 | 已测试 | 主要测试平台 |
| llama.cpp | 兼容 | 防御性检查防止 C++ 引擎崩溃 |
| LM Studio | 兼容 | 同 llama.cpp |
| Ollama | 兼容 | 使用相同的 Jinja2 引擎 |
| SGLang | 应兼容 | 相同的 Jinja2 模板引擎 |

## 文件结构

```
chat_template.jinja       # 增强版模板（204 行 vs 官方 153 行）
README.md                 # 英文文档
README_CN.md              # 本文档（中文）
OPTIMIZATION_DETAILS.md   # 所有修改的详细技术分析
CLIENT_GUIDE.md           # 客户端集成指南与示例
LICENSE                   # MIT License
```

## 致谢

- **基础修复**: [froggeric/Qwen-Fixed-Chat-Templates](https://github.com/froggeric/Qwen-Fixed-Chat-Templates) — 社区 9 个 Bug 修复
- **额外增强**: 防御性类型检查、动态思考切换、工具调用验证、`video_url` 支持、增强错误信息
- **测试环境**: 2x RTX 3090, vLLM v0.20.1rc1.dev36, Qwen3.6-27B-FP8

## 许可证

MIT License — 详见 [LICENSE](LICENSE)。
