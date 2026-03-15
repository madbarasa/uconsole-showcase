
# 🎮 uConsole 8-Bit Showcase

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://你的用户名.github.io/uconsole-showcase/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

> 一个复古8-bit风格的 uConsole × OpenClaw 交互式展示网站  
> *"将ClockworkPi的赛博朋克硬件美学与本地AI自动化完美结合"*


## ✨ 项目亮点

- 🕹️ **纯正8-bit美学** - CRT扫描线、霓虹配色、像素字体、故障艺术动画
- 📸 **8张真机实拍** - 来自社区用户的uConsole实机照片，非渲染图
- 🤖 **OpenClaw AI集成** - 本地AI代理框架部署指南（Qwen 3.5 9B本地运行）
- 🔧 **完整DIY指南** - 从CM4安装到系统初始化的6步组装流程
- 📱 **全响应式设计** - 从桌面到手机完美适配
- ⚡ **零依赖** - 纯HTML/CSS/JS，无需构建工具

## 🚀 在线预览

**GitHub Pages**: [https://madbarasa.github.io/uconsole-showcase/](https://madbarasa.github.io/uconsole-showcase/)

**备用镜像**: [Cloudflare Pages](https://uconsole-showcase.pages.dev) | [Netlify](https://uconsole-showcase.netlify.app)

## 📋 功能模块

| 模块 | 描述 | 技术亮点 |
|------|------|----------|
| **真机展示** | 8张高清实拍图展示内部结构与外观 | CSS Grid + 悬停动效 |
| **硬件配置** | CM4模块、IPS屏、机械键盘详细参数 | 霓虹卡片 + 进度条动画 |
| **DIY组装** | 6步时间线式组装指南 | 时间轴布局 + 警告框 |
| **OpenClaw AI** | 本地AI代理部署与配置 | 代码高亮 + 技能标签云 |
| **部署对比** | 5种免费托管方案对比表 | 响应式表格 |

## 🛠️ 本地运行

```bash
# 克隆仓库
git clone https://github.com/你的用户名/uconsole-showcase.git

# 进入目录
cd uconsole-showcase

# 启动本地服务器（任选其一）
python3 -m http.server 8000
# 或
npx serve
# 或
php -S localhost:8000

# 浏览器访问 http://localhost:8000
```

## 📁 项目结构

```
uconsole-showcase/
├── index.html          # 主页面（单文件完整实现）
├── assets/             # 资源目录（可选）
│   ├── images/         # 本地图片备份
│   └── fonts/          # 本地字体备份
├── .github/
│   └── workflows/      # GitHub Actions配置（可选）
└── README.md           # 本文件
```

## 🎯 核心技术

- **字体**: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) (Google Fonts) + VT323
- **色彩方案**: 赛博朋克霓虹色系 (`#00ff41`, `#ff0080`, `#00ffff`)
- **动画**: CSS Keyframes (扫描线、故障效果、进度条填充)
- **图片**: 10张真实设备照片（已获CC授权或来自公开评测）
- **零框架**: 无Bootstrap/Tailwind，手写Flex/Grid布局

## 🖼️ 截图展示

### 桌面端
![Desktop](https://kimi-web-img.moonshot.cn/img/www.hashbangcode.com/53bf6ae0d3af60c375e29b80bdc4028d60113fe3.png)

### 移动端适配
<details>
<summary>点击查看移动端截图</summary>
<img src="https://kimi-web-img.moonshot.cn/img/liliputing.com/6609318b6649f53d0e3d282939fb1f3ba3638679.jpg" width="300">
</details>

## 🤝 贡献指南

欢迎提交Issue和PR！特别是：

- [ ] 添加更多uConsole使用场景图片
- [ ] 优化移动端动画性能
- [ ] 添加OpenClaw技能配置示例
- [ ] 多语言支持（i18n）

```bash
# 贡献流程
1. Fork 本仓库
2. 创建分支: git checkout -b feature/AmazingFeature
3. 提交更改: git commit -m 'Add some AmazingFeature'
4. 推送分支: git push origin feature/AmazingFeature
5. 提交 Pull Request
```

## 📜 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。

**图片版权说明**:
- 设备实拍图来源于 [ClockworkPi社区](https://forum.clockworkpi.com/) 用户分享，遵循CC BY-SA 4.0协议
- 若涉及版权问题，请联系项目维护者删除

## 🙏 致谢

- [ClockworkPi](https://www.clockworkpi.com/) - 创造uConsole的极客团队
- [OpenClaw Project](https://github.com/OpenClaw/agents) - 本地AI代理框架
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) - 像素字体设计师
- 所有在GitHub Issues中提供反馈的社区成员

## 📮 联系方式

- GitHub Issues: [提交问题](https://github.com/ma'd'bar'a'sa/uconsole-showcase/issues)
- Twitter/X: [@你的Twitter](https://twitter.com/OpenClaw_cn_bj)
- Email: hoho.xj@163.com

---

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with%20%E2%9D%A4%20by-Geeks-ff69b4" alt="Made with love">
  <br>
  <strong>INSERT COIN TO CONTINUE 🪙</strong>
</p>
```

## 配套文件建议

同时创建以下文件放入仓库：

**LICENSE** (MIT协议简版):
```text
MIT License

Copyright (c) 2026 [你的名字]

Permission is hereby granted...
```

**.github/workflows/deploy.yml** (自动部署到GitHub Pages):
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Deploy
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          folder: .
          branch: gh-pages
```
