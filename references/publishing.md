# WordPress 发布指南

## 直接发布命令

用户可以直接指定目标站点，无需询问：

```
发布到 tech-blog
发布到 技术博客
publish to marketing-site
发到个人博客
```

## 格式转换说明

### Markdown → WordPress HTML

发布时自动完成以下转换：

| Markdown | WordPress HTML | 说明 |
|----------|---------------|------|
| `## 标题` | `<h2 class="wp-block-heading">` | 带 Gutenberg 样式 |
| `\|表格\|` | `<figure class="wp-block-table"><table>` | 表格容器 |
| ````代码```` | `<pre class="wp-block-code">` | 代码块样式 |
| `- 列表` | `<ul class="wp-block-list">` | 列表样式 |
| `> 引用` | `<blockquote class="wp-block-quote">` | 引用样式 |

### 读取文件优先级

发布时按以下优先级读取文章：

1. `draft.html` - WordPress HTML 格式（优先）
2. `draft.md` - Markdown 格式（自动转换）

**建议**: 总是使用 `draft.html`，格式更准确。

## 发布流程

### 自动执行步骤

1. **读取文章**
   - 读取 `articles/[topic]/draft.md`
   - **将 Markdown 转换为 WordPress HTML**（表格、代码块、标题等）
   - 读取元数据（标题、摘要、作者）

2. **上传图片**
   - 读取 `articles/[topic]/featured-image.png`
   - 上传到 WordPress 媒体库
   - 获取图片 ID

3. **处理 Schema**
   - 读取 `articles/[topic]/schema.json`
   - 转换为 HTML 格式
   - 嵌入文章头部

4. **创建文章**
   - 调用 WordPress REST API
   - 设置特色图片
   - 设置分类和标签

5. **返回结果**
   ```
   ✅ 文章发布成功
   
   📎 链接: https://tech-blog.com/2024/03/article-title/
   🆔 文章 ID: 1234
   🖼️  特色图片: 已上传 (ID: 567)
   📊 Schema: 已嵌入
   ```

## API 调用详情

### 1. 上传图片

```http
POST /wp-json/wp/v2/media
Authorization: Basic base64(username:password)
Content-Type: multipart/form-data

--boundary
Content-Disposition: form-data; name="file"; filename="featured-image.png"
Content-Type: image/png

[binary data]
--boundary--
```

**响应**:
```json
{
  "id": 567,
  "guid": {
    "rendered": "https://site.com/wp-content/uploads/2024/03/image.png"
  }
}
```

### 2. 创建文章

```http
POST /wp-json/wp/v2/posts
Authorization: Basic base64(username:password)
Content-Type: application/json

{
  "title": "文章标题",
  "content": "<!-- Schema JSON-LD -->\n<script type=\"application/ld+json\">...</script>\n\n<article class=\"geoify-content\">\n  <h1 class=\"wp-block-heading\">...</h1>\n  <p>...</p>\n  <figure class=\"wp-block-table\">...</figure>\n</article>",
  "excerpt": "文章摘要",
  "featured_media": 567,
  "categories": [3],
  "tags": [10, 11],
  "status": "draft"
}
```

**响应**:
```json
{
  "id": 1234,
  "link": "https://site.com/2024/03/article-title/",
  "status": "draft"
}
```

## 发布配置覆盖

用户可以覆盖默认配置：

```
发布到 tech-blog，状态为草稿
发布到 marketing-site，分类选择 SEO
publish to tech-blog with tags: ["React", "Frontend"]
```

### 支持的覆盖参数

| 参数 | 示例值 | 说明 |
|------|--------|------|
| status | publish/draft/pending | 发布状态 |
| category | 5 或 "技术" | 分类 ID 或名称 |
| tags | ["标签1", "标签2"] | 标签数组 |
| schedule | "2024-03-20 10:00" | 定时发布 |
| password | "secret" | 密码保护 |

## 多站点选择逻辑

当用户说"发布文章"而未指定站点时：

1. 检查配置中的站点数量
2. 如果只有 1 个站点 → 直接发布
3. 如果有多个站点 → 列出站点让用户选择

```
用户: 发布文章

Skill: 发现多个 WordPress 站点，请选择：
1. 技术博客 (tech-blog)
2. 营销官网 (marketing-site)
3. 个人博客 (personal-blog)
```

## 批量发布

支持批量发布多篇文章：

```
发布 articles/ 目录下的所有文章到 tech-blog
批量发布到营销官网
```

**处理逻辑**:
1. 扫描 `articles/` 目录
2. 过滤出未发布的文章
3. 依次发布每篇文章
4. 生成发布报告

## 发布后操作

### 自动更新跟踪

发布成功后，自动记录到跟踪日志：

```json
{
  "article": "react-19-features",
  "site": "tech-blog",
  "published_at": "2024-03-15T10:30:00Z",
  "url": "https://tech-blog.com/2024/03/react-19-features/",
  "wordpress_id": 1234
}
```

保存到: `_tracking/[topic]/publication-log.json`

### 生成分享文案

可选：生成社交媒体分享文案

```
🚀 新文章发布！

React 19 新特性完全指南

文章介绍了 React 19 的四大核心新特性，包括...

🔗 阅读全文: https://tech-blog.com/2024/03/react-19-features/

#React #JavaScript #前端开发
```

## 错误处理

### 常见错误

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| 401 Unauthorized | 密码错误 | 检查应用密码 |
| 403 Forbidden | 权限不足 | 检查用户角色 |
| 404 Not Found | REST API 禁用 | 启用 REST API |
| 413 Payload Too Large | 图片过大 | 压缩图片后重试 |
| 500 Server Error | 服务器问题 | 稍后重试 |

### 重试机制

- 网络错误：自动重试 3 次
- 权限错误：提示用户检查配置
- 图片上传失败：跳过图片，继续发布文章

## 安全注意事项

1. **使用 HTTPS**：所有 API 调用必须通过 HTTPS
2. **应用密码**：不使用主密码
3. **权限最小化**：API 用户只给必要权限
4. **日志脱敏**：日志中不记录密码
5. **配置保护**：`.geoify/config.json` 不提交到 Git
