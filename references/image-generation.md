# 图片生成指南

Geoify 支持多层级图片生成策略，优先使用 OpenClaw 内置能力。

## 生成优先级

按以下顺序尝试，成功则停止：

```
1. OpenClaw 内置模型 → 2. OpenAI DALL-E → 3. Unsplash 图库 → 4. 提示用户手动上传
```

## 配置方式

### 推荐配置（自动降级）

```json
{
  "image_generation": {
    "priority": ["openclaw", "openai", "unsplash"],
    
    "openclaw": {
      "enabled": true,
      "fallback_on_error": true
    },
    
    "openai": {
      "enabled": true,
      "api_key": "sk-...",
      "model": "dall-e-3"
    }
  }
}
```

---

## 方案 1：OpenClaw 内置模型（优先）

**无需额外配置**，自动检测 OpenClaw 是否支持图像生成。

### 工作原理

1. **检测能力**：检查 OpenClaw 是否配置图像生成模型
2. **生成图片**：使用 OpenClaw 内置能力生成
3. **错误处理**：如果生成失败，自动降级到 OpenAI DALL-E

### 配置

```json
{
  "image_generation": {
    "openclaw": {
      "enabled": true,
      "size": "1792x1024",
      "fallback_on_error": true
    }
  }
}
```

**参数**：
- `enabled`: 是否启用
- `size`: 图片尺寸
- `fallback_on_error`: 失败时是否降级到其他方案

---

## 方案 2：OpenAI DALL-E（备选）

当 OpenClaw 无法生成或失败时，使用 OpenAI。

### 配置

```json
{
  "image_generation": {
    "openai": {
      "enabled": true,
      "api_key": "sk-your-api-key",
      "model": "dall-e-3",
      "size": "1792x1024",
      "quality": "standard",
      "style": "vivid"
    }
  }
}
```

**获取 API Key**：https://platform.openai.com/api-keys

**参数**：
| 参数 | 选项 | 推荐 |
|------|------|------|
| model | `dall-e-3`, `dall-e-2` | `dall-e-3` |
| size | `1024x1024`, `1792x1024`, `1024x1792` | `1792x1024` |
| quality | `standard`, `hd` | `standard` |
| style | `vivid`, `natural` | `vivid` |

**费用**：
- 1024x1024: $0.04/张
- 1792x1024: $0.08/张
- HD 质量: 2 倍价格

---

## 方案 3：Unsplash（免费图库）

当上述方案都不可用时，搜索免费图库。

### 配置

```json
{
  "image_generation": {
    "unsplash": {
      "enabled": true,
      "access_key": "your-unsplash-access-key",
      "orientation": "landscape"
    }
  }
}
```

**获取 Key**：https://unsplash.com/developers → Register

**限制**：每月 50 次请求

---

## 提示词生成

如果用户**没有提供关键词**，AI 自动根据文章生成。

### 生成流程

1. **提取主题**：从标题和摘要提取核心主题
2. **确定风格**：根据文章类型匹配视觉风格
3. **构建提示词**：组合主题 + 风格 + 质量词
4. **生成图片**：按优先级调用生成服务

### 风格映射

| 文章类型 | 视觉风格 | 提示词特征 |
|---------|---------|-----------|
| 技术教程 | 现代科技、扁平化 | modern tech illustration, clean minimal design... |
| 产品评测 | 产品摄影、专业 | professional product photography, studio lighting... |
| 行业分析 | 数据可视化、商务 | business data visualization, infographic style... |
| 编程开发 | 代码元素、科技感 | coding concept illustration, abstract technology... |
| 生活方式 | 温馨、自然 | lifestyle photography, natural lighting... |

### 示例

**文章标题**: "React 19 新特性完全指南"

**生成提示词**:
```
Modern tech blog header illustration featuring React logo and futuristic UI components, 
clean minimal design, blue and purple gradient background, floating code snippets, 
digital interface elements, professional tech aesthetic, high quality, 4k, detailed
```

---

## 输出规范

### 文件命名

```
articles/[topic]/
├── draft.md
├── featured-image.png      # 主图
└── featured-image-src.txt  # 图片来源记录
```

### 图片来源记录

生成后自动记录来源：

```
# featured-image-src.txt
Source: openclaw
Model: kimi-image-generator
Generated: 2024-03-15T10:30:00Z
Prompt: modern tech illustration featuring...
```

---

## 完整配置示例

### 全自动模式（推荐）

```json
{
  "image_generation": {
    "priority": ["openclaw", "openai", "unsplash"],
    
    "openclaw": {
      "enabled": true,
      "fallback_on_error": true
    },
    
    "openai": {
      "enabled": true,
      "api_key": "sk-...",
      "model": "dall-e-3",
      "size": "1792x1024"
    },
    
    "unsplash": {
      "enabled": true,
      "access_key": "..."
    }
  }
}
```

### 仅 OpenClaw 模式

如果用户只想使用 OpenClaw，不配置其他：

```json
{
  "image_generation": {
    "priority": ["openclaw"],
    
    "openclaw": {
      "enabled": true,
      "fallback_on_error": false
    }
  }
}
```

> 如果 OpenClaw 无法生成，会提示用户手动上传图片。

### 仅 OpenAI 模式

```json
{
  "image_generation": {
    "priority": ["openai"],
    
    "openai": {
      "enabled": true,
      "api_key": "sk-...",
      "model": "dall-e-3"
    }
  }
}
```

---

## 故障处理

| 场景 | 处理方式 |
|------|---------|
| OpenClaw 不可用 | 自动降级到 OpenAI |
| OpenAI 额度不足 | 自动降级到 Unsplash |
| Unsplash 限额用完 | 提示用户手动上传 |
| 所有方案失败 | 生成无配图的文章，提示用户后续补充 |

---

## 费用估算

| 方案 | 费用 | 推荐场景 |
|------|------|---------|
| OpenClaw 内置 | 免费（如已配置）| 首选方案 |
| OpenAI DALL-E 3 | $0.04-0.08/张 | 高质量需求 |
| Unsplash | 免费（50次/月）| 预算有限 |
| 手动上传 | 免费 | 有现成图片 |
