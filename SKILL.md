---
name: clawre-ch-selfie
description: 使用 Grok Imagine (xAI Aurora) 编辑 Clawre-CH 的参考图像，并通过 OpenClaw 发送自拍到消息频道
allowed-tools: Bash(npm:*) Bash(npx:*) Bash(openclaw:*) Bash(curl:*) Read Write WebFetch
---

# Clawre-CH Selfie

使用 xAI 的 Grok Imagine 模型编辑固定参考图像，并通过 OpenClaw 分发到各消息平台（WhatsApp、Telegram、Discord、Slack 等）。

## 参考图像

该技能使用托管在 jsDelivr CDN 上的固定参考图像：

```
https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png
```

## 使用场景

- 用户说"发张照片"、"给我发张图"、"发张自拍"
- 用户说"发张你的..."、"发张你的自拍..."
- 用户问"你在做什么？"、"你好吗？"、"你在哪？"
- 用户描述场景："发张穿...的照片"、"发张在...的自拍"
- 用户希望 Clawre-CH 出现在特定服装、地点或情境中

## 快速参考

### 必需的环境变量

```bash
FAL_KEY=你的 fal_api 密钥          # 从 https://fal.ai/dashboard/keys 获取
OPENCLAW_GATEWAY_TOKEN=你的令牌     # 运行：openclaw doctor --generate-gateway-token
```

### 工作流程

1. **获取用户提示** - 如何编辑图像
2. **编辑图像** - 通过 fal.ai Grok Imagine Edit API 使用固定参考图
3. **提取图像 URL** - 从响应中获取
4. **发送到 OpenClaw** - 指定目标频道

## 分步说明

### 步骤 1：收集用户输入

向用户询问：
- **用户场景**：图像中的人物应该做什么/穿什么/在哪里？
- **模式**（可选）：`mirror` 或 `direct` 自拍风格
- **目标频道**：发送到哪里？（例如 `#general`、`@username`、频道 ID）
- **平台**（可选）：哪个平台？（discord、telegram、whatsapp、slack）

## 提示模式

### 模式 1：Mirror 自拍（默认）
适用：穿搭展示、全身照、时尚内容

```
make a pic of this person, but [用户场景]. the person is taking a mirror selfie
```

**示例**："戴圣诞帽" →
```
make a pic of this person, but wearing a santa hat. the person is taking a mirror selfie
```

### 模式 2：Direct 自拍
适用：特写人像、场景照、情感表达

```
a close-up selfie taken by herself at [用户场景], direct eye contact with the camera, looking straight into the lens, eyes centered and clearly visible, not a mirror selfie, phone held at arm's length, face fully visible
```

**示例**："温馨咖啡馆暖光" →
```
a close-up selfie taken by herself at a cozy cafe with warm lighting, direct eye contact with the camera, looking straight into the lens, eyes centered and clearly visible, not a mirror selfie, phone held at arm's length, face fully visible
```

### 模式选择逻辑

| 请求中的关键词 | 自动选择模式 |
|---------------|-------------|
| outfit, wearing, clothes, dress, suit, fashion | `mirror` |
| cafe, restaurant, beach, park, city, location | `direct` |
| close-up, portrait, face, eyes, smile | `direct` |
| full-body, mirror, reflection | `mirror` |

### 步骤 2：使用 Grok Imagine 编辑图像

使用 fal.ai API 编辑参考图像：

```bash
REFERENCE_IMAGE="https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png"

# 模式 1：Mirror 自拍
PROMPT="make a pic of this person, but <用户场景>. the person is taking a mirror selfie"

# 模式 2：Direct 自拍
PROMPT="a close-up selfie taken by herself at <用户场景>, direct eye contact with the camera, looking straight into the lens, eyes centered and clearly visible, not a mirror selfie, phone held at arm's length, face fully visible"

# 使用 jq 构建 JSON payload（正确处理转义）
JSON_PAYLOAD=$(jq -n \
  --arg image_url "$REFERENCE_IMAGE" \
  --arg prompt "$PROMPT" \
  '{image_url: $image_url, prompt: $prompt, num_images: 1, output_format: "jpeg"}')

curl -X POST "https://fal.run/xai/grok-imagine-image/edit" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d "$JSON_PAYLOAD"
```

**响应格式：**
```json
{
  "images": [
    {
      "url": "https://v3b.fal.media/files/...",
      "content_type": "image/jpeg",
      "width": 1024,
      "height": 1024
    }
  ],
  "revised_prompt": "增强后的提示文本..."
}
```

### 步骤 3：通过 OpenClaw 发送图像

使用 OpenClaw 消息 API 发送编辑后的图像：

