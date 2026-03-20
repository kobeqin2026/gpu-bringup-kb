# 国产 GPU Bring-up 知识库

## 访问方式

由于 Docusaurus 在本地文件系统中存在 baseUrl 限制，推荐以下访问方式：

### 方法1：使用内置 HTTP 服务器（推荐）
```bash
cd /home/admin/openclaw/workspace/gpu-bringup-kb
npm run serve
```
然后在浏览器中访问：`http://localhost:3000`

### 方法2：直接打开构建文件
如果你必须使用文件系统访问，请直接打开：
```
file:///home/admin/openclaw/workspace/gpu-bringup-kb/build/index.html
```
注意：某些功能（如搜索）可能无法正常工作。

## 目录结构
- `docs/` - 所有文档源文件
- `build/` - 构建后的静态站点
- `scripts/` - 自动化脚本

## 自动同步
系统会每5分钟检查文档更新并自动重新构建。

## 添加新文档
在 `docs/` 目录下的相应子目录中创建 `.md` 文件即可。