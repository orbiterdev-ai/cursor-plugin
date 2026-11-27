# Orbiter Dev - Cursor 3 Hooks & Marketplace Plugin

One-tap human sign-off on **iOS and Android** (Face ID and Android biometrics) when AI agents in Cursor attempt high-risk shell commands, external MCP calls, cloud deployments, database mutations, or sensitive file access.

## What Is Included

- **Fail-Closed Cursor 3 Lifecycle Hooks (`hooks/hooks.json` + `hooks/orbiter-cursor-hook.cjs`)**: Zero-dependency Node.js (`>=18`) enforcement across `beforeShellExecution`, `beforeMCPExecution`, `beforeReadFile`, and `preToolUse` (`failClosed: true`), plus optional opt-in audit hooks on `afterFileEdit`, `postToolUse`, and `stop`.
- **Hosted OAuth 2.1 Remote MCP (`mcp.json`)**: Zero-install Streamable HTTP connection to `https://mcp.orbiterdev.ai/mcp`.
- **Persistent Governance Rule (`rules/orbiter-approvals.mdc`)**: Keeps Cursor agents aligned with out-of-band mobile sign-off.
- **Orbiter Approvals Skill (`skills/orbiter-approvals/SKILL.md`)**: Guides explicit pre-execution approvals via Hosted MCP.
- **Standalone Project Hook Config (`.cursor/hooks.json`)**: Drop-in template for repo-level or global `~/.cursor/hooks.json` installs.

## Quick Start

### Option A: Cursor Marketplace Plugin

1. Install **Orbiter Dev** from Cursor Marketplace (or add locally to `~/.cursor/plugins/local/orbiter-dev` for local evaluation).
2. Install the Orbiter Dev mobile app on **iOS** ([App Store](https://apps.apple.com/us/app/orbiter-dev/id6761080153)) or **Android** ([Early Access](https://orbiterdev.ai/download)).
3. Pair your phone at [orbiterdev.ai/setup](https://orbiterdev.ai/setup) and set `ORBITER_API_KEY` (or save credentials to `~/.orbiter/profiles/cursor/credentials.json`).

### Option B: Project-Level `.cursor/hooks.json`

Copy `.cursor/hooks.json` and `hooks/orbiter-cursor-hook.cjs` into your repository's `.cursor/` folder:

```bash
mkdir -p .cursor/hooks
cp .cursor/hooks.json .cursor/hooks.json
cp hooks/orbiter-cursor-hook.cjs .cursor/hooks/orbiter-cursor-hook.cjs
```

Verify locally with zero external dependencies (Node.js 18+):

```bash
node --test tests/e2e_cursor_plugin.test.js
```

## How Decisions Work

| Action Class | Example | Behavior |
| :--- | :--- | :--- |
| Verified read-only in-workspace | Strictly allowlisted read-only flags (`git status`, `ls`, `cat src/app.ts`, `rg "foo" src/`), `beforeReadFile` on `src/app.ts` | Fast-path `permission: "allow"` (`<5ms`, zero network). Effectful flags (`rg --pre`, `git -c`, `--ext-diff`, `--textconv`, out-of-workspace targets) are never fast-allowed |
| Sensitive credential access | `beforeReadFile` on `.env`, `~/.ssh/id_rsa`, `~/.aws/credentials`, `.npmrc` | Pauses and routes to phone (Face ID / Android biometrics) |
| Workspace escape / traversal | `../../.env`, `/etc/shadow`, out-of-workspace file reads/writes | Pauses and routes to phone |
| High-risk & critical shell (normalized) | `rm -rf` / `rm -r -f`, `Remove-Item -Recurse -Force`, `git -C dir push --force`, `aws --profile p s3 rm`, `kubectl --context c delete`, `docker --host h rm -f`, `terraform -chdir=d destroy`, `npm --prefix d publish`, `wrangler --env prod deploy`, `curl \| sh`, `DROP TABLE` | Command structure is normalized across wrappers (`env`, `sudo`, full binary paths) and global CLI options; pauses and routes to phone (`failClosed: true`) |
| Destructive or sensitive MCP | `beforeMCPExecution` targeting delete/deploy/SQL/credential arguments | Pauses and routes to phone (`failClosed: true`) |
| Unclassified / unknown effectful commands | Generic workspace scripts or ordinary in-workspace edits (`medium` risk) | **Default profile (`ORBITER_HOOK_PROFILE=default`, `ORBITER_MIN_RISK=high`):** allowed locally. **Strict profile (`ORBITER_HOOK_PROFILE=strict` or `ORBITER_MIN_RISK=medium`):** pauses and routes every non-allowlisted command and edit to your phone |
| Missing creds / timeout / offline / malformed JSON | Unpaired session, unreachable API, `>2 MiB` stdin, null bytes | Deterministic fail-closed `permission: "deny"` |

## Environment Variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `ORBITER_API_KEY` / `ORBITER_TOKEN` | (from `~/.orbiter/profiles/cursor/credentials.json`) | API key or JWT for mobile approval routing |
| `ORBITER_API_URL` | `https://api.orbiterdev.ai` | HTTPS backend endpoint (loopback HTTP allowed for local dev only) |
| `ORBITER_APPROVAL_TIMEOUT_SEC` | `300` | Seconds to wait for mobile biometric sign-off before fail-closed deny |
| `ORBITER_HOOK_PROFILE` | `default` | `default` gates high/critical actions; `strict` gates every non-allowlisted effectful command, edit, and MCP call |
| `ORBITER_MIN_RISK` | `high` | Minimum risk tier routed to phone (`low`, `medium`, `high`, `critical`) |
| `ORBITER_ZERO_DATA_MODE` | `0` | Set to `1` to withhold raw command/tool payloads locally |
| `ORBITER_CURSOR_REPORT_TELEMETRY` | `false` | Opt-in post-execution audit telemetry (`afterFileEdit`, `postToolUse`, `stop`) |

## Pricing

- **Free:** `€0` - 50 mobile approvals per week
- **Pro:** `€19.99/mo` (or `€219.99/yr` annual) - unlimited mobile approvals and audit history

## Orbiter Dev Official Plugin Ecosystem

All four official Orbiter Dev agent plugins share the same zero-dependency fail-closed security engine, Hosted OAuth 2.1 MCP endpoint (`https://mcp.orbiterdev.ai/mcp`), SHA-pinned CI and CodeQL v4 verification, and dual-OS mobile biometric sign-off (iOS Face ID and Android biometrics):

| Platform | Official Plugin Repository |
| :--- | :--- |
| **Claude Code** | [orbiterdev-ai/claude-code-plugin](https://github.com/orbiterdev-ai/claude-code-plugin) |
| **Cursor 3** | [orbiterdev-ai/cursor-plugin](https://github.com/orbiterdev-ai/cursor-plugin) |
| **OpenAI Codex & ChatGPT** | [orbiterdev-ai/codex-plugin](https://github.com/orbiterdev-ai/codex-plugin) |
| **Google Antigravity** | [orbiterdev-ai/antigravity-plugin](https://github.com/orbiterdev-ai/antigravity-plugin) |

Website: https://orbiterdev.ai | Setup: https://orbiterdev.ai/setup | Docs: https://orbiterdev.ai/docs | Security: [SECURITY.md](SECURITY.md) | License: [MIT](LICENSE)

MIT License - Copyright 2026 Orbiter Dev.
