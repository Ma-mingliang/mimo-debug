# MiMo API 兼容性问题记录

本仓库用于记录 MiMo / `mimo-v2.5-pro` 接入 OpenAI-compatible API、Claude Code、Hermes 等客户端时遇到的细节问题，以及建议的修复方向和验收用例。

## 1. OpenAI-compatible API 空回复问题

### 背景

MiMo / `mimo-v2.5-pro` 在 OpenAI-compatible API 下可能把真实回复放在 `reasoning_content` 字段中，而 `content` 为空。

这会导致两类问题：

- 非流式响应：客户端只读 `message.content`，最终显示为空回复。
- 流式响应：客户端只拼接 `delta.content`，但真实 token 在 `delta.reasoning_content` 中，最终也显示为空回复。

另外，在多轮工具调用场景中，MiMo 要求历史 assistant 消息中的 `reasoning_content` 被原样回传。否则下一轮请求可能返回：

```text
400: The reasoning_content in the thinking mode must be passed back to the API.
```

### 修复要求

#### 非流式响应解析

当 `message.content` 为空、但 `message.reasoning_content` 有内容时，客户端应 fallback 到 `reasoning_content` 作为可展示文本。

伪代码：

```ts
const content = message.content || message.reasoning_content || "";
```

#### 流式响应解析

流式增量中，如果 `delta.content` 为空但 `delta.reasoning_content` 有 token，应拼接 `delta.reasoning_content`。

伪代码：

```ts
const token = delta.content || delta.reasoning_content || "";
append(token);
```

#### conversation history 保存

保存 assistant message 时，不能丢弃 `reasoning_content`。

尤其是工具调用场景，assistant 消息可能同时包含：

- `content`
- `reasoning_content`
- `tool_calls`

这些字段都需要进入 conversation history。

#### 下一轮 messages 构造

下一轮构造 `messages` 时，如果历史 assistant message 存在 `tool_calls` 和 `reasoning_content`，必须把 `reasoning_content` 原样带回请求体。

不要只回传：

```json
{
  "role": "assistant",
  "content": "",
  "tool_calls": []
}
```

应保留类似结构：

```json
{
  "role": "assistant",
  "content": "",
  "reasoning_content": "previous reasoning content from MiMo",
  "tool_calls": []
}
```

### Provider compat 检测

兼容层需要识别 MiMo provider。

满足以下任一条件时，应启用 MiMo 兼容逻辑：

- `provider` 为 `xiaomi`
- `provider` 为 `xiaomi-coding`
- `provider` 为 `xiaomi-token-plan`
- `model` 包含 `mimo`
- `baseUrl` 包含 `xiaomimimo.com`

### MiMo 兼容配置

识别为 MiMo 后，建议设置：

```ts
thinkingFormat = "deepseek";
requiresReasoningContentOnAssistantMessages = true;
readReasoningContentAsFallback = true;
```

字段含义：

- `thinkingFormat = "deepseek"`：按 DeepSeek 类兼容格式处理 reasoning 字段。
- `requiresReasoningContentOnAssistantMessages = true`：历史 assistant 消息必须保留并回传 `reasoning_content`。
- `readReasoningContentAsFallback = true`：当 `content` 为空时，读取 `reasoning_content` 作为 fallback。

### 请求参数建议

请求 MiMo 时，除非明确需要深度思考，否则优先关闭 thinking：

```json
{
  "thinking": {
    "type": "disabled"
  }
}
```

这可以减少客户端误把 reasoning token 当作不可见内容处理的概率，也能降低多轮消息回传的复杂度。

如果用户明确需要深度思考，再开启对应 thinking 模式，并确保完整保存、回传 `reasoning_content`。

### 验收测试

至少覆盖以下输入：

```text
你好
```

```text
1+1=
```

```text
输出数字: 42
```

```text
请对下面答案打分，只输出 JSON
```

```text
多轮工具调用后继续追问
```

