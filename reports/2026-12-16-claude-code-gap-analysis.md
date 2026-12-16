# GAP ANALYSIS — CLAUDE CODE
**Date:** 2026-12-16 | **Versions analyzed:** v2.1.341 → v2.1.348 (5 releases) | **Platform:** Pi ARM64

> **DATA SOURCE:** Changelogs fetched via WebFetch from github.com/anthropics/claude-code/releases (GitHub Releases API blocked by scoped proxy; WebFetch succeeded). This analysis is based on actual release notes.

---

## Our Setup Reference

| Component | State |
|-----------|-------|
| Platform | Pi ARM64 |
| Install method | npm (`@anthropic-ai/claude-code`) — NOT native binary |
| MCP | Telegram plugin — **no `alwaysLoad`** (still unresolved from prior weeks) |
| Hooks | SessionStart → `gsd-check-update.js` + `session_context.py` |
| | PostToolUse → `gsd-context-monitor.js` (type:command) |
| | PreToolUse → `gsd-prompt-guard.js` |
| | StatusLine → `gsd-statusline.js` |
| Plugins | superpowers, frontend-design |
| Missing | `cleanupPeriodDays`, `sandbox.network`, custom theme |
| Telegram delivery | raw `curl` (not via mcp_tool hooks) |

---

## v2.1.348 — Dec 15

### [ACTION NEEDED] `attachments` now available in `UserPromptSubmit` hook input
Image file paths are now passed when images are attached. We have a SessionStart hook but no `UserPromptSubmit` hook.
**Opportunity:** If you want image-aware session context (e.g., log what images are attached), add a `UserPromptSubmit` hook that reads `attachments` and logs to `session_context.py`.

### [ACTION NEEDED] New env var: `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`
When `~/.claude.json` is damaged, `claude -p` will now auto-restore from backup instead of exiting silently.
**FIX:** Add to automation scripts that use `claude -p`:
```bash
export CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP=1
```

### [ACTION NEEDED] `MEMORY.md` no longer treated as strict instructions
`MEMORY.md` is now soft context. Only `CLAUDE.md` is treated as enforceable rules.
**FIX:** Audit your `MEMORY.md` on the Pi. Any rule you want Claude to follow strictly must be moved to `CLAUDE.md`.

### [ALREADY FIXED] Auto mode no longer refuses first edits to `package.json` / common files due to hook text misparse
Bug fix — applies automatically on the installed version.

### [ALREADY FIXED] stderr warning when managed hook fails, times out, or returns invalid JSON in `claude -p`
Better diagnostics for `gsd-check-update.js`, `session_context.py`, etc. No action needed.

---

## v2.1.347 — Dec 14

### [ACTION NEEDED] BREAKING: `CLAUDE_CONFIG_DIR` now suppresses `~/.claude` loading entirely
When `CLAUDE_CONFIG_DIR` is set, your `~/.claude/CLAUDE.md` and `~/.claude/settings.json` are **completely ignored**.
**FIX:** Check on Pi: `echo $CLAUDE_CONFIG_DIR`
If set, add this line to the config dir's `CLAUDE.md`:
```
@~/.claude/CLAUDE.md
```

### [ACTION NEEDED] BREAKING: `Bash(rm *)` allow rules no longer cover `xargs`-executed commands
Permission rules that matched `Bash(rm *)`, `Bash(mv *)` etc. now only cover direct invocations, not `xargs rm` or similar pipelines.
**FIX:** Review `~/.claude/settings.json` and `.claude/settings.json`. For any permission pattern intended to cover xargs-driven destructive commands, add explicit xargs variants or restrict more carefully.

### [ACTION NEEDED] New keyboard shortcuts for auto mode blocked actions
`ctrl+x y` — always allow | `ctrl+x o` — allow once
No config change needed; just learn these for interactive sessions.

### [NOT APPLICABLE] `/desktop` and `claude --desktop`
API key / Console user desktop mode. Pi ARM64 terminal only. Skip.

### [NOT APPLICABLE] BREAKING: TLS refuses non-CA trusted root/intermediate certs
We don't manage our own PKI. No action.

### [ALREADY FIXED] Safety check: `rm` of home dir / entire disk / top-level system dir is now refused
Protective behavior. Applies automatically on Pi.

---

## v2.1.346 — Dec 11

### [ACTION NEEDED] BREAKING (Linux): Sandbox now starts system `bwrap` + `socat`, ignoring PATH-first alternatives
We're on Pi Linux. The system `bwrap` and `socat` are now used even if other versions appear first on `PATH`.
**FIX:** Verify tools exist on Pi:
```bash
which bwrap && which socat
```
If missing:
```bash
sudo apt install bubblewrap socat
```
If a custom `bwrap` was on PATH for a reason, that customization is now bypassed — investigate before upgrading.

### [ACTION NEEDED] `claude mcp get` now redacts secret headers and env values as `[REDACTED]`
Our Telegram MCP is configured via plugin (no `alwaysLoad`). Verify the bot token is properly stored and redacted.
**FIX:** Run `claude mcp get` on the Pi and confirm the Telegram bot token shows as `[REDACTED]`, not in plaintext.

### [NOT APPLICABLE] `sandbox.allowNewRepositories` — macOS only
Pi Linux setup. Skip.

### [NOT APPLICABLE] `OTEL_LOG_SYSTEM_PROMPTS` for OpenTelemetry
No OpenTelemetry in our stack. Not applicable.

