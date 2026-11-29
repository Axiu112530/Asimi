<p align="center">
  <img src="frontend/public/asimi.svg" alt="Asimi" width="72" height="72">
</p>

<h1 align="center">Asimi</h1>

<p align="center">
  <strong>本地优先的 Windows AI 桌面智能体 —— 原生 Anthropic 协议、工作区工具执行、自进化记忆与技能系统。</strong>
</p>

<p align="center">
  <a href="README.md">English</a> · 简体中文
</p>

<p align="center">
  <a href="https://github.com/Axiu112530/Asimi/releases/latest"><img src="https://img.shields.io/github/v/release/Axiu112530/Asimi?label=Release&color=2563eb" alt="最新版本"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a.svg" alt="MIT 许可证"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0ea5e9.svg" alt="Windows x64">
  <a href="https://asimi.work"><img src="https://img.shields.io/badge/Website-asimi.work-111827.svg" alt="asimi.work"></a>
</p>

<p align="center">
  <a href="https://github.com/Axiu112530/Asimi/releases/latest"><strong>下载 Asimi 1.0.0（Windows x64）</strong></a> ·
  <a href="https://asimi.work">官方网站</a> ·
  <a href="docs/release/INSTALLATION-GUIDE.md">安装指南</a> ·
  <a href="docs/release/USER-GUIDE.md">使用指南</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="PRIVACY.zh-CN.md">隐私说明</a>
</p>

---

[![Windows 上的 Asimi 桌面助手界面](docs/images/asimi-assistant-zh-CN.png)](docs/images/asimi-assistant-zh-CN.png)

## 为什么选择 Asimi

Asimi 基于 **Go + Wails 3 + Vue 3** 构建，将编程智能体的工作区执行能力与日常 AI 桌面助手融为一体，轻量、克制且可控：

- **数据默认留在本地**：会话记录、项目上下文、记忆库、技能库、文件回滚检查点与审计记录全部保存在本机 SQLite（`%LOCALAPPDATA%\Asimi\asimi.db`），API Key 使用 **Windows DPAPI** 加密存储。
- **原生 Anthropic 协议优先，兼顾 OpenAI 生态**：默认采用 Anthropic Messages（`/v1/messages`）协议，原生支持 Prompt Caching、流式工具调用与内网代理自动降级；同时完整保留 OpenAI Chat Completions / Responses 作为兼容次选。
- **可控的工作区工具闭环**：选定本地工作区后，支持目录浏览、文件读写与全文检索、终端命令执行、实时折叠 Diff 卡片、高危命令审批拦截以及 SQLite 一键回滚。
- **自进化记忆与分级技能体系**：内置记忆优化器，按置信度与重复频率自动去重、过滤噪音并沉淀长期记忆；后端自动从真实对话习惯中提炼个人专属技能，同时支持从 `asimi.work` 拉取经 **Ed25519 签名验证**的官方只读技能。

---

## 核心功能

| 模块 | 1.0.0 能力说明 |
| --- | --- |
| **多供应商与协议** | 预设 Claude、DeepSeek、Kimi、GLM、Qwen（原生 Anthropic 协议）及 OpenAI、Gemini 最新模型，支持企业内网自定义网关；输入框右侧支持悬停快捷切换供应商与模型。 |
| **Agent 工具调用循环** | 内置 `list_dir`、`read_file`、`grep_search`、`edit_file`、`write_file`、`run_shell`、`web_fetch` 七大核心工具；支持「自动执行」与「每次确认」两种信任模式，高危终端命令强制弹窗审批。 |
| **实时 Diff 与一键撤回** | 每次修改或覆盖工作区文件前自动写入本地检查点，对话卡片中直接预览变更并支持一键撤销恢复。 |
| **智能记忆优化器** | 无需人工逐条审核：自动过滤临时寒暄与噪音、合并中英文重复条目，用户反复强调的偏好自动晋升为长期记忆，单次信息保持短期/项目作用域。 |
| **官方 + 个人技能库** | 清晰区分 `official`（`asimi.work` 签发、本地只读但可独立启停）、`auto-generated`（对话自进化提炼）、`custom-write`（手动编写）与 `custom-import`（导入）四类标签；离线或内网环境静默回退本地缓存。 |
| **设备与屏幕协作** | 细粒度本机权限授权与屏幕截图脱敏预览，先确认再发送给支持多模态视觉的模型。 |
| **轻量桌面体验** | 适配桌面黄金比例窗口、中英双语与浅/深色主题、本机 Token 与预估费用统计。 |

---

## 快速开始（Windows x64）

### 运行环境

- **操作系统**：Windows 10 / 11 x64（已在 Windows 11 25H2 x64 完成实机验证）
- **界面运行时**：Microsoft Edge WebView2 Evergreen Runtime（Windows 11 默认自带）
- **运行权限**：普通 Windows 用户权限即可，无需管理员权限
- **模型服务**：自备任意支持 Anthropic 或 OpenAI 协议的 API Key / 内网网关

