<p align="center">
  <img src="frontend/public/asimi.svg" alt="Asimi" width="72" height="72">
</p>

<h1 align="center">Asimi</h1>

<p align="center">
  <strong>Local-first AI desktop agent for Windows — native Anthropic Messages protocol, workspace tool execution, self-evolving memory &amp; skills.</strong>
</p>

<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/Axiu112530/Asimi/releases/latest"><img src="https://img.shields.io/github/v/release/Axiu112530/Asimi?label=Release&color=2563eb" alt="Latest Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0ea5e9.svg" alt="Windows x64">
  <a href="https://asimi.work"><img src="https://img.shields.io/badge/Website-asimi.work-111827.svg" alt="asimi.work"></a>
</p>

<p align="center">
  <a href="https://github.com/Axiu112530/Asimi/releases/latest"><strong>Download Asimi 1.0.0 (Windows x64)</strong></a> ·
  <a href="https://asimi.work">Website</a> ·
  <a href="docs/release/INSTALLATION-GUIDE.md">Installation</a> ·
  <a href="docs/release/USER-GUIDE.md">User Guide</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="PRIVACY.md">Privacy</a>
</p>

---

[![Asimi Desktop on Windows](docs/images/asimi-assistant-en-US.png)](docs/images/asimi-assistant-en-US.png)

## Why Asimi

Asimi brings coding-agent capabilities and everyday AI assistance together in a lightweight native Windows desktop app built with **Go + Wails 3 + Vue 3**:

- **Your data stays on your machine**: conversations, project context, memories, skills, checkpoints, and audit logs are stored locally in SQLite (`%LOCALAPPDATA%\Asimi\asimi.db`). API keys are encrypted with **Windows DPAPI**.
- **Anthropic Messages first, OpenAI compatible**: native `/v1/messages` support with Prompt Caching, streaming tool use, and automatic intranet proxy fallback; OpenAI Chat Completions and Responses APIs are preserved as secondary protocols.
- **Controlled workspace execution**: read, search, edit, write files, and run shell commands inside a selected workspace with live collapsible Diff cards, dangerous-command approval guards, and SQLite one-click rollback checkpoints.
- **Self-evolving memory & skills**: automatic confidence-based memory deduplication and promotion, background extraction of personal reusable skills from conversations, plus Ed25519-verified read-only official skills synced from `asimi.work`.

---

## Core Capabilities

| Area | What Asimi 1.0.0 Does |
| --- | --- |
| **Multi-Provider AI** | Native **Anthropic Messages** default for Claude, DeepSeek, Kimi, GLM, Qwen, and custom/intranet gateways; **OpenAI** and **Gemini** supported seamlessly with hover model switching right next to the Send button. |
| **Tool-Calling Agent Loop** | Unified agent loop with `list_dir`, `read_file`, `grep_search`, `edit_file`, `write_file`, `run_shell`, and `web_fetch`. Switch between **Auto-execute** and **Confirm every step** trust modes, with automatic safety prompts for destructive commands. |
| **Diff Preview & Rollback** | Every file modification creates an automatic SQLite checkpoint before writing, allowing instant one-click revert directly from the chat timeline. |
| **Memory Optimizer** | Automatically filters transient noise, merges duplicates, and promotes repeated user preferences into long-term memory based on confidence and mention frequency — without manual review fatigue. |
| **Official & Personal Skills** | Distinguishes `official` (read-only, Ed25519-signed cloud catalog from `asimi.work`), `auto-generated` (extracted from your real conversations), `custom-write`, and `custom-import` skills. Works cleanly offline and on corporate intranets. |
| **Screen & Desktop Helpers** | Inspect screen context or reviewed desktop actions with explicit per-permission controls and sensitive-content redaction before transmission. |
| **Local-First Ergonomics** | Bilingual UI (English / Simplified Chinese), light & dark themes, usage/cost estimation, and clean workspace switching in the chat composer. |

