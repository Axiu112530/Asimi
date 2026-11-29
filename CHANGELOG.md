# Changelog

All notable changes to Asimi are documented in this file.

## Asimi 1.0.0

- **Native Anthropic Messages API (Default)**: Added first-class `/v1/messages` support with Prompt Caching (`cache_control`), streaming tool use, and automatic intranet proxy fallback when a custom gateway rejects `cache_control`. Retained OpenAI Chat Completions and Responses APIs as secondary protocols.
- **Updated Provider Presets**: Refreshed built-in presets (Claude, DeepSeek, Kimi, GLM, Qwen, OpenAI, Gemini) with latest-generation models and native Anthropic endpoints where supported.
- **Unified Tool-Calling Agent Loop**: Added workspace file & shell tools (`list_dir`, `read_file`, `grep_search`, `edit_file`, `write_file`, `run_shell`, `web_fetch`), trust mode toggle (**Auto-execute** / **Confirm every step**), dangerous shell command approvals, live collapsible Diff cards, and SQLite automatic rollback checkpoints.
- **Memory Optimizer**: Added automatic confidence-based memory deduplication, noise filtering, and promotion of repeated preferences to long-term memory, alongside streamlined single-row inline memory editing.
- **Official & Auto-Extracted Skills**: Moved personal skill extraction to the backend self-evolution engine, added colored origin tags (`official`, `auto-generated`, `custom-write`, `custom-import`), enforced read-only protection on official skills, and added Ed25519-signed cloud sync via `asimi.work/api/skills/official/manifest.json` with `ETag` caching and silent offline/intranet fallback.
- **Desktop UX & Packaging**: Balanced default startup window dimensions, redesigned the chat composer (`+` attachments, workspace selector pill, hover model picker next to Send), simplified Device → Screen permissions, and shipped clean `1.0.0` Windows x64 installer (`Asimi-Setup.exe`) and portable ZIP assets.

## Asimi 0.3.1

- Distinguish the user's messages from Asimi's replies, including author labels and clearer styling.
- Show how many relevant local memories and skills were referenced in completed replies.
- Refine learning and skills layouts and add the Asimi logo and real Windows screenshots to both READMEs.

## Asimi 0.3.0

- Run local development environment checks from chat and open reviewed Windows actions from the composer.
- Ask for concise screen analysis and show a readable summary when a provider response is truncated.
- Start each new conversation with an empty draft and add it to history after the first message. Hide older empty conversations from history.
- Enable memory, learning, and automatic skill creation by default. Describe Asimi's role and available desktop capabilities accurately in chat.
- Apply the selected light or dark appearance to the sidebar and Windows title bar. Keep a single visible logo in the app and preserve the taskbar icon.

## Asimi 0.2.1-rc.8

- Unified the desktop app, Windows installer and favicon under the silver-blue Asimi mark.
- Updated the light and dark desktop themes to use a muted steel-blue accent.

## Asimi 0.2.1

- Renamed the default profile to `%LOCALAPPDATA%\Asimi`, with `asimi.db` and `asimi.lock`.
- Renamed the Go module, frontend package, helper executables, event channel and setup paths to Asimi naming.
- Added guarded legacy database filename migration and retained legacy recovery and provider metadata reads.
- Made English the default documentation language with separate Simplified Chinese documents.
- Expanded the Chinese README with installation, provider setup, project tasks, local data, source builds and troubleshooting links.
- Clarified MIT permissions, redistribution conditions, third-party terms and repository contribution permissions.
- Standardized current product labels, Windows metadata and portable archive names as Asimi.
- Updated the locale checker to include modular setup, project and computer-action translations.

[Release report](docs/release/RELEASE-REPORT.md)

## DeskPilot 0.2.1 archive

- Three-step setup with a verified DeepSeek connection, DPAPI credential storage and an offline path.
- Effective settings with provenance, lowerable limits and confirmed reset.
- Automatic project and runtime inspection, read-only Git context and dirty-file approval warnings.
- Task-linked suggestions for the dedicated computer test host, with separate approvals and verification.
- Windows x64 portable packaging, quick start and upgrade guides.

[Previous release documentation](docs/0.2/START-HERE.md)