验收标准：

- 不能因为 `content` 为空就显示空回复。
- 非流式响应能 fallback 到 `reasoning_content`。
- 流式响应能拼接 `delta.reasoning_content`。
- conversation history 中 assistant message 保留 `reasoning_content`。
- 工具调用后的第二轮请求不会因为缺少 `reasoning_content` 返回 400。

## 2. Claude Code 接入 MiMo v2.5 Pro 的图片识别问题

具体问题描述与解决方案见：

- <https://github.com/Ma-mingliang/read-image>

### 问题现象

Claude Code 默认文本、代码请求使用 `mimo-v2.5-pro` 时，直传图片可能在 hook 有机会切换模型之前就被发送到当前模型。

如果当前模型是 `mimo-v2.5-pro`，图片请求可能失败，表现为模型不可用或无法识别图片。

### 根因

Claude Code 的 `UserPromptSubmit` hook 不能稳定拦截直传图片的首轮模型请求。

用户直接发送图片时，Claude Code 会先把图片作为多模态输入发给当前模型；如果当前模型不适合处理图片，hook 后续再切换模型已经太晚。

### 推荐方案

使用本地 Anthropic-compatible 代理，根据请求体是否真实包含图片来路由模型：

```text
Claude Code
  -> http://127.0.0.1:34567/anthropic
  -> https://token-plan-sgp.xiaomimimo.com/anthropic
```

代理逻辑：

- 默认文本、代码请求继续使用 `mimo-v2.5-pro`。
- 请求体中真实包含图片时，把 `model` 改写为 `mimo-v2.5`。
- 只有文本 `[Image #1]`、但没有真实图片对象时，不切换模型。
- DeepSeek 只在用户主动选择时使用，不作为默认入口。

### 图片检测信号

代理应递归检查请求 JSON。发现以下任一信号时，可认为请求包含图片：

- `type: "image"`
- `type: "image_url"`
- `type: "input_image"`
- 字段名为 `image_url`
- `media_type` / `mime_type` / `mimeType` 以 `image/` 开头
- `source.type: "base64"` 且媒体类型为图片

### 路径匹配注意事项

Claude Code 可能把请求发送到带查询参数的路径，例如：

```text
/anthropic/v1/messages?beta=true
```

代理判断是否为 Messages API 时，应先去掉 query string，再匹配纯路径是否以 `/v1/messages` 结尾。

推荐写法：

```python
from urllib.parse import urlsplit

clean_path = urlsplit(path).path
if not clean_path.rstrip("/").endswith("/v1/messages"):
    return raw_body, "", False
```

否则 `/v1/messages?beta=true` 会匹配失败，导致图片检测被跳过，图片请求仍然以 `mimo-v2.5-pro` 发出。

### 配置示例

Claude Code 配置中，`ANTHROPIC_BASE_URL` 应指向本地代理：

```json
{
  "model": "mimo-v2.5-pro",
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:34567/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<MIMO_TOKEN>",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "mimo-v2.5-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "mimo-v2.5-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "mimo-v2.5"
  }
}
```

注意：

- 不要把真实 token 写入仓库。
- 不要把 `ANTHROPIC_BASE_URL` 配回远程 MiMo 直连地址，否则直传图片仍可能绕过本地代理。
- hook 可以作为工具级辅助，但不应作为直传图片的主方案。

### 验证建议

代理应至少通过以下自测：

- 文本请求保持 `mimo-v2.5-pro`。
- 真实图片请求切换到 `mimo-v2.5`。
- `/anthropic/v1/messages?beta=true` 这种带 query 的路径也能正确识别。
- 只有文本 `[Image #1]` 时不误判为图片。

## 提交前安全检查

- 不提交 `.env`、`settings.json` 或任何包含密钥的文件。
- README 中只保留 `<MIMO_TOKEN>` 占位符。
- 代理或示例日志不打印 token。
- 测试用例不包含真实用户隐私数据。