### [ALREADY FIXED] `claude -p` with text/JSON output now exits with status 1 on skill/command build failure
Better exit codes for automation scripts that use `claude -p`. No action; benefit applies automatically.

---

## v2.1.345 — Dec 10

### [ACTION NEEDED] New hook inputs: `model` and `context_window.context_window_size`
These are now available in tool, permission, and Stop hook inputs.
**Opportunity:** Update `gsd-context-monitor.js` (PostToolUse) to read `context_window.context_window_size` and trigger alerts when context is near full — this enables smarter memory-pressure warnings before the Pi hits limits.
**Also:** `gsd-prompt-guard.js` (PreToolUse) can now gate on which model is active.

### [ACTION NEEDED] New setting: `permissions.webFetchAllowRulesSkipAsk`
Pre-approved web fetch URLs can now skip the permission prompt entirely.
**FIX:** If automation hits known-safe URLs (e.g., api.telegram.org, your own API), add:
```json
"permissions": {
  "webFetchAllowRulesSkipAsk": ["api.telegram.org", "your-api-domain.com"]
}
```

### [ACTION NEEDED] `/release-notes` renamed to `/changelog` (old name deprecated but still works)
Update any scripts or docs referencing `/release-notes`. Check `session_context.py` and any automation scripts.

### [ALREADY FIXED] Fixed: auto mode starting when `"defaultMode": "default"` set at top level
Persistent bug now resolved. Applies automatically.

### [ALREADY FIXED] `p` in `/workflows` resumes failed or stopped workflows
Useful for long Pi automation workflows. No config change needed.

---

## v2.1.341 — Dec 9

### [ACTION NEEDED] Sandboxed commands no longer read saved SSH / cloud / login credentials by default
**This directly affects MT5 Oracle VM SSH if any sandboxed Claude session needs SSH keys.**
**FIX:** Add to `settings.json`:
```json
"sandbox": {
  "filesystem": {
    "allowRead": ["~/.ssh"]
  }
}
```
Or set `sandbox.credentials.preset` to `"none"` to disable credential isolation entirely (less secure).

### [ACTION NEEDED] Add `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to unattended `claude -p` scripts
`claude -p` now stops before continuing another account's session, blocking unattended runs.
**FIX:**
```bash
export CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1
```
Add to automation scripts and cron entries that use `claude -p`.

### [ACTION NEEDED] Dialog key hints changed to lowercase
e.g., `"enter to confirm"` not `"Enter to confirm"`.
**FIX:** If `gsd-prompt-guard.js` or any automation script does text pattern-matching on Claude dialog output, update patterns to lowercase.

### [NOT APPLICABLE] `customHeadersHelper` for LLM gateway tokens
We use direct Anthropic API. Not applicable.

### [ALREADY FIXED] Fixed: auto mode starting when `"defaultMode": "default"` at top level
Confirmed fixed (also listed in v2.1.345).

---

## Summary

| Category | Count |
|----------|-------|
| **ACTION NEEDED** | 11 items across 5 releases |
| **ALREADY FIXED** | 7 items |
| **NOT APPLICABLE** | 5 items |

---

## Priority Actions (do these on Pi this week)

| # | Action | Why |
|---|--------|-----|
| 1 | `echo $CLAUDE_CONFIG_DIR` — if set, add `@~/.claude/CLAUDE.md` to config dir | BREAKING change — could silently ignore your CLAUDE.md |
| 2 | `which bwrap && which socat` — install if missing | BREAKING on Linux — sandbox startup fails without them |
| 3 | Audit `Bash(rm *)` and similar allow rules for xargs coverage | BREAKING — xargs-driven commands no longer covered |
| 4 | Add `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to `claude -p` scripts | Prevents unattended automation from blocking on account prompt |
| 5 | Add `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP=1` to `claude -p` scripts | Prevents silent failure on corrupted `~/.claude.json` |
| 6 | Audit `MEMORY.md` — move strict rules to `CLAUDE.md` | MEMORY.md no longer enforced as rules |
| 7 | Add `sandbox.filesystem.allowRead: ["~/.ssh"]` if sandboxed MT5 tasks need SSH | MT5 Oracle VM SSH fix context |
| 8 | Add `context_window_size` monitoring to `gsd-context-monitor.js` | Now available in hook input — enables smarter Pi memory alerts |
| 9 | Run `claude mcp get` on Pi — verify Telegram token shows as `[REDACTED]` | Security audit |
| 10 | Update `/release-notes` → `/changelog` references in scripts | Avoid deprecated alias confusion |

---

## Carried-Forward Gaps (pre-Dec 9, still unresolved)

These were flagged in prior reports and remain open:

- **[ACTION NEEDED]** `alwaysLoad: true` not set for Telegram MCP plugin — open since Jul 22. Directly causes unreliable Telegram delivery in automation contexts.
- **[ACTION NEEDED]** `cleanupPeriodDays` not configured — Pi storage will fill without pruning.
- **[ACTION NEEDED]** `sandbox.network` not configured — hook scripts have unrestricted outbound access.
- **[ACTION NEEDED]** Telegram automation uses raw `curl`, not MCP tool hooks — silent failures undetectable.

---

*⚠ DELIVERY NOTE: Telegram API (api.telegram.org) and SMTP (server355.web-hosting.com:465) both blocked by cloud environment egress proxy. GitHub Releases API also blocked (scoped proxy; changelogs fetched via WebFetch instead). Report saved to repo — pull `reports/` on Pi to read.*

— Cipher
