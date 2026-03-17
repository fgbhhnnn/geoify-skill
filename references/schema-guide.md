# Schema.org 生成指南

Schema.org 结构化数据帮助搜索引擎和 AI 引擎理解内容语义，提高被引用的概率。

## 支持的 Schema 类型

### 1. Article (文章)

**适用场景**: 通用文章内容

**必需字段**:
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "文章标题",
  "author": {
    "@type": "Person",
    "name": "作者姓名"
  },
  "datePublished": "2024-01-15T00:00:00Z",
  "dateModified": "2024-01-15T10:00:00Z"
}
```

**可选字段**:
- `description`: 文章描述 (建议 150-160 字符)
- `image`: 文章配图 URL
- `keywords`: 关键词数组
- `wordCount`: 字数统计
- `inLanguage`: 语言代码 (如 zh-CN, en-US)
- `articleSection`: 文章分类
- `publisher`: 发布者信息

---

### 2. HowTo (教程)

**适用场景**: 步骤教程、操作指南

**必需字段**:
```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "教程标题",
  "description": "教程描述",
  "step": [
    {
      "@type": "HowToStep",
      "name": "步骤 1 标题",
      "text": "步骤详细说明",
      "url": "https://example.com/article#step1"
    }
  ]
}
```

**可选字段**:
- `totalTime`: 完成总时间 (ISO 8601 格式)
- `estimatedCost`: 预估成本
- `supply`: 所需材料
- `tool`: 所需工具

**步骤提取规则**:
- 从文章中的标题层级提取 (## 步骤 1)
- 每个步骤包含 name 和 text
- 可以添加 url 指向页面锚点

---

### 3. FAQPage (常见问题)

**适用场景**: FAQ 页面、问答内容

**必需字段**:
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "问题内容",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "答案内容"
      }
    }
  ]
}
```

**问答提取规则**:
- 从文章中的 Q&A 格式提取
- 或使用 ### 问题 / ### 答案 格式
- 每个问答对是一个 Question 对象

---

### 4. Review (评测)

**适用场景**: 产品评测、服务评价

**必需字段**:
```json
{
  "@context": "https://schema.org",
  "@type": "Review",
  "itemReviewed": {
    "@type": "Product",
    "name": "被评测产品名称"
  },
  "author": {
    "@type": "Person",
    "name": "评测者姓名"
  },
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": "4.5",
    "bestRating": "5"
  },
  "reviewBody": "评测内容"
}
```

**可选字段**:
- `positiveNotes`: 优点
- `negativeNotes`: 缺点
- `datePublished`: 评测日期

**itemReviewed 类型**:
- `Product`: 产品
- `SoftwareApplication`: 软件应用
- `Book`: 书籍
- `Movie`: 电影
- `Restaurant`: 餐厅

---

### 5. Person (人物)

**适用场景**: 人物介绍、作者简介

**必需字段**:
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "姓名",
  "description": "个人简介"
}
```

**可选字段**:
- `jobTitle`: 职位
- `worksFor`: 所属组织
- `alumniOf`: 毕业院校
- `knowsAbout`: 专业领域
- `sameAs`: 社交链接

---

## 类型检测规则

系统根据内容特征自动检测 Schema 类型：

| 类型 | 检测条件 |
|------|---------|
| HowTo | 包含 "步骤"、"Step"、"教程" 等关键词 + 有序步骤 |
| FAQPage | 包含 3 个以上问答对 |
| Review | 包含评分 + 优缺点分析 |
| Person | 标题为人名 + 个人简介内容 |
| Article | 默认类型 |

---

## 输出格式

### JSON-LD 文件
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "文章标题",
  ...
}
```
保存为: `[文章名]-schema.json`

### HTML 嵌入代码
```html
<!-- Schema.org JSON-LD -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  ...
}
</script>
```
保存为: `[文章名]-schema.html`

---

## 使用指南

### 嵌入到网页

1. 复制 `.schema.html` 文件内容
2. 粘贴到网页 `<head>` 或 `<body>` 中
3. 确保 JSON 格式正确

### 验证 Schema

使用 Google 工具验证：
- [Rich Results Test](https://search.google.com/test/rich-results)
- [Schema Markup Validator](https://validator.schema.org/)

### 常见错误

1. **缺少必需字段**: 确保所有必需字段已填充
2. **日期格式错误**: 使用 ISO 8601 格式 (`2024-01-15T00:00:00Z`)
3. **相对 URL**: 使用绝对 URL (`https://...`)
4. **JSON 语法错误**: 检查引号、逗号

---

## Schema.org 对 GEO 的影响

### 为什么重要

1. **机器可读**: 帮助 AI 引擎理解内容语义
2. **信息抽取**: 便于 AI 抽取关键信息作为引用
3. **可信度**: 结构化数据增加内容可信度
4. **富媒体**: 可能显示富媒体摘要

### GEO 优化建议

1. **类型准确**: 选择最匹配的 Schema 类型
2. **字段完整**: 填充所有相关字段
3. **数据真实**: 确保所有信息准确
4. **保持更新**: 内容更新时同步更新 Schema
