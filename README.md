# Time Master Enterprise - 展示网站

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
</div>

## 📖 项目简介

Time Master Enterprise 展示网站是一个采用苹果官网设计风格的产品展示页面，专门为企业级任务管理系统设计。该网站以简洁优雅的方式向非技术管理者展示产品的核心价值和竞争优势。

### ✨ 设计特色

- **🍎 苹果风格设计**: 完全模仿苹果官网的视觉语言和交互体验
- **📱 响应式布局**: 完美适配桌面、平板和移动设备
- **🎨 现代化UI**: 玻璃效果、渐变色彩、流畅动画
- **⚡ 高性能**: 优化的加载速度和流畅的用户体验

## 🚀 在线预览

- **GitHub Pages**: [https://unkaku-1.github.io/time-master-showcase/](https://unkaku-1.github.io/time-master-showcase/)
- **源码仓库**: [https://github.com/unkaku-1/time-master-showcase](https://github.com/unkaku-1/time-master-showcase)

## 🛠️ 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| HTML5 | - | 页面结构 |
| CSS3 | - | 样式设计 |
| JavaScript | ES6+ | 交互逻辑 |
| Tailwind CSS | 3.x | CSS 框架 |
| Anime.js | 3.2.1 | 动画效果 |
| ECharts | 5.4.3 | 数据可视化 |
| Google Fonts | - | 字体服务 |

## 📁 项目结构

```
time-master-showcase/
├── index.html          # 主页面文件
├── README.md           # 项目说明文档
├── DEPLOYMENT.md       # 部署指南
├── CHANGELOG.md        # 更新日志
└── docs/              # 文档目录
    ├── design-guide.md # 设计指南
    └── api-reference.md # API参考
```

## 🎯 核心功能

### 1. 产品展示
- **痛点分析**: 突出现有工具的不足
- **解决方案**: 展示 Time Master 的核心价值
- **功能特色**: 详细介绍智能优先级、团队协作等功能

### 2. 竞品对比
- **对比表格**: 与 Outlook、Microsoft Planner 的详细对比
- **优势突出**: 清晰展示产品竞争优势

### 3. 商业价值
- **量化收益**: 300% 效率提升、85% 按时完成率
- **成本节约**: 50% 沟通成本降低、零学习成本

### 4. 视觉效果
- **动画交互**: 滚动触发的流畅动画
- **数据可视化**: ECharts 图表展示
- **响应式设计**: 多设备完美适配

## 🎨 设计系统

### 色彩方案
```css
/* 主色调 - 苹果蓝 */
--primary-blue: #007AFF;
--primary-purple: #5856D6;
--primary-pink: #AF52DE;

/* 背景色 */
--bg-dark: #111827;
--bg-gray: #1f2937;

/* 玻璃效果 */
--glass-bg: rgba(255, 255, 255, 0.08);
--glass-border: rgba(255, 255, 255, 0.15);
```

### 字体系统
- **英文**: Nunito (Google Fonts)
- **中文**: Noto Sans SC (思源黑体)
- **层级**: 从 text-sm 到 text-8xl 的完整字体层级

### 动画规范
- **缓动函数**: `cubic-bezier(0.25, 0.46, 0.45, 0.94)` (苹果标准)
- **持续时间**: 300ms - 1200ms
- **交错延迟**: 100ms - 150ms

## 📱 响应式设计

| 断点 | 屏幕尺寸 | 布局特点 |
|------|----------|----------|
| Mobile | < 768px | 单列布局，堆叠式排列 |
| Tablet | 768px - 1024px | 两列布局，适中间距 |
| Desktop | > 1024px | 三列布局，宽松间距 |
| Large | > 1920px | 最大宽度限制，居中显示 |

## 🔧 本地开发

### 环境要求
- 现代浏览器 (Chrome 90+, Firefox 88+, Safari 14+)
- 本地服务器 (可选，用于开发调试)

### 快速开始

1. **克隆仓库**
```bash
git clone https://github.com/unkaku-1/time-master-showcase.git
cd time-master-showcase
```

2. **启动本地服务器**
```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js
npx serve .

# 使用 PHP
php -S localhost:8000
```

3. **访问网站**
```
http://localhost:8000
```

### 开发工具推荐
- **代码编辑器**: VS Code, WebStorm
- **浏览器插件**: Vue DevTools, React DevTools
- **调试工具**: Chrome DevTools, Firefox DevTools

## 🚀 部署指南

详细的部署说明请参考 [DEPLOYMENT.md](./DEPLOYMENT.md)

### 快速部署选项

| 平台 | 部署方式 | 访问速度 | 费用 |
|------|----------|----------|------|
| GitHub Pages | 自动部署 | 快 | 免费 |
| Vercel | Git 集成 | 很快 | 免费 |
| Netlify | 拖拽部署 | 很快 | 免费 |
| Cloudflare Pages | Git 集成 | 极快 | 免费 |

## 📊 性能指标

- **首屏加载时间**: < 2秒
- **完全加载时间**: < 3秒
- **Lighthouse 评分**: 95+ (性能、可访问性、最佳实践、SEO)
- **文件大小**: HTML + CSS + JS < 150KB

## 🔒 安全考虑

- **内容安全策略**: 配置 CSP 头部
- **HTTPS**: 强制使用安全连接
- **依赖安全**: 定期更新第三方库
- **XSS 防护**: 输入验证和输出编码

## 🤝 贡献指南

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范
- 使用 2 空格缩进
- 遵循 HTML5 语义化标准
- CSS 类名使用 kebab-case
- JavaScript 使用 ES6+ 语法

## 📝 更新日志

详细的更新记录请查看 [CHANGELOG.md](./CHANGELOG.md)

### 最新版本 v1.1.0 (2025-09-18)
- ✨ 新增苹果风格设计系统
- 🎨 优化色彩方案和动画效果
- 📱 改进响应式布局
- ⚡ 提升页面加载性能

## 📞 联系方式

- **项目维护者**: Time Master Team
- **邮箱**: support@timemaster.com
- **GitHub**: [@unkaku-1](https://github.com/unkaku-1)

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

---

<div align="center">
  <p>Made with ❤️ by Time Master Team</p>
  <p>© 2025 Time Master Enterprise. All rights reserved.</p>
</div>

