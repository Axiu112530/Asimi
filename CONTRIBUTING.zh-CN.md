# 参与贡献 Asimi

[English](CONTRIBUTING.md) · 简体中文

欢迎提交可复现的 Bug 报告、文档优化、多语言翻译与代码改进。本仓库源码与文档均采用 [MIT License](LICENSE)，请确保你提交的内容有权按 MIT 协议开源分享。

## 提交 Issue

请在 [GitHub Issues](https://github.com/Axiu112530/Asimi/issues) 提供以下信息以便快速定位：

- Asimi 版本号以及 Windows 版本与架构
- 最小复现步骤、预期行为与实际结果
- 如涉及 AI 调用：请注明使用的协议（Anthropic Messages / OpenAI 兼容）、模型名以及是否为直连或自定义/内网代理
- 脱敏后的日志或截图（切勿附带 API Key、私人源码或敏感凭据）

如发现安全漏洞，请勿公开发帖，请按 [SECURITY.md](SECURITY.md) 私密上报。

## Pull Request 流程

1. Fork 本仓库并创建职责单一的功能或修复分支。
2. 保持改动精炼，遵循仓库既有的 Go、TypeScript 与 SQLite 迁移规范。
3. 在提交前执行下方校验命令，并在 PR 描述中写明已验证项及未覆盖范围。
4. 发起 Pull Request 等待维护者评审合并。

## 本地开发与校验

按 [README.zh-CN.md](README.zh-CN.md#从源码构建) 准备好 Windows x64 工具链（Go 1.26+、Node.js 24.x、Wails v3.1.0）后运行：

```powershell
. .\validation\phase0\env.ps1
go test ./... -count=1
go vet ./...
go mod verify

Push-Location frontend
npm.cmd run typecheck
npm.cmd test
npm.cmd run build
Pop-Location

git diff --check
```

> 若本地尚未生成 `frontend/dist`，请先构建前端再执行完整 Go 测试。

## 安全与持久化约束

- 涉及工具执行或终端调用的改动，必须保留工作区路径边界、高危命令审批拦截及文件修改前自动回滚检查点。
- SQLite 表结构变更须保持对存量 `%LOCALAPPDATA%\Asimi\asimi.db` 的平滑兼容。
- 界面文案修改须同步维护英文（`en-US`）与简体中文（`zh-CN`）词条一致性。
- 切勿提交 API Key、个人数据目录、`.phase0-tools/`、`node_modules/` 或编译产物。
