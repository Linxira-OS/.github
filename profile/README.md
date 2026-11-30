<div align="center">

# Linxira OS

**面向开发者与 AI/Agent 工作流的 Arch Linux 工作站发行版** · **An Arch Linux workstation distribution for developers and AI/Agent workflows**

[官网 Homepage](https://linxira-os.github.io) · [下载 Download](https://linxira-os.github.io/zh/download/) · [文档 Docs](https://linxira-os.github.io/zh/docs/) · [软件生态 Ecosystem](https://linxira-os.github.io/zh/docs/ecosystem/)

</div>

[![ISO version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinxira-OS%2FLinxira-OS.github.io%2Fmaster%2Fsrc%2Fdata%2Freleases.json&query=%24.iso.label&label=ISO&color=20B8B0)](https://linxira-os.github.io/zh/download/)
[![ISO date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinxira-OS%2FLinxira-OS.github.io%2Fmaster%2Fsrc%2Fdata%2Freleases.json&query=%24.iso.date&label=released&color=F36F5D)](https://linxira-os.github.io/zh/releases/)
[![ISO size](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinxira-OS%2FLinxira-OS.github.io%2Fmaster%2Fsrc%2Fdata%2Freleases.json&query=%24.iso.sizeHuman&label=size&color=8A9A9D)](https://linxira-os.github.io/zh/download/)
[![WSL](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLinxira-OS%2FLinxira-OS.github.io%2Fmaster%2Fsrc%2Fdata%2Freleases.json&query=%24.wsl.tag&label=WSL&color=20B8B0)](https://github.com/Linxira-OS/linxira-wsl/releases)

> 徽章数据源：站点仓 `src/data/releases.json`（由 `scripts/fetch-release-data.mjs` 刷新）。改一处，官网、博客与组织 README 同步。

---

## 中文

Linxira OS 基于 Arch Linux 独立构建（mkarchiso + pacstrap，不依赖任何第三方发行版仓库），面向开发者、科研与 AI/Agent 工作流：

- **当前测试镜像**：ISO 版本 / 发布日期 / 体积以上方动态徽章为准；安装器支持 KDE Plasma / COSMIC / 服务器（无桌面）/ 服务器（最小 · 纯 Arch）四种模式
- **WSL 测试镜像**：见 [linxira-wsl Releases](https://github.com/Linxira-OS/linxira-wsl/releases)；CLI 工具链 + WSLg 图形工具，systemd 已启用，`wsl --import` 即用
- **Zeta**：当前暂不预装，待上游二进制定版后回归包链
- **签名软件仓库 [linxira]**：pacman 可追踪更新，官方构建可从发布产物复现
- **官方手册随系统安装**（linxira-wiki）；工作区守护每 30 分钟独立恢复点

### 核心仓库

| 仓库 | 说明 |
| --- | --- |
| [linxira-iso-direct](https://github.com/Linxira-OS/linxira-iso-direct) | Direct-Arch ISO 构建配置（当前主线） |
| [packages](https://github.com/Linxira-OS/packages) | 自建包 monorepo（linxira-\* 全家桶 + 上游同步白名单） |
| [linxira-shell](https://github.com/Linxira-OS/linxira-shell) | Shell 配置、Starship 主题与终端配色模板 |
| [linxira-config-hub](https://github.com/Linxira-OS/linxira-config-hub) | 系统配置中心（网络 / SSH / 镜像源 / 日志一键收集上传） |
| [linxira-components](https://github.com/Linxira-OS/linxira-components) | 自研组件框架（事务化安装/卸载与守护） |
| [linxira-wsl](https://github.com/Linxira-OS/linxira-wsl) | WSL 发行版（构建说明与内容清单） |
| [linxira-plymouth-theme](https://github.com/Linxira-OS/linxira-plymouth-theme) | 开机主题（构建必需依赖） |
| [Linxira-OS.github.io](https://github.com/Linxira-OS/Linxira-OS.github.io) | 官网：下载 / 文档 / 发布日志 |

### 下载

- **ISO**：[下载页](https://linxira-os.github.io/zh/download/)（SHA256 见发布日志与下载页）
- **WSL**：[GitHub Releases](https://github.com/Linxira-OS/linxira-wsl/releases)

---

## English

Linxira OS is an independently built Arch Linux workstation distribution (mkarchiso + pacstrap, no third-party distro repositories) for developers, research, and AI/Agent workflows:

- **Current test image**: ISO version / release date / size come from the dynamic badges above; the installer offers KDE Plasma / COSMIC / headless full / headless minimal (pure Arch)
- **WSL test image**: see [linxira-wsl Releases](https://github.com/Linxira-OS/linxira-wsl/releases); CLI-first toolchain + WSLg GUI tools, systemd enabled, ready via `wsl --import`
- **Zeta**: temporarily not preinstalled; it returns to the package chain once the upstream binary settles
- **Signed [linxira] repository**: pacman-trackable updates, official builds reproducible from release artifacts
- **Official handbook ships in-system** (linxira-wiki); the workspace guard takes independent recovery snapshots every 30 minutes

### Repositories

| Repo | Description |
| --- | --- |
| [linxira-iso-direct](https://github.com/Linxira-OS/linxira-iso-direct) | Direct-Arch ISO build profile (mainline) |
| [packages](https://github.com/Linxira-OS/packages) | First-party packages monorepo + upstream sync allowlist |
| [linxira-shell](https://github.com/Linxira-OS/linxira-shell) | Shell profiles, Starship themes, and terminal color schemes |
| [linxira-config-hub](https://github.com/Linxira-OS/linxira-config-hub) | System config hub (network / SSH / mirrors / one-shot log collection & upload) |
| [linxira-components](https://github.com/Linxira-OS/linxira-components) | First-party component framework (transactional install/remove & guards) |
| [linxira-wsl](https://github.com/Linxira-OS/linxira-wsl) | WSL distro (build notes & content manifest) |
| [linxira-plymouth-theme](https://github.com/Linxira-OS/linxira-plymouth-theme) | Boot splash theme (required build dependency) |
| [Linxira-OS.github.io](https://github.com/Linxira-OS/Linxira-OS.github.io) | Website: download / docs / release log |

### Download

- **ISO**: [Download page](https://linxira-os.github.io/en/download/) (SHA256 on the release log and download page)
- **WSL**: [GitHub Releases](https://github.com/Linxira-OS/linxira-wsl/releases)

---

## License 许可

内核 GPL-2.0-only、系统组件各自许可证、自研工具 MIT/GPL-3.0；ISO 为聚合作品。
Kernel GPL-2.0-only; system components under their own licenses; first-party tools MIT/GPL-3.0. The ISO is an aggregate work.
