# WordPress 文章格式指南

## 格式转换策略

Geoify 在发布到 WordPress 时，自动将 Markdown 转换为 WordPress 兼容的 HTML 格式。

### 转换流程

```
draft.md (Markdown)
    ↓
格式转换器
    ↓
WordPress HTML (包含 Schema)
    ↓
REST API 发布
```

---

## Markdown 转 WordPress HTML

### 1. 标题转换

**Markdown**:
```markdown
# 一级标题
## 二级标题
### 三级标题
```

**WordPress HTML**:
```html
<h1>一级标题</h1>
<h2>二级标题</h2>
<h3>三级标题</h3>
```

**WordPress 经典编辑器样式**:
```html
<h2 class="wp-block-heading">二级标题</h2>
```

---

### 2. 表格转换

**Markdown**:
```markdown
| 特性 | React 18 | React 19 |
|------|----------|----------|
| 性能 | 良好 | 优秀 |
| 体积 | 大 | 小 |
```

**WordPress HTML (Gutenberg)**:
```html
<figure class="wp-block-table">
  <table>
    <thead>
      <tr>
        <th>特性</th>
        <th>React 18</th>
        <th>React 19</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>性能</td>
        <td>良好</td>
        <td>优秀</td>
      </tr>
      <tr>
        <td>体积</td>
        <td>大</td>
        <td>小</td>
      </tr>
    </tbody>
  </table>
</figure>
```

---

### 3. 代码块转换

**Markdown**:
```markdown
```javascript
const app = createApp();
app.mount('#app');
```
```

**WordPress HTML**:
```html
<pre class="wp-block-code"><code class="language-javascript">const app = createApp();
app.mount('#app');</code></pre>
```

或带语法高亮:
```html
<div class="wp-block-syntaxhighlighter-code">
  <pre class="brush: javascript">
const app = createApp();
app.mount('#app');
  </pre>
</div>
```

---

### 4. 列表转换

**Markdown**:
```markdown
- 列表项 1
- 列表项 2
  - 子项 2.1
  - 子项 2.2
- 列表项 3
```

**WordPress HTML**:
```html
<ul class="wp-block-list">
  <li>列表项 1</li>
  <li>列表项 2
    <ul>
      <li>子项 2.1</li>
      <li>子项 2.2</li>
    </ul>
  </li>
  <li>列表项 3</li>
</ul>
```

---

### 5. 引用块转换

**Markdown**:
```markdown
> 这是一段引用文字
> 来自某位专家
```

**WordPress HTML**:
```html
<blockquote class="wp-block-quote">
  <p>这是一段引用文字<br>来自某位专家</p>
</blockquote>
```

---

### 6. 图片转换

**Markdown**:
```markdown
![图片描述](image-url.jpg)
```

**WordPress HTML**:
```html
<figure class="wp-block-image size-large">
  <img src="image-url.jpg" alt="图片描述" />
  <figcaption>图片描述</figcaption>
</figure>
```

---

### 7. 链接转换

**Markdown**:
```markdown
[链接文字](https://example.com)
```

**WordPress HTML**:
```html
<a href="https://example.com" target="_blank" rel="noreferrer noopener">链接文字</a>
```

---

## 完整文章结构

### 生成的 WordPress HTML 示例

```html
<!-- Schema.org JSON-LD -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "React 19 新特性完全指南",
  ...
}
</script>

<!-- 文章内容 -->
<article class="geoify-content">
  
  <h1 class="wp-block-heading">React 19 新特性完全指南</h1>
  
  <p>React 19 带来了许多令人兴奋的新特性...</p>
  
  <h2 class="wp-block-heading">1. 自动批处理优化</h2>
  
  <p>React 19 改进了自动批处理机制...</p>
  
  <pre class="wp-block-code"><code class="language-javascript">// 示例代码
function App() {
  const [count, setCount] = useState(0);
  return &lt;div&gt;{count}&lt;/div&gt;;
}</code></pre>
  
  <h2 class="wp-block-heading">2. 性能对比</h2>
  
  <figure class="wp-block-table">
    <table>
      <thead>
        <tr>
          <th>指标</th>
          <th>React 18</th>
          <th>React 19</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>启动时间</td>
          <td>120ms</td>
          <td>85ms</td>
        </tr>
      </tbody>
    </table>
  </figure>
  
  <h2 class="wp-block-heading">3. 总结</h2>
  
  <p>React 19 是值得升级的版本...</p>
  
</article>
```

