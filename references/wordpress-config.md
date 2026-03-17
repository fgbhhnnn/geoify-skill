# WordPress 多站点配置指南

## 配置文件

在项目根目录创建 `.geoify/config.json`：

```json
{
  "wordpress": {
    "sites": [
      {
        "name": "tech-blog",
        "label": "技术博客",
        "url": "https://tech.example.com",
        "username": "admin",
        "password": "abcd efgh ijkl mnop qrst",
        "default_category": 1,
        "default_tags": ["技术", "编程"],
        "default_status": "draft",
        "featured_image_size": "full"
      }
    ]
  }
}
```

## 配置字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| name | ✅ | 站点标识（用于命令引用） |
| label | ❌ | 显示名称（中文可读） |
| url | ✅ | WordPress 站点地址 |
| username | ✅ | WordPress 用户名 |
| password | ✅ | 应用密码（非登录密码） |
| default_category | ❌ | 默认分类 ID |
| default_tags | ❌ | 默认标签数组 |
| default_status | ❌ | 默认状态：draft/publish/pending |
| featured_image_size | ❌ | 图片尺寸：thumbnail/medium/large/full |

## 多站点配置示例

```json
{
  "wordpress": {
    "sites": [
      {
        "name": "tech-blog",
        "label": "技术博客",
        "url": "https://tech.company.com",
        "username": "tech_editor",
        "password": "xxxx xxxx xxxx xxxx xxxx",
        "default_category": 3,
        "default_tags": ["技术", "开发"],
        "default_status": "draft"
      },
      {
        "name": "marketing-site",
        "label": "营销官网",
        "url": "https://www.company.com",
        "username": "marketing_admin",
        "password": "yyyy yyyy yyyy yyyy yyyy",
        "default_category": 8,
        "default_tags": ["产品", "营销"],
        "default_status": "pending"
      },
      {
        "name": "personal-blog",
        "label": "个人博客",
        "url": "https://blog.personal.com",
        "username": "me",
        "password": "zzzz zzzz zzzz zzzz zzzz",
        "default_category": 1,
        "default_status": "publish"
      }
    ]
  }
}
```

## 获取应用密码

### WordPress 6.0+ 内置方法

1. 登录 WordPress 后台
2. 用户 → 个人资料
3. 滚动到「应用密码」部分
4. 输入应用名称（如 "Geoify"）
5. 点击「添加新应用密码」
6. **复制生成的密码**（格式：xxxx xxxx xxxx xxxx xxxx）
7. 保存到 `.geoify/config.json`

> ⚠️ **重要**：密码只显示一次，务必立即保存！

### 使用 JWT 认证插件（可选）

如需更安全的认证：

```bash
# 安装 JWT 插件
wp plugin install jwt-authentication-for-wp-rest-api --activate

# 配置 wp-config.php
define('JWT_AUTH_SECRET_KEY', 'your-secret-key');
define('JWT_AUTH_CORS_ENABLE', true);
```

配置文件改为：

```json
{
  "wordpress": {
    "auth_type": "jwt",
    "sites": [
      {
        "name": "tech-blog",
        "url": "https://tech.example.com",
        "jwt_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
      }
    ]
  }
}
```

## REST API 端点

Skill 使用的 WordPress REST API：

| 操作 | 端点 | 方法 |
|------|------|------|
| 创建文章 | `/wp-json/wp/v2/posts` | POST |
| 上传图片 | `/wp-json/wp/v2/media` | POST |
| 获取分类 | `/wp-json/wp/v2/categories` | GET |
| 获取标签 | `/wp-json/wp/v2/tags` | GET |

## 权限要求

WordPress 用户需要以下权限：
- `publish_posts` - 发布文章
- `upload_files` - 上传图片
- `edit_posts` - 编辑文章

**推荐角色**：编辑者 (Editor) 或管理员 (Administrator)

## 故障排查

### 401 未授权
- 检查用户名和密码
- 确认使用的是「应用密码」而非登录密码
- 检查 WordPress 是否启用了 REST API

### 403 禁止访问
- 检查用户权限
- 检查是否有安全插件阻止 API
- 检查 CORS 设置

### 图片上传失败
- 检查 `upload_files` 权限
- 检查服务器上传大小限制
- 检查图片格式（支持 jpg, png, gif, webp）

## 安全建议

1. **使用应用密码**：不要使用主密码
2. **限制权限**：给 API 用户最小必要权限
3. **HTTPS 必需**：生产环境必须使用 HTTPS
4. **定期轮换**：定期更新应用密码
5. **不提交到 Git**：将 `.geoify/config.json` 添加到 `.gitignore`

```gitignore
# .gitignore
.geoify/config.json
.geoify/
```
