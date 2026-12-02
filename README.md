<div align="center">
  <img src="./assets/mark.svg" width="96" height="96" alt="MarkX" />
  <h1>MarkX</h1>
  <p><strong>把笔记、录音、照片和文件，沉淀成可搜索、可追溯、且永远属于你的知识。</strong></p>
  <p>本地优先 · 文件即真相 · 数据主权</p>
</div>

<p align="center">
  <a href="https://github.com/asterzhang01/MarkX-releases/releases/latest/download/MarkX-macOS-universal.dmg">
    <img src="https://img.shields.io/badge/macOS-%E4%B8%8B%E8%BD%BD-black?style=for-the-badge&logo=apple&logoColor=white" alt="下载 macOS 版" />
  </a>
  <a href="https://github.com/asterzhang01/MarkX-releases/releases/latest/download/MarkX-Windows-x64.exe">
    <img src="https://img.shields.io/badge/Windows-%E4%B8%8B%E8%BD%BD-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="下载 Windows 版" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/asterzhang01/MarkX-releases/releases"><img src="https://img.shields.io/github/v/release/asterzhang01/MarkX-releases?label=latest&color=2f6f4e" alt="最新版本" /></a>
  <a href="https://github.com/asterzhang01/MarkX-releases/releases"><img src="https://img.shields.io/github/downloads/asterzhang01/MarkX-releases/total?label=downloads&color=2f6f4e" alt="累计下载" /></a>
  <img src="https://img.shields.io/badge/平台-macOS%20%7C%20Windows-555" alt="支持平台" />
</p>

<p align="center">
  <a href="#下载">下载</a> ·
  <a href="#安装">安装</a> ·
  <a href="#为什么是-markx">特性</a> ·
  <a href="#更新日志">更新日志</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="https://github.com/asterzhang01/MarkX-releases/releases">所有版本</a>
</p>

![MarkX 桌面端](./screenshots/desktop.png)

## 下载

| 平台 | 安装包 | 架构 | 说明 |
| --- | --- | --- | --- |
| **macOS** | [MarkX-macOS-universal.dmg](https://github.com/asterzhang01/MarkX-releases/releases/latest/download/MarkX-macOS-universal.dmg) | Intel + Apple Silicon | 通用二进制，一个包通吃 |
| **Windows** | [MarkX-Windows-x64.exe](https://github.com/asterzhang01/MarkX-releases/releases/latest/download/MarkX-Windows-x64.exe) | x64 | Windows 10 / 11 |

- [所有版本](https://github.com/asterzhang01/MarkX-releases/releases)
- [SHA-256 校验和](https://github.com/asterzhang01/MarkX-releases/releases/latest/download/SHA256SUMS.txt)

> 下载链接始终指向最新正式版。需要旧版本时，请到 [Releases](https://github.com/asterzhang01/MarkX-releases/releases) 按 tag 下载。

## 安装

### macOS

1. 下载 `MarkX-macOS-universal.dmg`
2. 打开 DMG，把 **MarkX** 拖进「应用程序」
3. 首次启动

当前安装包还没有 Apple Developer ID 签名。如果系统提示「无法验证开发者」：

- 打开 **系统设置 → 隐私与安全性**，在底部点击「仍要打开」
- 或执行：

```bash
xattr -dr com.apple.quarantine /Applications/MarkX.app
```

### Windows

1. 下载 `MarkX-Windows-x64.exe`
2. 运行安装程序
3. 如果 SmartScreen 拦截，点击「更多信息 → 仍要运行」

> 安装包暂未做代码签名。正式分发前会补上 Windows 代码签名证书。

### 数据位置

记录默认保存在 `~/Documents/MarkX`（Windows 为「文档」目录下的 `MarkX`）。卸载应用不会删除这些数据。

## 为什么是 MarkX

- **捕获优先**：手机离线捕获，目标两秒开始录音；先在现场拿到内容，整理交给之后。
- **原稿与提炼分离**：转写、摘要、标签、向量等 AI 结果永远与原稿并列存放，不静默覆盖你的修改。
- **文件即真相**：一条记录就是一个 `.mx` 目录包，数据以普通文件躺在你自己的磁盘或 NAS 上。
- **数据主权**：不依赖中心业务服务器、账号或云服务持有数据；换工具、换设备、断网，记录都还在。

| 桌面编辑 | 移动端 |
| --- | --- |
| <img src="./screenshots/editor.png" width="620" alt="MarkX 编辑器" /> | <img src="./screenshots/mobile.png" width="220" alt="MarkX 移动端" /> |

## 更新日志

### v0.2.0 · 2026-11-30

- 首个公开下载版本
- macOS 通用安装包，同时支持 Intel 与 Apple Silicon
- Windows x64 安装包
- 记录默认保存在本地 `~/Documents/MarkX`

完整历史见 [Releases](https://github.com/asterzhang01/MarkX-releases/releases)。

## 版本历史

| 版本 | 日期 | 平台 | 说明 |
| --- | --- | --- | --- |
| [v0.2.0](https://github.com/asterzhang01/MarkX-releases/releases/tag/v0.2.0) | 2026-11-30 | macOS · Windows | 首个公开版本 |

## 校验

每个安装包都提供 SHA-256。下载 `SHA256SUMS.txt` 后：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows
certutil -hashfile MarkX-Windows-x64.exe SHA256
```

## 常见问题

**需要注册账号吗？**

不需要。MarkX 不要求账号即可使用，记录只存在你的设备上。

**数据存在哪里？**

默认在 `~/Documents/MarkX`。每条记录是一个 `.mx` 目录包，核心内容在 `.markx/` 隐藏目录里，包根保留一份可读的 Markdown。

**会自动更新吗？**

v0.3.0 起，Windows 版支持应用内检查更新。macOS 版当前未签名，暂不支持自动更新，请手动下载新版本。v0.2.0 需要手动下载。

**为什么不直接上架 Mac App Store？**

MarkX 是本地优先工具，需要直接读写用户选择的目录和 NAS，当前以独立安装包分发。移动端会走 App Store 与 Google Play。

**源码公开吗？**

MarkX 目前是专有软件，源码暂不公开。安装包可免费使用。

## 移动端

iOS 与 Android 版本正在准备上架 App Store 与 Google Play，敬请期待。

---

<sub>MarkX 是专有软件，可免费使用。© 2026 MarkX</sub>