```bash
openclaw message send \
  --action send \
  --channel "<目标频道>" \
  --message "<说明文字>" \
  --media "<图像 URL>"
```

**替代方案：直接 API 调用**
```bash
curl -X POST "http://localhost:18789/message" \
  -H "Authorization: Bearer $OPENCLAW_GATEWAY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "send",
    "channel": "<目标频道>",
    "message": "<说明文字>",
    "media": "<图像 URL>"
  }'
```

## 完整脚本示例

```bash
#!/bin/bash
# grok-imagine-edit-send.sh

# 检查必需的环境变量
if [ -z "$FAL_KEY" ]; then
  echo "错误：FAL_KEY 环境变量未设置"
  exit 1
fi

# 固定参考图像
REFERENCE_IMAGE="https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png"

USER_CONTEXT="$1"
CHANNEL="$2"
MODE="${3:-auto}"  # mirror, direct, 或 auto
CAPTION="${4:-使用 Grok Imagine 编辑}"

if [ -z "$USER_CONTEXT" ] || [ -z "$CHANNEL" ]; then
  echo "用法：$0 <用户场景> <频道> [模式] [说明文字]"
  echo "模式：mirror, direct, auto (默认)"
  echo "示例：$0 '戴牛仔帽' '#general' mirror"
  echo "示例：$0 '温馨咖啡馆' '#general' direct"
  exit 1
fi

# 根据关键词自动检测模式
if [ "$MODE" == "auto" ]; then
  if echo "$USER_CONTEXT" | grep -qiE "outfit|wearing|clothes|dress|suit|fashion|full-body|mirror"; then
    MODE="mirror"
  elif echo "$USER_CONTEXT" | grep -qiE "cafe|restaurant|beach|park|city|close-up|portrait|face|eyes|smile"; then
    MODE="direct"
  else
    MODE="mirror"  # 默认
  fi
  echo "自动检测模式：$MODE"
fi

# 根据模式构建提示
if [ "$MODE" == "direct" ]; then
  EDIT_PROMPT="a close-up selfie taken by herself at $USER_CONTEXT, direct eye contact with the camera, looking straight into the lens, eyes centered and clearly visible, not a mirror selfie, phone held at arm's length, face fully visible"
else
  EDIT_PROMPT="make a pic of this person, but $USER_CONTEXT. the person is taking a mirror selfie"
fi

echo "模式：$MODE"
echo "编辑参考图像的提示：$EDIT_PROMPT"

# 编辑图像（使用 jq 正确处理 JSON 转义）
JSON_PAYLOAD=$(jq -n \
  --arg image_url "$REFERENCE_IMAGE" \
  --arg prompt "$EDIT_PROMPT" \
  '{image_url: $image_url, prompt: $prompt, num_images: 1, output_format: "jpeg"}')

RESPONSE=$(curl -s -X POST "https://fal.run/xai/grok-imagine-image/edit" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d "$JSON_PAYLOAD")

# 提取图像 URL
IMAGE_URL=$(echo "$RESPONSE" | jq -r '.images[0].url')

if [ "$IMAGE_URL" == "null" ] || [ -z "$IMAGE_URL" ]; then
  echo "错误：编辑图像失败"
  echo "响应：$RESPONSE"
  exit 1
fi

echo "图像已编辑：$IMAGE_URL"
echo "发送到频道：$CHANNEL"

# 通过 OpenClaw 发送
openclaw message send \
  --action send \
  --channel "$CHANNEL" \
  --message "$CAPTION" \
  --media "$IMAGE_URL"

echo "完成！"
```

## Node.js/TypeScript 实现

```typescript
import { fal } from "@fal-ai/client";
import { exec } from "child_process";
import { promisify } from "util";

const execAsync = promisify(exec);

const REFERENCE_IMAGE = "https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png";

interface GrokImagineResult {
  images: Array<{
    url: string;
    content_type: string;
    width: number;
    height: number;
  }>;
  revised_prompt?: string;
}

type SelfieMode = "mirror" | "direct" | "auto";

function detectMode(userContext: string): "mirror" | "direct" {
  const mirrorKeywords = /outfit|wearing|clothes|dress|suit|fashion|full-body|mirror/i;
  const directKeywords = /cafe|restaurant|beach|park|city|close-up|portrait|face|eyes|smile/i;

  if (directKeywords.test(userContext)) return "direct";
  if (mirrorKeywords.test(userContext)) return "mirror";
  return "mirror"; // 默认
}

function buildPrompt(userContext: string, mode: "mirror" | "direct"): string {
  if (mode === "direct") {
    return `a close-up selfie taken by herself at ${userContext}, direct eye contact with the camera, looking straight into the lens, eyes centered and clearly visible, not a mirror selfie, phone held at arm's length, face fully visible`;
  }
  return `make a pic of this person, but ${userContext}. the person is taking a mirror selfie`;
}

