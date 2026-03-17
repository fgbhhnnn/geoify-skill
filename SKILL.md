---
name: geoify
description: GEO (Generative Engine Optimization) 内容优化与发布工具。帮助内容成为 ChatGPT、Perplexity、Claude 等 AI 引擎的引用来源。提供完整的 9 步工作流：分析、定义、研究、收集、写作、配图生成、审校、Schema 生成、自动发布到 WordPress。支持多站点 WordPress 管理，自动生成文章配图和结构化数据，自动将 Markdown 转换为 WordPress 兼容格式。Use when: (1) 需要创作 GEO 优化内容, (2) 需要生成文章配图, (3) 需要自动发布到 WordPress, (4) 需要评估 E-E-A-T 质量, (5) 需要生成 Schema.org 标记。
---

# Geoify - GEO 内容优化与发布

优化内容使其成为 AI 引擎的引用来源，并自动发布到 WordPress。

## 核心概念

**GEO vs SEO**:
- SEO: 优化内容在搜索引擎中的**排名**
- GEO: 优化内容使其成为 AI 引擎的**引用来源**

**E-E-A-T 四维度**:
- **Experience**: 内容基于亲身经历
- **Expertise**: 展示专业知识和技能
- **Authoritativeness**: 引用权威来源
- **Trustworthiness**: 数据可验证

## 初始化配置

### 1. WordPress 多站点配置

从 skill 复制配置模板到项目：

```bash
mkdir -p .geoify
cp geoify-skill/config/config.json .geoify/config.json
```

然后编辑 `.geoify/config.json`：

```json
{
  "wordpress": {
    "sites": [
      {
        "name": "tech-blog",
        "label": "技术博客",
        "url": "https://tech.example.com",
        "username": "admin",
        "password": "应用密码 (不是登录密码)",
        "default_category": 1,
        "default_status": "draft",
        "format": {
          "editor_type": "gutenberg",
          "convert_markdown": true,
          "add_block_classes": true
        }
      },
      {
        "name": "marketing-site",
        "label": "营销官网",
        "url": "https://www.example.com",
        "username": "editor",
        "password": "xxxx xxxx xxxx xxxx xxxx",
        "default_category": 5,
        "default_status": "publish",
        "format": {
          "editor_type": "gutenberg",
          "convert_markdown": true
        }
      }
    ]
  },
  "image_generation": {
    "priority": ["openclaw", "openai", "unsplash"],
    "openclaw": {
      "enabled": true,
      "fallback_on_error": true
    },
    "openai": {
      "enabled": true,
      "api_key": "sk-your-api-key",
      "model": "dall-e-3",
      "size": "1792x1024"
    }
  },
  "default_author": {
    "name": "作者名",
    "bio": "作者简介",
    "avatar": "https://..."
  }
}
```

**获取 WordPress 应用密码**：
1. 登录 WordPress 后台
2. 用户 → 个人资料 → 应用密码
3. 生成新密码（格式：xxxx xxxx xxxx xxxx xxxx）
4. 保存到项目根目录的 `.geoify/config.json`

**配置加载优先级**：
1. 项目根目录 `.geoify/config.json`（优先）
2. Skill 内置模板 `geoify-skill/config/config.json`（默认）

### 2. 图片生成配置

**优先级顺序**：OpenClaw 内置 → OpenAI DALL-E → Unsplash 图库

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
      "api_key": "sk-your-openai-api-key",
      "model": "dall-e-3"
    }
  }
}
```

**说明**：
- **OpenClaw 内置**：优先使用，无需额外配置（如果 OpenClaw 支持图像生成）
- **OpenAI DALL-E**：OpenClaw 不可用时自动降级
- **Unsplash**：免费图库备选方案

### 3. WordPress 格式配置

```json
{
  "wordpress": {
    "sites": [
      {
        "format": {
          "editor_type": "gutenberg",
          "convert_markdown": true,
          "add_block_classes": true,
          "code_highlight": "syntaxhighlighter"
        }
      }
    ]
  }
}
```

**功能**：
- `convert_markdown`: 自动将 Markdown 转换为 WordPress HTML
- `editor_type`: `gutenberg` (古腾堡) 或 `classic` (经典编辑器)
- `add_block_classes`: 添加 Gutenberg block 样式类
- `code_highlight`: 代码高亮插件 (`syntaxhighlighter`/`prism`/`none`)

## 完整工作流

```
1. /geo.analyze    → 分析 GEO 现状
2. /geo.specify    → 定义内容目标
3. /geo.research   → 研究竞争对手 (可选)
4. /geo.collect    → 收集素材
5. /geo.write      → 生成文章 + 配图 + Schema + WordPress HTML
6. /geo.review     → E-E-A-T 审校
7. /geo.publish    → 发布到 WordPress
```

## 核心命令

### /geo.write - 写作 + 配图 + WordPress 格式

生成文章内容，同时生成 WordPress 兼容的 HTML 格式。

**输出文件**:
```
articles/[topic]/
├── draft.md              # Markdown 源文件
├── draft.html            # WordPress HTML 格式 ⭐
├── featured-image.png    # 特色图片
├── schema.json           # Schema.org 数据
└── schema.html           # HTML 嵌入代码
```

**WordPress HTML 特点**:
- ✅ Markdown 标题 (`##`) 转换为 `<h2 class="wp-block-heading">`
- ✅ Markdown 表格转换为 `<figure class="wp-block-table"><table>`
- ✅ 代码块转换为 `<pre class="wp-block-code">`
- ✅ 列表添加 `<ul class="wp-block-list">` 样式
- ✅ 完全兼容 Gutenberg 编辑器

