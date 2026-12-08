# Kindle DX Monitor

**简体中文** | [English](README_EN.md)

[![Version](https://img.shields.io/badge/version-v1.0.2-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20x64-lightgrey.svg)](#适用范围)

![Kindle-DX-Monitor 效果示意图](assets/preview.svg)

将 **Kindle DX Graphite（B009 / 2.5.8）** 变成 Windows 独立扩展显示器，通过 USB 网络直连与 VNC 画面传输，支持 0° / 90° / 180° / 270° 四个方向手动切换。

> 本仓库是从原综合仓库独立拆分出的 **DX 扩展屏项目**。如需其他功能，请前往对应独立仓库：
> - **Kindle DX 休眠封面留言板**：[Kindle-DX-MessageBoard](https://github.com/hanzhongyuan/Kindle-DX-MessageBoard)
> - **Kindle Paperwhite 2 休眠封面留言板与 Wi-Fi 离线待办**：[Kindle-PW2-MessageBoard-Todo](https://github.com/hanzhongyuan/Kindle-PW2-MessageBoard-Todo)

## 功能特点

- **独立 Windows 扩展屏**：配合 Virtual Display Driver 与 TightVNC，可直接将 Windows 窗口拖到 Kindle DX 屏幕上显示。
- **四方向旋转**：支持 `0°`（竖屏正向）、`90°`（横屏一）、`180°`（竖屏倒置）、`270°`（横屏二），切换后自动记忆选择。
- **USB 断线自动重连**：USB 暂时断开时后台自动重试；最小化到任务栏仍保持传输。
- **安全可逆**：仅通过 `runtime/kindle_known_hosts` 验证设备公钥，断开连接后恢复 Kindle 原有阅读界面。

> 提示：墨水屏存在刷新延迟，适合阅读文档、代码、参考资料等静态内容，不适合播放视频。

## 第一次使用

1. 点击本页 **Code → Download ZIP** 并“全部提取”（请使用完整目录，不要只复制单个 EXE）。
2. 先按 [DX 新手上手指南](docs/BEGINNER_GUIDE.zh-CN.md) 完成 DX 越狱、USBNetwork 与 Python 环境配置。
3. 再按 [扩展显示器设置指南](docs/EXTENDED_DISPLAY.zh-CN.md) 安装 Virtual Display Driver、TightVNC、PowerShell 7 与 Kindle VNC 客户端。

## 日常操作

1. Kindle 保持 USB 网络模式并接上数据线。
2. 双击 **`KindleDisplay.exe`**（或 `kindle-display.cmd`），选择 0°、90°、180° 或 270°，点击 **“连接”**。
3. 在 Windows 显示设置中保持 **“扩展这些显示器”**，将窗口拖到 Kindle 对应的屏幕。
4. 切换方向后点 **“应用方向”**；需要重新加载时点 **“刷新”**。
5. 使用完毕点击 **“断开连接”** 或 **“退出”**。最小化会继续传输。

## 更新时保留本机配置

关闭程序，先备份旧目录，再将新版文件覆盖到原目录。请保留以下本机文件（已被 `.gitignore` 排除，不随仓库发布）：

| 本机文件 | 说明 |
| --- | --- |
| `runtime/kindle_known_hosts` | 自己的 Kindle SSH 主机公钥 |
| `kindle-display.local.json` | 可选的本机路径配置（可参考 `kindle-display.example.json`） |
| `virtual-display-install.json`、`scripts/display-baseline.json` | 虚拟扩展屏设备记录 |

有依赖更新时，在项目目录执行：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 适用范围

- 适用机型：Kindle DX Graphite / B009 / 2.5.8（升级到 3.x 的 DXG 不在本指南范围内）。
- 实测环境：Windows 11 x64、PowerShell 7、Python 3.13 + Paramiko。
- 网络模式：USB 直连网络（电脑 `192.168.2.1` → Kindle `192.168.2.2`）。
- 分辨率：竖向 `824×1200`、横向 `1200×824`。

## 源码与构建

- `app/KindleDisplay.cs`：Windows GUI 控制程序源码（C# / WinForms）。
- `scripts/kindle-display-controller.py`：USB SSH 连接、方向切换与状态控制器。
- `scripts/kindle-display-session.ps1`、`scripts/virtual-display-mode.ps1`、`scripts/kindle-vnc-server.ps1`：虚拟显示器与 VNC 会话管理。
- `device/kindle-display.sh`：Kindle 端 VNC 客户端启动脚本。

构建 `KindleDisplay.exe`：

```powershell
.\scripts\build-windows-app.ps1
```

运行离线单元测试：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s scripts -p 'test_*.py' -v
```

## 第三方项目

本仓库不打包 Kindle 固件、越狱工具、USBNetwork、第三方驱动、TightVNC 或 Kindle VNC 客户端二进制。相关下载与配置步骤见 `docs/` 指南，请保留原作者许可文件。

- [NiLuJe legacy Kindle hacks](https://www.mobileread.com/forums/showthread.php?t=88004)
- [hwhw/kindlevncviewer](https://github.com/hwhw/kindlevncviewer)
- [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver)
- [TightVNC](https://www.tightvnc.com/)
- [Paramiko](https://www.paramiko.org/)
