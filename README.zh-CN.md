<p align="center">
  <img src="docs/images/icon.png" width="96" height="96" alt="Blinds 图标">
</p>

<h1 align="center">Blinds</h1>

<p align="center"><sub>出品：<a href="https://github.com/zerovora-studio">Zerovora Studio</a></sub></p>

<p align="center">
  一个快捷键，用逼真的假画面盖住所有屏幕；再按一次，工作原样回来。<br>
  下面的程序不会被关闭或暂停。无需账号，免安装。支持 Windows 和 macOS。
</p>

<p align="center">
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/zerovora-studio/blinds-releases?color=2563eb"></a>
  <img alt="平台" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20macOS%2012%2B-0f766e">
  <a href="LICENSE.md"><img alt="许可：免费软件" src="https://img.shields.io/badge/license-freeware-1e3a8a"></a>
</p>

<p align="center">
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.exe">下载 Windows 版</a> ·
  <a href="https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.dmg">下载 macOS 版</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="README.md">English</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="800" alt="百叶窗正盖住正在播放的剧，叶片上是锁屏画面">
</p>

## 功能

- **三种放下方式**：快捷键（默认 `Ctrl + ~`，Mac 上是 `⌃ ~`）、触发角，或离开几分钟自动放下。
- **八种假画面**：系统更新、磁盘检查、安全扫描、电子表格、编译日志、系统崩溃、空白桌面和锁屏（后两种用你的壁纸），也可以用任意图片。
- **不易被关闭**：点击、`Alt + F4`、`⌘Q` 都无效；可设置 PIN，别人无法收起。
- **声音控制**：保持、静音，或暂停正在播放的媒体，收起后全部恢复。
- **灵活**：全部屏幕或仅主屏、隐藏鼠标，Windows 版支持便携模式。
- **隐私**：无需账号、不收集数据；唯一的联网是可关闭的检查更新。
- 中英文界面，浅色和深色模式。

## 安装

**Windows 10 / 11**：下载 [Blinds.exe](https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.exe) 直接运行。如果出现 SmartScreen 提示，
点 **更多信息 → 仍要运行**（暂未代码签名）。无需安装其他组件。

**macOS 12+**（M 系列和 Intel）：打开 [Blinds.dmg](https://github.com/zerovora-studio/blinds-releases/releases/latest/download/Blinds.dmg)，把 Blinds 拖进“应用程序”。
第一次打开时在 **系统设置 → 隐私与安全性 → 仍要打开** 里允许。不需要任何特殊权限。

首次启动会有欢迎窗口，可以选择语言。Blinds 会自己更新：有新版本时点 **立即更新**，装好后自动重新打开，设置会保留。

## 使用

按快捷键或把鼠标推到触发角就放下，再来一次就收起。点托盘 / 菜单栏图标可以切换挡板画面、选择触发角，或打开 **设置**：

| 页面 | 选项 |
|---|---|
| 通用 | 鼠标 · 声音 · 屏幕 · PIN · 语言 · 开机启动 |
| 快捷方式 | 快捷键 · 触发角 · 闲置自动放下 |
| 外观 | 挡板画面或图片 · 更新画面文字 · 预览 |
| 关于 | 检查更新 · 隐私政策 · 许可协议 · 恢复默认 |

## 常见问题

**忘记 PIN？** 锁定电脑再重新登录（`Win + L` / `⌃⌘Q`），百叶窗就会收起。

**别的软件也要用 `Ctrl + ~`？** Blinds 运行时占用它的快捷键，比如 VS Code 的终端开关（`Ctrl + `` ` ``）就会失效，可以在设置里换一个。

**便携模式？** 在 `Blinds.exe` 旁边放一个名为 `portable` 的空文件，设置会保存在旁边的 `Blinds Data` 文件夹里。

**会自动检查更新吗？** 会。联网时它会向 GitHub 查询有没有新版本，不发送任何关于你的信息。发现新版本后点 **立即更新**，几秒钟装好并自动重新打开。不想要的话，在 设置 → 关于 → 自动检查更新 里关掉。

## 隐私

Blinds 不收集任何数据。设置只保存在本机：`%APPDATA%\Blinds`（Windows）或
`~/Library/Preferences/com.zerovora.blinds.plist` 和 `~/Library/Application Support/Blinds`（macOS），删除即可彻底卸载。详见 [隐私政策](PRIVACY.md)。

## 许可证

免费软件，可在你自己的任意多台电脑上用于个人或工作。非开源，不允许转载分发、修改或出售。
详见 [许可协议](LICENSE.md)（以英文版为准）。

© 2026 [Zerovora Studio](https://github.com/zerovora-studio)，保留所有权利。
