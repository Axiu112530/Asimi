# Contributing to Asimi

English · [简体中文](CONTRIBUTING.zh-CN.md)

Thank you for your interest in contributing to Asimi. Bug reports, documentation improvements, translations, and focused pull requests are all welcome. All source code and documentation in this repository are released under the [MIT License](LICENSE) — please only submit work you have the right to contribute under MIT.

## Reporting Issues

Open an issue on [GitHub Issues](https://github.com/Axiu112530/Asimi/issues) and include:

- Asimi version and Windows version / architecture
- Minimal reproduction steps, expected behavior, and actual behavior
- For AI issues: protocol (`Anthropic Messages` vs `OpenAI Chat Completions` / `Responses`), model ID, and whether you are using a direct provider or custom/intranet proxy
- Redacted logs or screenshots (never post API keys, private repositories, or personal credentials)

For security vulnerabilities, use the private channel described in [SECURITY.md](SECURITY.md).

## Pull Request Workflow

1. Fork this repository and create a focused feature or fix branch.
2. Keep changes minimal, cohesive, and consistent with existing Go, TypeScript, and SQLite migration patterns.
3. Run the verification checks below and report what was tested (and any unverified scope) in your PR description.
4. Open a Pull Request for maintainer review.

## Local Development & Verification

Prepare the Windows x64 toolchain documented in [README.md](README.md#build-from-source) (Go 1.26+, Node.js 24.x, Wails v3.1.0), then run:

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

> Build the frontend before running the full Go test suite if `frontend/dist` has not been generated yet.

## Safety & Persistence Guidelines

- Preserve explicit approval guards for destructive shell commands, workspace path boundaries, and SQLite rollback checkpoints.
- Keep SQLite migrations strictly forward-compatible with existing `%LOCALAPPDATA%\Asimi\asimi.db` profiles.
- Maintain parity between English (`en-US`) and Simplified Chinese (`zh-CN`) localization keys.
- Never commit API keys, local profiles, `.phase0-tools/`, `node_modules/`, or compiled release binaries.
