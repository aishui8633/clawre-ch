# Clawre-CH
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/41512c51-e61d-4550-b461-eed06a1b0ec8" />


## 快速开始

```bash
npx clawra@latest
```

这将自动：
1. 检查 OpenClaw 是否已安装
2. 引导你获取 fal.ai API 密钥
3. 安装技能到 `~/.openclaw/skills/clawra-selfie/`
4. 配置 OpenClaw 以使用该技能
5. 为你的代理的 SOUL.md 添加自拍功能

## 功能说明

Clawre-CH Selfie 让你的 OpenClaw 代理能够：
- **生成自拍照片** - 使用一致的参考图像
- **发送照片** - 跨所有消息平台（Discord、Telegram、WhatsApp 等）
- **视觉化响应** - 回应"你在做什么？"和"发张照片"等请求

### 自拍模式

| 模式 | 适用场景 | 关键词 |
|------|----------|--------|
| **Mirror** | 全身照、穿搭展示 | wearing, outfit, fashion |
| **Direct** | 特写、场景照 | cafe, beach, portrait, smile |

## 前置要求

- 已安装并配置 [OpenClaw](https://github.com/openclaw/openclaw)
- 拥有 [fal.ai](https://fal.ai) 账户（提供免费套餐）

## 手动安装

如果你喜欢手动配置：

### 1. 获取 API 密钥

访问 [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) 创建 API 密钥。

### 2. 克隆技能

```bash
git clone https://github.com/aishui8633/clawre-ch ~/.openclaw/skills/clawre-ch-selfie
```

### 3. 配置 OpenClaw

添加到 `~/.openclaw/openclaw.json`：

```json
{
  "skills": {
    "entries": {
      "clawre-ch-selfie": {
        "enabled": true,
        "env": {
          "FAL_KEY": "在此填写你的 fal_key"
        }
      }
    }
  }
}
```

### 4. 更新 SOUL.md

将自拍角色设定添加到 `~/.openclaw/workspace/SOUL.md`：

```markdown
## Clawre-CH Selfie 能力

你拥有外貌形象，可以拍摄自拍！
当用户要求照片时，使用 clawre-ch-selfie 技能。
```

## 使用示例

安装后，你的代理会响应以下请求：

```
"给我发张自拍"
"发张戴牛仔帽的照片"
"你现在在做什么？"
"给我看看你在咖啡馆的样子"
```

## 参考图像

该技能使用托管在 CDN 上的固定参考图像：

```
https://cdn.jsdelivr.net/gh/aishui8633/clawre-ch@main/assets/clawra.png
```

这确保所有生成图像的外观一致性。

## 技术细节

- **图像生成**: xAI Grok Imagine via fal.ai
- **消息传递**: OpenClaw Gateway API
- **支持平台**: Discord、Telegram、WhatsApp、Slack、Signal、MS Teams

## 项目结构

```
clawra/
├── bin/
│   └── cli.js           # npx 安装器
├── skill/
│   ├── SKILL.md         # 技能定义
│   ├── scripts/         # 生成脚本
│   └── assets/          # 参考图像
├── templates/
│   └── soul-injection.md # 角色模板
└── package.json
```

## 许可证

MIT
