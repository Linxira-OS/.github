# Linxira OS

面向科研工作站的 Arch Linux 独立发行版。

- **独立构建**：基于 Arch Linux 官方仓库，mkarchiso + pacstrap 从零构建，不依赖任何第三方发行版仓库
- **正式发布**：2026.08.14 实验性正式版 ISO（4.79 GB，含 SHA256 校验），完整离线可安装
- **16 个自建软件包**：自建 pacman 仓库 + GPG 签名密钥环，官方构建可从发布产物复现
- **完整安装体验**：Calamares 定制品牌安装器、系统组件、恢复诊断、更新器

## 核心仓库

| 仓库 | 说明 |
| --- | --- |
| [linxira-iso-direct](https://github.com/Linxira-OS/linxira-iso-direct) | Direct-Arch ISO 构建配置（当前主线） |
| [packages](https://github.com/Linxira-OS/packages) | 自建包 monorepo（16 个 linxira-* 包 + 上游同步白名单） |
| [Linxira-OS.github.io](https://github.com/Linxira-OS/Linxira-OS.github.io) | 官网：下载 / SHA256 / 构建指南 / 发布日志 |
| [linxira-os](https://github.com/Linxira-OS/linxira-os) | 项目主文档与仓库策略 |
| [linxira-plymouth-theme](https://github.com/Linxira-OS/linxira-plymouth-theme) | 开机主题（构建必需依赖） |
| [linxira-keys](https://github.com/Linxira-OS/linxira-keys) | 发布签名密钥环（私有） |

自研组件：kernel-manager · package-center · hardware-driver-manager · recovery-diagnostics · welcome · update · config-hub · catalog · components · component-manager · gaming-manager · completion-agent · hooks · hwd-detector · artwork · keyring

## 历史说明

RC7-RC13 阶段曾引入 CachyOS 上游组件（桌面配置、主题、安装器等）做探索。Phase 1 架构已全部替换为自建链路，这批仓库已归档（见各仓库描述），当前构建与 CachyOS 无任何依赖关系。

## 下载

官网与构建指南：<https://linxira-os.github.io>
