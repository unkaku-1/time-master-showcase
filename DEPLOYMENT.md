# 部署指南

本文档详细介绍了如何将 Time Master Enterprise 展示网站部署到各种平台。

## 📋 部署前准备

### 系统要求
- 支持静态文件托管的服务器
- 支持 HTTPS 的域名（推荐）
- CDN 支持（可选，用于加速）

### 文件检查清单
- [ ] `index.html` - 主页面文件
- [ ] 所有 CSS 和 JavaScript 文件完整
- [ ] 图片和字体文件可访问
- [ ] 第三方 CDN 链接有效

## 🚀 部署方式

### 1. GitHub Pages（推荐）

GitHub Pages 是最简单的部署方式，完全免费且自动化。

#### 步骤说明

1. **确保代码在 GitHub 仓库中**
```bash
git add .
git commit -m "Ready for deployment"
git push origin main
```

2. **启用 GitHub Pages**
   - 进入仓库设置页面
   - 滚动到 "Pages" 部分
   - 选择 "Deploy from a branch"
   - 选择 "main" 分支
   - 选择 "/ (root)" 目录
   - 点击 "Save"

3. **访问网站**
   - 网站将在 `https://username.github.io/repository-name/` 可用
   - 通常需要 5-10 分钟生效

#### 自定义域名（可选）

1. **添加 CNAME 文件**
```bash
echo "your-domain.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push origin main
```

2. **配置 DNS**
   - 添加 CNAME 记录指向 `username.github.io`
   - 或添加 A 记录指向 GitHub Pages IP

### 2. Vercel

Vercel 提供极快的全球 CDN 和自动部署。

#### 通过 Git 部署

1. **访问 [Vercel](https://vercel.com/)**
2. **连接 GitHub 账户**
3. **导入项目**
   - 选择 time-master-showcase 仓库
   - 保持默认设置
   - 点击 "Deploy"

#### 通过 CLI 部署

```bash
# 安装 Vercel CLI
npm i -g vercel

# 登录
vercel login

# 部署
vercel --prod
```

#### 配置文件（可选）

创建 `vercel.json` 文件：

```json
{
  "version": 2,
  "builds": [
    {
      "src": "index.html",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

### 3. Netlify

Netlify 提供强大的静态网站托管和 CI/CD 功能。

#### 拖拽部署

1. **访问 [Netlify](https://netlify.com/)**
2. **拖拽项目文件夹到部署区域**
3. **等待部署完成**

#### Git 集成部署

1. **连接 Git 仓库**
2. **配置构建设置**
   - Build command: 留空（静态网站）
   - Publish directory: `/`
3. **部署**

#### 配置文件

创建 `netlify.toml` 文件：

```toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### 4. Cloudflare Pages

Cloudflare Pages 提供全球最快的 CDN 网络。

#### 部署步骤

1. **访问 [Cloudflare Pages](https://pages.cloudflare.com/)**
2. **连接 Git 仓库**
3. **配置构建设置**
   - Framework preset: None
   - Build command: 留空
   - Build output directory: `/`
4. **部署**

### 5. 传统服务器部署

#### Apache 服务器

1. **上传文件到服务器**
```bash
scp -r * user@server:/var/www/html/
```

2. **配置 .htaccess**
```apache
# 启用 GZIP 压缩
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# 设置缓存
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>

# 安全头部
<IfModule mod_headers.c>
    Header always set X-Content-Type-Options nosniff
    Header always set X-Frame-Options DENY
    Header always set X-XSS-Protection "1; mode=block"
</IfModule>
```

#### Nginx 服务器

1. **配置 Nginx**
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;

    # GZIP 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # 缓存设置
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # 安全头部
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";

    # 单页应用支持
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 🔧 部署优化

### 性能优化

1. **启用 GZIP 压缩**
   - 减少文件传输大小
   - 提升加载速度

2. **设置缓存策略**
   - 静态资源长期缓存
   - HTML 文件短期缓存

3. **使用 CDN**
   - 全球内容分发
   - 降低延迟

### 安全配置

1. **HTTPS 强制**
```javascript
// 在 HTML 中添加
if (location.protocol !== 'https:' && location.hostname !== 'localhost') {
    location.replace('https:' + window.location.href.substring(window.location.protocol.length));
}
```

2. **内容安全策略**
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com;">
```

## 📊 监控和分析

### 性能监控

1. **Google PageSpeed Insights**
   - 定期检查性能评分
   - 优化建议实施

2. **GTmetrix**
   - 详细性能分析
   - 加载时间监控

### 访问分析

1. **Google Analytics**
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

2. **Cloudflare Analytics**
   - 免费的网站分析
   - 实时访问数据

## 🚨 故障排除

### 常见问题

1. **页面无法加载**
   - 检查文件路径是否正确
   - 确认服务器配置

2. **样式丢失**
   - 检查 CSS 文件链接
   - 确认 CDN 可访问性

3. **JavaScript 错误**
   - 查看浏览器控制台
   - 检查第三方库版本

### 调试工具

1. **浏览器开发者工具**
   - Network 标签检查资源加载
   - Console 标签查看错误信息

2. **在线工具**
   - [GTmetrix](https://gtmetrix.com/) - 性能分析
   - [WebPageTest](https://www.webpagetest.org/) - 详细测试

## 📞 技术支持

如果在部署过程中遇到问题，请：

1. 查看本文档的故障排除部分
2. 检查 GitHub Issues
3. 联系技术支持团队

---

**部署成功后，请及时更新 README.md 中的在线预览链接！**

