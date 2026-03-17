# Geoify 配置模板

此目录包含配置模板文件，供用户复制到项目中使用。

## 使用方法

### 1. 复制配置到项目

```bash
mkdir -p .geoify
cp geoify-skill/config/config.json .geoify/config.json
```

### 2. 编辑配置

修改 `.geoify/config.json` 中的以下字段：

```json
{
  "wordpress": {
    "sites": [
      {
        "name": "站点标识",
        "url": "https://你的域名.com",
        "username": "你的用户名",
        "password": "应用密码"
      }
    ]
  },
  "image_generation": {
    "api_key": "你的 OpenAI API Key"
  }
}
```

### 3. 添加到 .gitignore

```bash
echo ".geoify/config.json" >> .gitignore
```

## 配置文件说明

详见 `config.json` 中的注释，或参考完整文档：
- [wordpress-config.md](../references/wordpress-config.md)
- [image-generation.md](../references/image-generation.md)

## 安全提示

⚠️ **永远不要提交包含真实密码的文件到 Git！**

配置文件包含敏感信息：
- WordPress 应用密码
- OpenAI API Key

务必添加到 `.gitignore`：
```
.geoify/
```