---

## 配置格式转换

在 `.geoify/config.json` 中配置：

```json
{
  "wordpress": {
    "format": {
      "convert_markdown": true,
      "editor_type": "gutenberg",
      "add_block_classes": true,
      "code_highlight_plugin": "syntaxhighlighter",
      "preserve_line_breaks": false
    }
  }
}
```

### 配置说明

| 参数 | 选项 | 说明 |
|------|------|------|
| `convert_markdown` | `true`/`false` | 是否自动转换 Markdown |
| `editor_type` | `gutenberg`/`classic` | WordPress 编辑器类型 |
| `add_block_classes` | `true`/`false` | 添加 Gutenberg block classes |
| `code_highlight_plugin` | `syntaxhighlighter`/`prism`/`none` | 代码高亮插件 |
| `preserve_line_breaks` | `true`/`false` | 保留换行符（经典编辑器） |

---

## 支持的 Markdown 元素

| Markdown | WordPress HTML | 状态 |
|----------|---------------|------|
| `# 标题` | `<h1>` | ✅ 支持 |
| `## 标题` | `<h2>` | ✅ 支持 |
| `### 标题` | `<h3>` | ✅ 支持 |
| `**粗体**` | `<strong>` | ✅ 支持 |
| `*斜体*` | `<em>` | ✅ 支持 |
| `` `代码` `` | `<code>` | ✅ 支持 |
| ````代码块```` | `<pre><code>` | ✅ 支持 |
| `- 列表` | `<ul><li>` | ✅ 支持 |
| `1. 列表` | `<ol><li>` | ✅ 支持 |
| `> 引用` | `<blockquote>` | ✅ 支持 |
| `|表格|` | `<table>` | ✅ 支持 |
| `![图片]` | `<img>` 或 `<figure>` | ✅ 支持 |
| `[链接]` | `<a>` | ✅ 支持 |
| `---` | `<hr>` | ✅ 支持 |
| `~~删除线~~` | `<del>` | ✅ 支持 |
| `:emoji:` | 实际表情符号 | ✅ 支持 |

---

## 故障排查

### 表格显示为纯文本

**原因**：Markdown 未正确转换

**解决**：
1. 确认 `convert_markdown: true`
2. 检查表格语法是否正确（必须有表头分隔行 `|---|---|`）
3. 尝试添加 `editor_type: "gutenberg"`

### 标题显示为 ## 符号

**原因**：Markdown 标题符号未转换

**解决**：
1. 确认配置中启用了格式转换
2. 检查 WordPress 是否安装 Markdown 插件冲突
3. 手动添加转换后的 HTML 文件

### 代码块无高亮

**原因**：缺少代码高亮插件

**解决**：
1. WordPress 安装 SyntaxHighlighter 插件
2. 或使用 Prism.js
3. 配置 `code_highlight_plugin: "syntaxhighlighter"`

---

## 手动转换选项

如果不想自动转换，可以：

### 方案 1：使用 Markdown 插件

WordPress 安装插件：
- WP Markdown
- Jetpack Markdown
- Parsedown Party

然后直接发布 Markdown：
```json
{
  "wordpress": {
    "format": {
      "convert_markdown": false
    }
  }
}
```

### 方案 2：生成双格式文件

```
articles/[topic]/
├── draft.md           # Markdown 源文件
├── draft.html         # WordPress HTML 文件
├── featured-image.png
└── schema.json
```

用户可以根据需要选择发布哪个文件。
