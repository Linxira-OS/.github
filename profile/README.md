<div align="center">

# Linxira OS

**面向科学计算的 Arch Linux 发行版** · **An Arch Linux distribution for scientific computing**

[官网 Homepage](https://linxira-os.github.io) · [下载 Download](https://linxira-os.github.io/zh/download/) · [文档 Docs](https://linxira-os.github.io/zh/docs/) · [软件生态 Ecosystem](https://linxira-os.github.io/zh/docs/ecosystem/)

</div>

---

## 中文

Linxira OS 基于 Arch Linux 独立构建（mkarchiso + pacstrap，不依赖任何第三方发行版仓库），面向科学计算场景：

- **第一个正式版已完成开发** —— ISO `2026.09.30-r17`（4.8 GB）：安装器端到端可用（SIGABRT 根因修复、live 会话免密提权、崩溃自动上传报告），KDE Plasma / COSMIC / 服务器（无桌面）/ 服务器（最小 · 纯 Arch）四种模式，804 个离线包随盘分发
- **首个正式版 WSL**（2026.09.29，约 487 MB）：CLI 工具链 + WSLg 图形工具，systemd 已启用，`wsl --import` 即用
- **签名软件仓库 [linxira]**：pacman 可追踪更新，官方构建可从发布产物复现
- **官方手册随系统安装**（linxira-wiki）；工作区守护每 30 分钟独立恢复点

### 核心仓库

| 仓库 | 说明 |
| --- | --- |
| [linxira-iso-direct](https://github.com/Linxira-OS/linxira-iso-direct) | Direct-Arch ISO 构建配置（当前主线） |
| [packages](https://github.com/Linxira-OS/packages) | 自建包 monorepo（linxira-\* 全家桶 + 上游同步白名单） |
| [linxira-config-hub](https://github.com/Linxira-OS/linxira-config-hub) | 系统配置中心（网络 / SSH / 镜像源 / 日志一键收集上传） |
| [linxira-components](https://github.com/Linxira-OS/linxira-components) | 自研组件框架（事务化安装/卸载与守护） |
| [linxira-wsl](https://github.com/Linxira-OS/linxira-wsl) | WSL 发行版（构建说明与内容清单） |
| [linxira-plymouth-theme](https://github.com/Linxira-OS/linxira-plymouth-theme) | 开机主题（构建必需依赖） |
| [Linxira-OS.github.io](https://github.com/Linxira-OS/Linxira-OS.github.io) | 官网：下载 / 文档 / 发布日志 |

### 下载

- **ISO**：[GitCode 仓库](https://gitcode.com/BOHUYESHAN-APB/Linxira-os)（tag `v2026.09.30-r17`，SHA256 见仓库内 SHA256SUMS）
- **WSL**：[GitHub Releases](https://github.com/Linxira-OS/linxira-wsl/releases)

---

## English

Linxira OS is an independently built Arch Linux distribution (mkarchiso + pacstrap, no third-party distro repositories) tailored for scientific computing:

- **The first official release is development-complete** — ISO `2026.09.30-r17` (4.8 GB): a fully working installer end to end (SIGABRT root cause fixed, passwordless live session, crash reports auto-uploaded with a link), four modes (KDE Plasma / COSMIC / Server / Server minimal · pure Arch), 804 offline packages on disk
- **First official WSL distro** (2026-09-29, ~487 MB): CLI-first toolchain + WSLg GUI tools, systemd enabled, ready via `wsl --import`
- **Signed [linxira] repository**: pacman-trackable updates, official builds reproducible from release artifacts
- **Official handbook ships in-system** (linxira-wiki); the workspace guard takes independent recovery snapshots every 30 minutes

### Repositories

| Repo | Description |
| --- | --- |
| [linxira-iso-direct](https://github.com/Linxira-OS/linxira-iso-direct) | Direct-Arch ISO build profile (mainline) |
| [packages](https://github.com/Linxira-OS/packages) | First-party packages monorepo + upstream sync allowlist |
| [linxira-config-hub](https://github.com/Linxira-OS/linxira-config-hub) | System config hub (network / SSH / mirrors / one-shot log collection & upload) |
| [linxira-components](https://github.com/Linxira-OS/linxira-components) | First-party component framework (transactional install/remove & guards) |
| [linxira-wsl](https://github.com/Linxira-OS/linxira-wsl) | WSL distro (build notes & content manifest) |
| [linxira-plymouth-theme](https://github.com/Linxira-OS/linxira-plymouth-theme) | Boot splash theme (required build dependency) |
| [Linxira-OS.github.io](https://github.com/Linxira-OS/Linxira-OS.github.io) | Website: download / docs / release log |

### Download

- **ISO**: [GitCode repository](https://gitcode.com/BOHUYESHAN-APB/Linxira-os) (tag `v2026.09.30-r17`; SHA256 in the in-repo SHA256SUMS)
- **WSL**: [GitHub Releases](https://github.com/Linxira-OS/linxira-wsl/releases)

---

## License 许可

内核 GPL-2.0-only、系统组件各自许可证、自研工具 MIT/GPL-3.0；ISO 为聚合作品。
Kernel GPL-2.0-only; system components under their own licenses; first-party tools MIT/GPL-3.0. The ISO is an aggregate work.
