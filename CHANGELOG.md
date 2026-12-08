# 更新日志 (Changelog)

## v1.0.0 (2026-12-08)

- 从原综合仓库独立拆分出 Kindle DX Graphite 扩展显示器项目。
- 精简 `app/KindleDisplay.cs` 与 `scripts/build-windows-app.ps1`，仅保留扩展屏 GUI 控制程序与构建逻辑。
- 精简 `requirements.txt`，仅依赖 `paramiko`。
- 完整保留虚拟显示驱动配置、TightVNC 会话控制、Kindle 端脚本、离线单元测试与中文使用指南。
