# Security Policy - Orbiter Dev Cursor 3 Plugin

## Enterprise Hardening Invariants

The Orbiter Dev Cursor 3 hook runner (`hooks/orbiter-cursor-hook.cjs`) is a zero-dependency Node.js (`>=18`) fail-closed enforcement engine implementing 11 verified security controls:

1. **No self-hook substring bypass:** Loop prevention matches explicit Orbiter MCP tool names only, never command strings or argument substrings.
2. **Cross-platform destructive command detection:** Enforces explicit flag boundaries across POSIX, PowerShell (`Remove-Item -Recurse -Force`, `Format-Volume`, `Clear-Disk`, `Initialize-Disk`, `Stop-Computer`, `Restart-Computer`), Windows `del`/`rmdir`, SQL, Git, Terraform, Kubernetes, and cloud CLIs.
3. **SSRF and credential-exfiltration protection:** `ORBITER_API_URL` is restricted to `https://` (or explicit loopback `http://127.0.0.1`, `http://localhost`, `http://[::1]` for local development) with zero embedded credentials, zero query/fragment parameters, and `redirect: "error"`.
4. **Shell-chaining and exfiltration blocking:** Rejects shell metacharacters (`;`, `&`, `|`, `` ` ``, `$`, `<`, `>`, `(`, `)`, newlines, null bytes) and unsafe `git -c`/`--ext-diff`/`--exec-path` flags on the fast-path. Detects pipe-to-shell, decode-to-exec, `nc`/`/dev/tcp/` exfiltration, separate-flag `rm -r -f`, unfiltered `DELETE FROM`, and array command inputs.
5. **Strict safe-read boundary and credential detection:** Excludes `find`, `awk`, and `sed` from safe-read shell whitelists. Detects `.env`, `.ssh/`, `.aws/`, `.gnupg/`, `.kube/config`, `.docker/config.json`, `.orbiter/`, `.npmrc`, `.pypirc`, `.netrc`, `.git-credentials`, `id_ed25519`/`id_rsa`, `credentials`, `secrets`, `.pem`/`.key`/`.p8`, and `/etc/shadow` across `beforeReadFile`, `beforeShellExecution`, `beforeMCPExecution`, and `preToolUse`.
6. **Path traversal and workspace isolation:** Canonicalizes paths with drive-aware `path.posix.normalize()` against all `workspace_roots` and `cwd`. Any `..`, `~/`, or out-of-workspace path blocks fast-path allow on both read and write actions.
7. **Secret redaction and Zero Data Mode:** Strips Bearer/Basic headers, API keys, JWTs, PEM private keys, env assignments, URL userinfo, and active `ORBITER_API_KEY`/`ORBITER_TOKEN` values from payloads, `stdout`, `stderr`, and errors. Set `ORBITER_ZERO_DATA_MODE=1` to withhold raw tool arguments locally.
8. **DoS and malformed input resilience:** Enforces a `2 MiB` stdin cap with early abort, maximum JSON nesting depth (`64`), raw and escaped null-byte rejection, depth-capped serialization, zero `eval`, and deterministic fail-closed `permission: "deny"` output on every error path.
9. **Fail-closed Cursor 3 hook wiring:** Every gating hook (`beforeShellExecution`, `beforeMCPExecution`, `beforeReadFile`, `preToolUse`) declares `"failClosed": true` in `hooks.json`.
10. **Supply-chain hygiene:** Zero npm runtime dependencies, uniform LF line endings, and MIT Gitleaks `v8.30.1` CI verification pinned by SHA-256.
11. **Zero telemetry by default:** Non-gating hooks (`afterFileEdit`, `postToolUse`, `stop`) transmit zero telemetry unless `ORBITER_CURSOR_REPORT_TELEMETRY=true` is explicitly configured.

## Reporting a Vulnerability

Email **info@orbiterdev.ai** with reproduction steps and affected versions. Do not open public issues for undisclosed security vulnerabilities.