**图片生成规则**:
1. **生成优先级**：OpenClaw 内置 → OpenAI DALL-E → Unsplash → 提示手动上传
2. **提示词生成**：如果没有提供关键词，AI 根据文章自动生成
3. **自动降级**：如果当前方案失败，自动尝试下一方案
4. **输出尺寸**：1792x1024 横向配图（适合博客头图）

---

### /geo.publish - 发布到 WordPress

**直接发布命令**:
```
发布到 tech-blog
发布到 技术博客
publish to marketing-site
发到个人博客
```

**Skill 行为**:
1. 自动读取 `articles/[topic]/draft.html` (WordPress 格式)
2. 读取 `articles/[topic]/featured-image.png` 并上传
3. 读取 `articles/[topic]/schema.json` 嵌入文章头部
4. 使用 WordPress REST API 创建文章
5. 返回发布结果（文章链接、ID）

**发布配置**（可选参数）:
```json
{
  "status": "publish|draft|pending",
  "category": 5,
  "tags": ["GEO", "AI优化"],
  "schedule": "2024-03-20T10:00:00"
}
```

**输出**:
```
✅ 文章发布成功

📎 链接: https://tech-blog.com/2024/03/article-title/
🆔 ID: 1234
🖼️  特色图片: 已上传 (ID: 567)
📊 Schema: 已嵌入
📝 格式: WordPress HTML (Gutenberg)
```

---

### /geo.review - E-E-A-T 审校

评分四维度：
| 维度 | 目标 | 关键指标 |
|------|------|---------|
| Experience | 8/10 | 第一人称、具体细节 |
| Expertise | 8/10 | 代码示例、数据统计 |
| Authoritativeness | 8/10 | 权威引用、作者资质 |
| Trustworthiness | 9/10 | 数据可验证、完整引用 |

**自动修复**（可选）:
- 补充缺失的作者信息
- 添加时间戳
- 优化引用格式

---

## 项目结构

```
my-geo-project/
├── .geoify/
│   └── config.json          # WordPress + 图片生成配置
│
├── _analysis/               # GEO 分析报告
├── _knowledge_base/         # 调研资料
├── materials/               # 素材库
│   ├── raw/
│   └── indexed/
│
├── articles/                # 文章输出
│   └── [topic]/
│       ├── draft.md         # Markdown 源文件
│       ├── draft.html       # WordPress HTML ⭐
│       ├── featured-image.png
│       ├── schema.json
│       ├── schema.html
│       ├── eeat-score.json
│       └── review-report.md
│
└── profile/
    └── content-spec.json
```

## 快速示例

### 场景：创建并发布一篇技术文章

**用户**: "写一篇关于 React 19 新特性的文章，发布到技术博客"

**Skill 执行**:
1. `/geo.write` → 生成文章 + 配图 + Schema + **WordPress HTML**
2. `/geo.review` → 审校（如需要）
3. `/geo.publish` → 自动发布到 tech-blog

**结果**:
- ✅ 文章已发布到 WordPress
- ✅ 格式已转换为 Gutenberg HTML
- ✅ 表格、代码块正确显示
- ✅ 特色图片已上传
- ✅ Schema.org 数据已嵌入
- 📎 https://tech-blog.com/2024/03/react-19-features

---

## 详细参考

- **WordPress 格式**: [references/wordpress-format.md](references/wordpress-format.md)
- **WordPress 配置**: [references/wordpress-config.md](references/wordpress-config.md)
- **图片生成**: [references/image-generation.md](references/image-generation.md)
- **发布流程**: [references/publishing.md](references/publishing.md)
- **E-E-A-T 指南**: [references/eeat-guide.md](references/eeat-guide.md)
- **Schema 指南**: [references/schema-guide.md](references/schema-guide.md)
- **完整工作流**: [references/workflow.md](references/workflow.md)

## 环境要求

- Node.js >= 18
- WordPress 站点启用 REST API
- WordPress 应用密码（非登录密码）
- 图片生成 API 密钥（可选）
