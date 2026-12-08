# 更新日志 (Changelog)

## v1.0.2 (2026-12-08)

- 新增高清矢量展示图 `assets/preview.svg` 并嵌入中英文 README 顶部。

## v1.0.1 (2026-12-08)

- 新增 MIT 开源许可证（`LICENSE`）。
- 新增英文版文档 `README_EN.md`，并在 `README.md` 顶部添加中英切换入口与版本/协议徽章。
- 同步发布 GitHub Release `v1.0.1` 并配置仓库 Topics 标签。

## v1.0.0 (2026-12-08)

- 从原综合仓库独立拆分出 Kindle DX Graphite 扩展显示器项目。
- 精简 `app/KindleDisplay.cs` 与 `scripts/build-windows-app.ps1`，仅保留扩展屏 GUI 控制程序与构建逻辑。
- 精简 `requirements.txt`，仅依赖 `paramiko`。
- 完整保留虚拟显示驱动配置、TightVNC 会话控制、Kindle 端脚本、离线单元测试与中文使用指南。
