# Project Pioneer®

<p align="center">
  <a href="https://gitee.com/huizegzs/ProjectPioneer/stargazers">
    <img src="https://gitee.com/huizegzs/ProjectPioneer/badge/star.svg?theme=dark" alt="Stars">
  </a>
  <a href='https://gitee.com/huizegzs/ProjectPioneer/members'><img src='https://gitee.com/huizegzs/ProjectPioneer/badge/fork.svg?theme=dark' alt='fork'></img></a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> | English
</p>

---

## 📖 Table of Contents
- [User Agreement](#user-agreement)
- [Introduction](#introduction)
- [Screenshots](#screenshots)
- [Quick Start](#quick-start)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Features](#features)
- [Installation](#installation)
- [Roadmap](#roadmap)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Feedback & Sponsorship](#feedback--sponsorship)
- [License](#license)



## Today's IP access records(Not synchronized every day)

> 说明：由于 Gitee 使用 DDOS 高防 IP，IP 统计可能存在误差。

| 统计类型 | 昨日 | 今天 | 本周 | 本月 | 本年 | 全部 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| IP | 3 | 2 | 10 | 43 | 100 | 100 |
| PULL | 2 | 1 | 5 | 26 | 45 | 45 |
| PUSH | 0 | 0 | 0 | 12 | 38 | 38 |
| DOWNLOAD_ZIP | 0 | 0 | 0 | 7 | 8 | 8 |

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

## user-agreement

> By using this project, you agree to the following terms:

- [📄 User Agreement](用户协议/《用户协议》.md)
- [🔒 Privacy Policy](用户协议/《隐私政策》.md)
- [©️ Copyright Notice](用户协议/《版权声明》.md)

---

## 🎯 Introduction

> ⚠️ **Disclaimer**: This project is a frontend interface demonstration for educational and technical exchange purposes only.

**Project Pioneer** is a web-based video platform that replicates the classic YouTube desktop layout. It features a dual-column design with an integrated video player and comment module, supporting multi-language expansion.

**Note:** This is a standalone video website project and is **not related to any Minecraft launchers**.

---

## 🖼️ Screenshots

![Screenshot](Screenshot_20261226_180727.jpg)

![Screenshot](Screenshot_20261226_180543.jpg)

![Screenshot](Screenshot_20261226_180510.jpg)

![Screenshot](Screenshot_20261226_180447.jpg)

![Screenshot](Screenshot_20261226_180423.jpg)


---

## 🚀 Quick Start

### Option 1: Online Demo (Recommended)
Visit the hosted version directly, no installation required: 🌐 [https://the1234556789.github.io/project-pioneer/](https://the1234556789.github.io/project-pioneer/)

### Option 2: Local Deployment
```bash
# 1. Clone the repository
git clone https://gitee.com/huizegzs/ProjectPioneer.git

# 2. Enter directory
cd ProjectPioneer

# 3. Open index.html in your browser directly
```

### Option 3: Desktop Client
Download the latest Windows installer from the [Releases](https://gitee.com/huizegzs/ProjectPioneer/releases) page.

---

## 💻 Tech Stack

### Web Version
- **Frontend**: Native HTML5 + CSS3 + JavaScript
- **Responsive**: Supports Chrome, Edge, Firefox, and other modern browsers.

### Desktop Client
- **Framework**: Electron
- **Native Module**: Win32 C++ (System Tray, Settings Dialog, Diagnostics)

### Core Files

| File | Description |
|------|-------------|
| `main.js` | Electron Main Process (Window management, Lifecycle) |
| `mainpro.js` | Enhanced Electron Main Process (Token verification, Menu) |
| `main.cpp` | Win32 Entry Point (Simple native launcher) |
| `mainpro.cpp` | Full Win32 Implementation (Tray, Diagnostics, Logging) |

---

## 📁 Project Structure

```text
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

## ✨ Features

- **Multi-Platform**: Supports Bilibili and YouTube video parsing.
- **Local Playback**: Direct support for local video files.
- **Multi-Language**: Built-in Chinese/English language packs.
- **System Tray**: Minimize to system tray support (Windows Desktop).
- **Custom Remote URL**: Configure custom remote addresses.
- **Diagnostic Tools**: Built-in environment detection.
- **Auto-Update**: Version checking and updating.

---

## 📦 Installation

### System Requirements
| OS | Requirements |
|----|--------------|
| Windows 7 SP1 / 10 / 11 | 2GB RAM Minimum |

### Steps
1. Download the latest version from [Releases](https://gitee.com/huizegzs/ProjectPioneer/releases).
2. Run the installer.
3. Supports **Simplified Chinese** / **English**.
4. Launch the client.

> 💡 **Upgrade Tip**: It is recommended to uninstall the old version before installing a new one.

---

## 🛣️ Roadmap

- [x] Basic Web Version
- [x] System Tray Support
- [x] Multi-Language Support
- [x] Desktop Client (Windows)
- [ ] Mobile Adaptation
- [ ] Electron Client for macOS/Linux
- [ ] More features coming...

---

## ❓ FAQ

**Q: Why can't videos load?**
A: Please check your network connection or try accessing the online site.

**Q: Is macOS or Linux supported?**
A: Currently, only the Windows version is provided. Other platforms are in development.

**Q: How do I set a custom remote address?**
A: Open the client settings and enter your custom address in the "Remote URL" option.

---

## 🤝 Contributing

Issues and Pull Requests are welcome!
*(Note: Strict code modification restrictions apply per our License. Please discuss major changes via Issues first.)*

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 💬 Feedback & Sponsorship

- 🐛 **Bug Reports**: Please submit via [Issues](https://gitee.com/huizegzs/ProjectPioneer/issues).
- 💡 **Suggestions**: Welcome to discuss via Issues.

### Sponsor Us
<p>If you wish to support us for free, giving a <a href="https://gitee.com/huizegzs/ProjectPioneer/">Star on Gitee</a> is highly appreciated;<br>
If you wish to support us financially, you can <a href="https://ifdian.net/a/sponsoring">Sponsor us 1 CNY</a>;<br>
Sponsorship is optional and does not affect your daily usage experience.</p>

---

## 📜 License

**Copyright © 2024 Huize Studio. All Rights Reserved.**

This project uses a **GPL-3.0 License**.

⚠️ **Restrictions:**
1. **No Derivatives**: You are strictly prohibited from modifying, adapting, translating, or creating derivative works based on this project.
2. **No Commercial Use**: Commercial use is strictly prohibited.
3. **Viewing Only**: The code is open for viewing and reference; no rights are granted for redistribution or modification.

Violations of these terms will be considered copyright infringement.

---






©2026 project-pioneer All rights reserved
<p align="center"> Made with ❤️ by <a href="https://gitee.com/huizegzs">Huize Studio</a> </p>
