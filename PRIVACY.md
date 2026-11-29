# Asimi Privacy Notice

English · [简体中文](PRIVACY.zh-CN.md)

Asimi is local-first by design. Conversations, memories, skills, workspace checkpoints, and audit records stay on your computer by default. Network requests to an AI provider happen only after you configure an API key or compatible endpoint.

## 1. Local Storage

| Content | Storage & Purpose |
| --- | --- |
| Language, theme, provider & model settings | Stored locally in SQLite to restore workspace preferences |
| Conversations, memories & personal skills | Stored locally for continuity, memory optimization, and auto-extracted skills |
| Official read-only skill cache | Cached locally in `official_skill_catalog` with your local enable/disable toggles |
| Workspaces, tool approvals, file checkpoints & audit logs | Stored locally for diff review, one-click rollback, and traceability |
| Imported attachments & runtime logs | Stored locally; may contain user content or diagnostic details |
| Saved API keys | Encrypted using the current Windows account's **DPAPI** |

The default profile directory is `%LOCALAPPDATA%\Asimi` (database `asimi.db`, lock file `asimi.lock`). Check **Settings → About** for the active location or launch with `--data-dir` for an isolated profile.

> DPAPI protects saved API keys. Conversations, local databases, attachments, and logs remain readable to local processes or Windows accounts with filesystem access to your profile directory.

## 2. Network Transmission

| Operation | What Is Sent & Destination |
| --- | --- |
| Provider connection test | A minimal test request sent to your configured provider / gateway |
| AI conversations & agent loop | Your prompt, relevant history, matched memory/skill instructions, and workspace tool results sent directly to your configured provider / gateway |
| Screenshot analysis | Selected screen or region sent only after explicit permission and optional redaction |
| Official skills catalog sync | Public `GET https://asimi.work/api/skills/official/manifest.json` using `ETag` (`If-None-Match`); verified locally with an embedded Ed25519 public key. **No user prompts, files, memories, or identifiers are sent.** Offline and intranet environments silently fall back to the local cache |

## 3. Third-Party Services

AI providers and custom gateways govern their own pricing, model capabilities, and data-retention policies. You manage your own API keys and provider billing. When routing through a corporate proxy or custom gateway, requests pass through that gateway.

Third-party runtime and dependency notices are listed in [THIRD-PARTY-NOTICES.md](docs/release/THIRD-PARTY-NOTICES.md).

## 4. Backups, Upgrades & Deletion

- Close all running Asimi instances before backing up `%LOCALAPPDATA%\Asimi`.
- Restoring a profile on a different Windows account or computer requires re-entering DPAPI-protected API keys.
- Uninstalling Asimi preserves `%LOCALAPPDATA%\Asimi`. Deleting that directory permanently removes local conversations, memories, checkpoints, personal skills, and logs. See [UPGRADE-GUIDE.md](docs/release/UPGRADE-GUIDE.md).

## 5. Reporting Issues & Vulnerabilities

Always redact API keys, private code, personal file paths, and sensitive screenshots before posting public issues. Report security issues privately via [SECURITY.md](SECURITY.md).
