# Geoify 完整工作流

## 标准工作流（推荐）

```
Step 1: /geo.analyze    → 分析话题
Step 2: /geo.specify    → 定义目标
Step 3: /geo.collect    → 收集素材
Step 4: /geo.write      → 写作 + 配图 + Schema
Step 5: /geo.review     → E-E-A-T 审校
Step 6: /geo.publish    → 发布到 WordPress
```

## 各步骤详解

### Step 1: /geo.analyze - GEO 分析

分析目标话题在 AI 引擎中的现状。

**输出**: `_analysis/[topic]-geo-analysis.md`
- AI 引用现状
- 竞争对手 Top 5
- 内容缺口
- GEO 机会建议

---

### Step 2: /geo.specify - 定义目标

明确 E-E-A-T 要求和内容策略。

**输出**: `profile/content-spec.json`
```json
{
  "topic": "React 19 新特性",
  "target_audience": "前端开发者",
  "author": {
    "name": "张三",
    "title": "资深前端工程师",
    "experience": "5年 React 开发经验"
  },
  "eeat_targets": {
    "experience": 8,
    "expertise": 8,
    "authoritativeness": 8,
    "trustworthiness": 9
  }
}
```

---

### Step 3: /geo.collect - 收集素材

收集真实数据和案例。

**输出**: `materials/indexed/[topic]/sources.json`
- 数据统计
- 真实案例
- 专家观点
- 代码示例

---

### Step 4: /geo.write - 写作 + 配图 + Schema

**核心步骤**，一次性完成：
1. 生成文章内容
2. **自动生成配图**（基于文章主题）
3. **自动生成 Schema**（无需用户干预）

**输出文件**:
```
articles/[topic]/
├── draft.md              # 文章正文
├── featured-image.png    # 特色图片（自动生成）
├── schema.json           # Schema.org 数据（自动生成）
└── schema.html           # HTML 嵌入代码（自动生成）
```

**图片生成**:
- 未提供关键词 → AI 根据文章自动生成提示词
- 使用配置的图片生成 provider
- 保存为 `featured-image.png`

**Schema 生成**:
- 自动检测内容类型（Article/HowTo/FAQPage）
- 从文章元数据提取字段
- 生成 JSON-LD 和 HTML 两个版本

---

### Step 5: /geo.review - E-E-A-T 审校

评估文章质量。

**评分标准**:
| 维度 | 目标 | 说明 |
|------|------|------|
| Experience | 8/10 | 第一人称、具体细节 |
| Expertise | 8/10 | 代码示例、数据统计 |
| Authoritativeness | 8/10 | 权威引用、作者资质 |
| Trustworthiness | 9/10 | 数据可验证、完整引用 |

**输出**:
- `eeat-score.json` - 评分结果
- `review-report.md` - 优化建议

**自动修复**（可选）:
- 补充缺失的作者信息
- 添加发布/更新时间
- 优化引用格式

---

### Step 6: /geo.publish - 发布

**直接发布到指定 WordPress 站点**。

**命令格式**:
```
发布到 [站点名]
```

**自动执行**:
1. 读取 `draft.md` → 文章内容
2. 读取 `featured-image.png` → 上传媒体库
3. 读取 `schema.json` → 嵌入文章头部
4. 调用 WordPress REST API → 创建文章
5. 设置特色图片和分类

**输出**:
```
✅ 发布成功

📎 链接: https://tech-blog.com/2024/03/article-title/
🆔 文章 ID: 1234
🖼️  图片: 已上传 (ID: 567)
📊 Schema: 已嵌入
```

---

## 快速工作流

### 场景：快速发布文章

如果已有素材或不需要深度分析：

```
Step 1: /geo.write      → 直接写作
Step 2: /geo.publish    → 直接发布
```

**适用情况**:
- 话题已明确
- 有现成素材
- 追求效率

---

## 完整工作流示例

### 用户指令

> "帮我写一篇关于 Python 异步编程的文章，发布到技术博客"

### Skill 执行流程

**Step 1**: `/geo.analyze "Python 异步编程"`
- 分析 ChatGPT/Perplexity 当前回答
- 识别竞争对手
- 输出分析报告

**Step 2**: `/geo.specify`
- 确定目标受众：中高级 Python 开发者
- 设定 E-E-A-T 目标
- 输出 content-spec.json

**Step 3**: `/geo.collect`
- 收集 asyncio 官方文档
- 收集性能测试数据
- 收集实际项目案例

**Step 4**: `/geo.write`
- 选择「教练模式」或「快速模式」
- 生成文章内容
- **自动生成配图**（基于"Python 异步编程"主题）
- **自动生成 Schema**（类型：Article）

**Step 5**: `/geo.review`
- 评估 E-E-A-T 得分
- 如果 ≥ 8.5，继续发布
- 如果 < 8.5，提示优化建议

**Step 6**: 用户说"发布到技术博客"
- 自动读取所有文件
- 上传图片到 WordPress
- 嵌入 Schema
- 发布文章
- 返回链接

---

## 配置要求

### 必需配置

`.geoify/config.json`:
```json
{
  "wordpress": {
    "sites": [
      {
        "name": "tech-blog",
        "url": "https://...",
        "username": "...",
        "password": "..."
      }
    ]
  },
  "image_generation": {
    "provider": "openai",
    "api_key": "sk-..."
  }
}
```

### 可选配置

- `default_author` - 默认作者信息
- `default_category` - 默认分类
- `default_status` - 默认发布状态

---

## 文件结构

```
my-geo-project/
├── .geoify/
│   └── config.json          # WordPress + 图片生成配置
│
├── _analysis/
│   └── [topic]-analysis.md
│
├── materials/
│   └── indexed/
│       └── [topic]/
│           └── sources.json
│
├── articles/
│   └── [topic]/
│       ├── draft.md         # 文章正文
│       ├── featured-image.png   # 配图 ⭐
│       ├── schema.json      # Schema ⭐
│       ├── schema.html      # Schema HTML ⭐
│       ├── eeat-score.json
│       └── review-report.md
│
└── profile/
    ├── content-spec.json
    └── schema/
```

> ⭐ 标记的文件在 `/geo.write` 步骤**自动生成**