---

## Quick Start (Windows x64)

### Requirements

- **OS**: Windows 10 / 11 x64 (validated on Windows 11 25H2 x64)
- **Runtime**: Microsoft Edge WebView2 Evergreen Runtime (preinstalled on Windows 11)
- **Account**: Standard Windows user account (no administrator privileges required)
- **AI Provider**: Your own API key or compatible internal/cloud gateway

### Install

1. Download **`Asimi-Setup.exe`** (or portable **`Asimi-1.0.0-windows-x64.zip`**) and its matching `.sha256` file from [GitHub Releases](https://github.com/Axiu112530/Asimi/releases/latest) or [asimi.work](https://asimi.work).
2. Verify the SHA-256 checksum and run `Asimi-Setup.exe`. By default, program files install to `%LOCALAPPDATA%\Programs\Asimi`.
3. Launch **Asimi**, connect an AI provider in **Settings → AI Providers** (or start with local tools right away), and pick a workspace folder in the chat bar to begin.

> Program binaries and user profiles are stored separately. Uninstalling Asimi preserves your local data in `%LOCALAPPDATA%\Asimi`.

---

## Local Data & Privacy

| Data | Storage & Handling |
| --- | --- |
| Conversations, workspaces, memories, personal skills, checkpoints & audit logs | Stored locally in `%LOCALAPPDATA%\Asimi\asimi.db` |
| Provider API keys | Encrypted with the current Windows user's **DPAPI** |
| Model requests | Sent directly from your device to your configured AI provider / gateway |
| Official skills sync | Public read-only signed manifest fetched from `https://asimi.work/api/skills/official/manifest.json` using `ETag`; no personal data is transmitted and offline/intranet fallback is silent |

See [PRIVACY.md](PRIVACY.md) for the full privacy notice and backup instructions.

---

## Build from Source

Validated Windows x64 toolchain: **Go 1.26+**, **Node.js 24.x**, **Wails v3.1.0**, and Windows .NET Framework 4.x (`csc.exe` for helper utilities).

```powershell
git clone https://github.com/Axiu112530/Asimi.git
Set-Location Asimi

# Initialize project-local Go toolchain (.phase0-tools/go)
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

### Verification & Packaging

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

## Repository Structure

| Path | Description |
| --- | --- |
| `main.go`, `internal/` | Wails desktop entry point, AI protocol clients, agent tools, SQLite persistence, and Windows helpers |
| `frontend/` | Vue 3 + TypeScript desktop UI with English and Simplified Chinese locales |
| `build/windows/` | Windows icons, manifest, and product version metadata |
| `scripts/`, `validation/` | Reproducible build, packaging, locale checks, and verification scripts |
| `docs/` | Architecture guides, installation/user guides, release notes, and third-party notices |

---

## Contributing & Security

- **Issues & Feature Requests**: Open an issue on [GitHub Issues](https://github.com/Axiu112530/Asimi/issues) with your Asimi version, Windows build, and redacted reproduction steps.
- **Pull Requests**: Fork the repository, create a focused branch, run the verification checks, and open a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Security Vulnerabilities**: Please report privately via [GitHub Security Advisories](https://github.com/Axiu112530/Asimi/security/advisories/new). See [SECURITY.md](SECURITY.md).

---

## License

This repository's source code and documentation are licensed under the **[MIT License](LICENSE)** (`Copyright (c) 2026 Axiu`).

- You may freely use, copy, modify, merge, publish, distribute, sublicense, and use the open-source codebase for personal or commercial purposes, provided the copyright notice and permission notice are retained.
- The software is provided **"AS IS"**, without warranty of any kind.
- Third-party dependencies retain their respective licenses (see [THIRD-PARTY-NOTICES.md](docs/release/THIRD-PARTY-NOTICES.md)).
- External AI provider accounts, billing, and optional `asimi.work` cloud services are governed by their respective terms.