### 安装步骤

1. 前往 [GitHub Releases](https://github.com/Axiu112530/Asimi/releases/latest) 或 [asimi.work](https://asimi.work) 下载 **`Asimi-Setup.exe`**（或便携免安装版 **`Asimi-1.0.0-windows-x64.zip`**）及对应的 `.sha256` 校验文件。
2. 核对 SHA-256 校验值后运行安装向导，默认安装至 `%LOCALAPPDATA%\Programs\Asimi`。
3. 启动 **Asimi**，在「设置 → AI 供应商」填入 API Key 完成连接，在对话栏选择本地工作区目录即可开始协作。

> 程序安装目录与用户数据目录相互独立，卸载应用不会删除 `%LOCALAPPDATA%\Asimi` 中的个人历史、记忆与自定义技能。

---

## 本地数据与隐私边界

| 数据类型 | 保存与传输方式 |
| --- | --- |
| 会话历史、工作区、记忆、个人技能、回滚点与审计日志 | 全部存储在本机 `%LOCALAPPDATA%\Asimi\asimi.db` |
| API Key 凭据 | 使用当前 Windows 账户的 **DPAPI** 加密保护 |
| 模型对话与工具上下文 | 由客户端直连你配置的模型供应商或内网网关 |
| 官方技能同步 | 仅向 `https://asimi.work/api/skills/official/manifest.json` 拉取公开只读的 Ed25519 签名清单（支持 `ETag` 缓存），不上传任何个人数据；离线/内网自动静默降级 |

完整说明、备份与清理方式见 [隐私说明（PRIVACY.zh-CN.md）](PRIVACY.zh-CN.md)。

---

## 从源码构建

当前验证工具链（Windows x64）：**Go 1.26+**、**Node.js 24.x**、**Wails v3.1.0** 及系统自带 .NET Framework 4.x（`csc.exe`）。

```powershell
git clone https://github.com/Axiu112530/Asimi.git
Set-Location Asimi

# 将 Go 解压至 .phase0-tools/go 后初始化项目工具链
. .\validation\phase0\env.ps1
go version

go install github.com/wailsapp/wails/v3/cmd/wails3@v3.1.0
go mod download
go mod verify

Push-Location frontend
npm.cmd ci --ignore-scripts --no-audit --no-fund
Pop-Location

.\scripts\build.ps1
.\scripts\run.ps1
```

### 测试与打包

```powershell
go test ./... -count=1
go vet ./...
Push-Location frontend
npm.cmd run typecheck
npm.cmd run build
Pop-Location

.\scripts\build-release.ps1
```

---

## 仓库目录说明

| 路径 | 说明 |
| --- | --- |
| `main.go`、`internal/` | Wails 桌面入口、AI 协议客户端、Agent 工具执行、SQLite 存储与 Windows 辅助模块 |
| `frontend/` | Vue 3 + TypeScript 桌面界面及中英文国际化资源 |
| `build/windows/` | Windows 应用图标、manifest 与产品版本元数据 |
| `scripts/`、`validation/` | 可复现构建、打包、多语言校验与验收脚本 |
| `docs/` | 架构文档、安装与使用指南、发布说明及第三方许可声明 |

---

## 问题反馈、贡献与安全报告

- **反馈问题与建议**：欢迎在 [GitHub Issues](https://github.com/Axiu112530/Asimi/issues) 提交可复现的问题或功能建议；发帖前请务必脱敏 API Key、个人路径与私有源码。
- **参与代码贡献**：Fork 本仓库后在独立分支提交改动，完成校验并创建 Pull Request，详见 [贡献指南（CONTRIBUTING.zh-CN.md）](CONTRIBUTING.zh-CN.md)。
- **安全漏洞上报**：请通过 [GitHub Security Advisories](https://github.com/Axiu112530/Asimi/security/advisories/new) 私密上报，详见 [安全说明（SECURITY.md）](SECURITY.md)。

---

## 开源协议（MIT License）

本仓库开源源码与项目文档采用 **[MIT License](LICENSE)** 许可协议（`Copyright (c) 2026 Axiu`）：

- 允许自由用于个人或商业用途，允许复制、修改、合并、发布、再分发与再许可。
- 再分发软件副本或实质性部分时，须保留原始版权声明与 MIT 许可声明。
- 本软件按「现状（AS IS）」提供，不附带任何明示或暗示担保。
- 第三方依赖组件分别遵循其各自开源协议，详见 [第三方声明（THIRD-PARTY-NOTICES.md）](docs/release/THIRD-PARTY-NOTICES.md)。
- 外部模型服务商的账户计费、数据规则及 `asimi.work` 可选云端服务由各自条款独立约束。
