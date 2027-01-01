# Project Pioneer ®

<p align="center">
  <a href="https://gitee.com/huizegzs/ProjectPioneer/stargazers">
    <img src="https://gitee.com/huizegzs/ProjectPioneer/badge/star.svg?theme=dark" alt="Stars">
  </a>
<a href='https://gitee.com/huizegzs/ProjectPioneer/members'>
        <img src='https://gitee.com/huizegzs/ProjectPioneer/badge/fork.svg?theme=dark' alt='fork'>
   </img>
   </a>
</p>

<p align="center">
  <a href="README.en.md">English</a> | 简体中文
</p>

---


## 📖 目录
- [用户协议](#-用户协议)
- [项目简介](#-项目简介)
- [界面预览](#-界面预览)
- [快速开始](#-快速开始)
- [技术架构](#-技术架构)
- [项目结构](#-项目结构)
- [功能特性](#-功能特性)
- [安装说明](#-安装说明)
- [开发计划](#-开发计划)
- [常见问题](#-常见问题)
- [参与贡献](#-参与贡献)
- [反馈与支持](#-反馈与支持)
- [开源协议](#-开源协议)


## 每日访问IP记录(不是每天都同步哦)

> 说明：由于 Gitee 使用 DDOS 高防 IP，IP 统计可能存在误差。

| 统计类型 | 含义 | 昨日 | 今天 | 本周 | 本月 | 本年 | 全部 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| IP | 访问 IP 数 | 3 | 2 | 10 | 43 | 100 | 100 |
| PULL | 代码拉取次数 | 2 | 1 | 5 | 26 | 45 | 45 |
| PUSH | 代码推送次数 | 0 | 0 | 0 | 12 | 38 | 38 |
| DOWNLOAD_ZIP | ZIP 下载次数 | 0 | 0 | 0 | 7 | 8 | 8 |


说句题外话,感谢大家进来参考或观看该项目,谢谢!建议给我们点个赞，谢谢了～
---
## Star History

<a href="https://www.star-history.com/?repos=the1234556789%2Fproject-pioneer&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=the1234556789/project-pioneer&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=the1234556789/project-pioneer&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=the1234556789/project-pioneer&type=date&legend=top-left" />
 </picture>
</a>

---

## project-pioneer 网页版源代码入口

[点击前往](https://github.com/the1234556789/project-pioneer)
project-pioneer 网页版,如果哪里有问题，那边工作时间:星期五19:00-24:00,如果想提问问题，建议从这里提问,这里工作时间更多哦～

---
## 📜 用户协议

> 使用本项目即表示您已阅读并同意以下协议：

- [📄 用户协议](用户协议/《用户协议》.md)
- [🔒 隐私政策](用户协议/《隐私政策》.md)
- [©️ 版权声明](用户协议/《版权声明》.md)

---

## 📌 项目简介

> ⚠️ **免责声明**：本项目仅作为学习交流用途的前端界面技术演示。

Project Pioneer 是一款**复刻 YouTube 桌面端布局**的网页视频平台。采用经典双栏布局，内置视频播放器与评论模块，支持多语言扩展。

**本项目是一个独立的视频网站，与任何 project-pioneer.com 团队无关。**

---

## 📸 界面预览

![Screenshot](Screenshot_20261226_180727.jpg)

![Screenshot](Screenshot_20261226_180543.jpg)

![Screenshot](Screenshot_20261226_180510.jpg)

![Screenshot](Screenshot_20261226_180447.jpg)

![Screenshot](Screenshot_20261226_180423.jpg)


---

## 🚀 快速开始

### 方式一：在线体验（推荐）
直接访问在线站点，无需安装：
🌐 [https://the1234556789.github.io/project-pioneer/](https://the1234556789.github.io/project-pioneer/)

### 方式二：本地部署

```bash
# 1. 克隆仓库
git clone https://gitee.com/huizegzs/ProjectPioneer.git

# 2. 进入目录
cd ProjectPioneer

# 3. 直接用浏览器打开 index.html
```

### 方式三：桌面客户端 (推荐)
前往 [Releases](https://gitee.com/huizegzs/ProjectPioneer/releases) 下载最新 Windows 安装包。

---

## 🛠 技术架构

### Web 版
- **前端框架**：原生 HTML5 + CSS3 + JavaScript
- **响应式设计**：支持 Chrome、Edge、Firefox 等现代浏览器

### 桌面客户端
- **核心框架**：Electron
- **原生模块**：Win32 C++（系统托盘、设置对话框、诊断工具）

---

## 📁 项目结构

```
ProjectPioneer/
├── main.js          # 增强版Electron主进程
├── devtools-preload.js   # 实现密码管理器
├── player.html              #本地播放：主窗口网页和播放器窗口共用,支持mp3.mp4部分格式可以播放,但是推荐使用默认格式
├── main.cpp         # 完整Win32实现
├── preload.js       # 实现了本地播放：主窗口网页和播放器窗口共用
├── README.md           # 中文说明文档
├── README.en.md        # 英文说明文档
└── LICENSE             # 开源协议 (GPL-3.0)
```

---

## 💻 功能特性

- ✅ **B站/YouTube 视频解析**：支持多平台视频链接解析
- ✅ **本地文件播放**：支持本地视频文件直接播放
- ✅ **多语言支持**：内置中文/英文语言包
- ✅ **系统托盘**：支持最小化到系统托盘（Windows版）
- ✅ **自定义远程URL**：可配置自定义远程地址
- ✅ **诊断工具**：内置运行环境检测
- ✅ **自动更新**：支持软件版本检查与更新

---

## 📦 安装说明

### 系统要求
| 系统版本 | 最低配置 |
|----------|----------|
| Windows 7 SP1 / 10 / 11 | 2GB 内存 |

### 安装步骤
1. 前往 [Releases](https://gitee.com/huizegzs/ProjectPioneer/releases) 下载最新版本
2. 运行安装程序（支持简体中文/English）
3. 安装完成后启动客户端

---

## 📅 开发计划

- [x] 基础网页版
- [x] 系统托盘支持
- [x] 多语言支持
- [x] 桌面客户端（Windows版）
- [ ] 移动端适配
- [ ] Electron 桌面客户端（macOS/Linux）
- [ ] 更多功能开发中...

---

## ❓ 常见问题

**Q: 为什么视频无法加载？**
A: 请检查网络连接，或尝试使用在线站点访问。

**Q: 支持 macOS 或 Linux 吗？**
A: 目前仅提供 Windows 版本，其他平台正在开发中。


更多问题,或者疑问请去反馈置顶那个。
---

## 🤝 参与贡献

欢迎提交 Issue 和 Pull Request！

---

## 💬 反馈与支持

- 🐛 **问题反馈**：请在 [Issues](https://gitee.com/huizegzs/ProjectPioneer/issues) 提交
- 🌐 **多平台镜像**：本项目同步托管于 Gitee 和 GitHub

#### 赞助我们

<p>若您想免费支持我们，可以给我们的 Gitee 仓库点上一个star（推荐）；<br>
若您想付费支持我们，可以<a href="https://ifdian.net/a/sponsoring" style="color:var(--accent);">赞助我们 1 块钱</a>；<br>赞助不强求，是否赞助都不会影响您的功能体验。</p>

---

## 📜 开源协议

本项目采用 [GPL-3.0 License](LICENSE) 开源协议。








©2027 project-pioneer 版权所有
<p align="center"> Made with ❤️ by <a href="https://gitee.com/huizegzs">会泽工作室</a> </p>
