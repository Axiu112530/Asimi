# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities **privately** via [GitHub Security Advisories](https://github.com/Axiu112530/Asimi/security/advisories/new). Do not disclose unpatched vulnerabilities in public GitHub Issues or Pull Requests.

When reporting, please include:

- Affected Asimi version and Windows build
- The security boundary involved (e.g., workspace path containment, shell command approval bypass, DPAPI credential handling, Ed25519 official skill signature verification, or screen-capture redaction)
- Minimal reproduction steps using an isolated test directory or profile
- Redacted logs or proof-of-concept details

## Security Architecture Notes

- **Credentials**: Provider API keys are stored via Windows DPAPI scoped to the current Windows user.
- **Workspace & Tool Execution**: File mutations create SQLite rollback checkpoints, and destructive shell commands require explicit interactive user approval.
- **Official Skills Distribution**: Cloud-synced official skills from `asimi.work` are verified against an embedded Ed25519 public key over exact payload JSON bytes and stored read-only on the client.

See also: [Privacy Notice](PRIVACY.md) · [Release Security Review](docs/release/SECURITY-REVIEW.md)