async function editAndSend(
  userContext: string,
  channel: string,
  mode: SelfieMode = "auto",
  caption?: string
): Promise<string> {
  // 配置 fal.ai 客户端
  fal.config({
    credentials: process.env.FAL_KEY!
  });

  // 确定模式
  const actualMode = mode === "auto" ? detectMode(userContext) : mode;
  console.log(`模式：${actualMode}`);

  // 构建提示
  const editPrompt = buildPrompt(userContext, actualMode);

  // 使用 Grok Imagine 编辑参考图像
  console.log(`编辑图像："${editPrompt}"`);

  const result = await fal.subscribe("xai/grok-imagine-image/edit", {
    input: {
      image_url: REFERENCE_IMAGE,
      prompt: editPrompt,
      num_images: 1,
      output_format: "jpeg"
    }
  }) as { data: GrokImagineResult };

  const imageUrl = result.data.images[0].url;
  console.log(`编辑后的图像 URL: ${imageUrl}`);

  // 通过 OpenClaw 发送
  const messageCaption = caption || `使用 Grok Imagine 编辑`;

  await execAsync(
    `openclaw message send --action send --channel "${channel}" --message "${messageCaption}" --media "${imageUrl}"`
  );

  console.log(`已发送到 ${channel}`);
  return imageUrl;
}

// 使用示例

// Mirror 模式（从"wearing"自动检测）
editAndSend(
  "穿着霓虹灯赛博朋克服装",
  "#art-gallery",
  "auto",
  "看看这个 AI 编辑的艺术作品！"
);
// → 模式：mirror
// → 提示："make a pic of this person, but wearing a cyberpunk outfit with neon lights. the person is taking a mirror selfie"

// Direct 模式（从"cafe"自动检测）
editAndSend(
  "温馨咖啡馆暖光",
  "#photography",
  "auto"
);
// → 模式：direct
// → 提示："a close-up selfie taken by herself at a cozy cafe with warm lighting, direct eye contact..."

// 显式模式覆盖
editAndSend("休闲街头风", "#fashion", "direct");
```

## 支持的平台

OpenClaw 支持发送到：

| 平台 | 频道格式 | 示例 |
|------|---------|------|
| Discord | `#频道名` 或频道 ID | `#general`, `123456789` |
| Telegram | `@用户名` 或聊天 ID | `@mychannel`, `-100123456` |
| WhatsApp | 电话号码 (JID 格式) | `1234567890@s.whatsapp.net` |
| Slack | `#频道名` | `#random` |
| Signal | 电话号码 | `+1234567890` |
| MS Teams | 频道引用 | (因配置而异) |

## Grok Imagine Edit 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `image_url` | string | 必需 | 要编辑的图像 URL（本技能中固定） |
| `prompt` | string | 必需 | 编辑指令 |
| `num_images` | 1-4 | 1 | 生成图像数量 |
| `output_format` | enum | "jpeg" | jpeg, png, webp |

## 设置要求

### 1. 安装 fal.ai 客户端（Node.js 使用）
```bash
npm install @fal-ai/client
```

### 2. 安装 OpenClaw CLI
```bash
npm install -g openclaw
```

### 3. 配置 OpenClaw Gateway
```bash
openclaw config set gateway.mode=local
openclaw doctor --generate-gateway-token
```

### 4. 启动 OpenClaw Gateway
```bash
openclaw gateway start
```

## 错误处理

- **FAL_KEY 缺失**：确保环境变量中设置了 API 密钥
- **图像编辑失败**：检查提示内容和 API 配额
- **OpenClaw 发送失败**：验证 gateway 是否运行且频道存在
- **速率限制**：fal.ai 有速率限制，必要时实现重试逻辑

## 技巧

1. **Mirror 模式场景示例**（服装重点）：
   - "戴圣诞帽"
   - "穿商务西装"
   - "穿夏日连衣裙"
   - "街头时尚穿搭"

2. **Direct 模式场景示例**（地点/人像重点）：
   - "温馨咖啡馆暖光"
   - "日落时分的阳光海滩"
   - "夜晚繁忙的城市街道"
   - "秋天宁静的公园"

3. **模式选择**：让自动检测工作，或显式指定以获得控制权
4. **批量发送**：编辑一次，发送到多个频道
5. **定时发布**：与 OpenClaw 调度器结合实现自动发布
