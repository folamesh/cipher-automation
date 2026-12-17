# GAP ANALYSIS — CLAUDE CODE
**Date:** 2026-12-17 | **Versions analyzed:** v2.1.349 → v2.1.351 (3 releases, Dec 16) | **Platform:** Pi ARM64

> **DATA SOURCE:** Release notes fetched via WebFetch from github.com/anthropics/claude-code/releases. GitHub Releases API blocked (scoped proxy). Previous analysis (2026-12-16) covered v2.1.341–v2.1.348 — this report covers only new releases since then.

---

## Our Setup Reference

| Component | State |
|-----------|-------|
| Platform | Pi ARM64 |
| Install method | npm (`@anthropic-ai/claude-code`) — NOT native binary |
| MCP | Telegram plugin — **no `alwaysLoad`** (open gap, flagged since Jul 22) |
| Hooks | SessionStart → `gsd-check-update.js` + `session_context.py` |
| | PostToolUse → `gsd-context-monitor.js` (type:command) |
| | PreToolUse → `gsd-prompt-guard.js` |
| | StatusLine → `gsd-statusline.js` |
| Plugins | superpowers, frontend-design |
| Missing | `cleanupPeriodDays`, `sandbox.network`, custom theme |
| Telegram delivery | raw `curl` (not via mcp_tool hooks) |

---

## v2.1.351 — Dec 16
**"Bug fixes and reliability improvements"** — no specific named changes in release notes.

### [ALREADY FIXED] General reliability improvements
Applied automatically on next `npm update -g @anthropic-ai/claude-code`. No action needed.

---

## v2.1.350 — Dec 16
**"Bug fixes and reliability improvements"** — no specific named changes in release notes.

### [ALREADY FIXED] General bug fixes
Applied automatically on next update. No action needed.

---

## v2.1.349 — Dec 16

### [ACTION NEEDED] MCP Server Event Subscriptions (opt-in beta) — Pro/Max/Ultra only
MCP servers can now push events to Claude Code sessions. This is relevant to your Telegram MCP plugin setup.
**Opportunity:** If your subscription tier is Pro/Max/Ultra, you can enable this beta to allow Telegram-triggered Claude Code events (e.g., a Telegram message starts a task). This could replace or augment your raw `curl` polling approach.
**To explore:** Check Claude Code docs for the MCP event subscription beta opt-in flag. Hold until `alwaysLoad` gap is resolved first.

### [ACTION NEEDED] New built-in plugin: "Claude Platform"
Searches Claude API docs inline. You already have `superpowers` and `frontend-design` plugins.
**FIX:** Enable via `/plugins` → Claude Platform → Install. Useful when building automation that uses Claude APIs.

### [ACTION NEEDED] `CLAUDE_CODE_WEB_SEARCH_MODEL` — choose web search model
New env var lets you specify which model handles web search calls.
**FIX:** Add to `~/.profile` on Pi:
```bash
export CLAUDE_CODE_WEB_SEARCH_MODEL=claude-haiku-5-5
```
Reduces cost on routine web lookups in automation sessions.

### [ACTION NEEDED] `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` — Pi RAM implications
Default concurrent subagents raised from 20 to 64. Devices with ≤4 GB RAM are automatically capped at 32.
**FIX:** Pi ARM64 likely has 4 GB or less. Set explicitly to avoid memory pressure:
```bash
export CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=16
```
Add to `~/.profile`. Lower is safer on Pi during heavy automation runs.

### [ALREADY FIXED] Sign-in prompt when MCP server or connector requests auth during tool call
Better UX for authenticated MCP flows. Applies to Telegram MCP plugin. No action needed.

### [ALREADY FIXED] Bash commands >10,000 characters wrongly blocked by deny/ask rules
If `gsd-prompt-guard.js` ever blocked oversized bash commands, this is now resolved.

### [ALREADY FIXED] Resumed session re-running command/edit after crash
Affects SessionStart hooks (`gsd-check-update.js`, `session_context.py`). Duplicate execution on resume is fixed.

### [ALREADY FIXED] Multiple MCP and subagent fixes
Directly relevant to Telegram MCP plugin. Applied automatically on update.

### [ALREADY FIXED] `/code-review --flag` typo going unreported
Minor fix. No action.

### [ALREADY FIXED] Commands with long `sleep` now run in background instead of being blocked
Automation scripts with sleep-based polling loops are no longer blocked. Applies automatically.

### [NOT APPLICABLE] Sandbox network prompt behavior change
You have no `sandbox.network` configured. This change doesn't affect your setup until you add sandbox networking. (Note: adding it is a *recommended* gap from prior reports.)

---

## Summary (this report — v2.1.349–351)

| Category | Count |
|----------|-------|
| **ACTION NEEDED** | 4 items |
| **ALREADY FIXED** | 8 items |
| **NOT APPLICABLE** | 1 item |

---

## Priority Actions from This Report

| # | Action | Command / Setting |
|---|--------|-------------------|
| 1 | Set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` for Pi RAM | `export CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=16` in `~/.profile` |
| 2 | Set `CLAUDE_CODE_WEB_SEARCH_MODEL` for cost savings | `export CLAUDE_CODE_WEB_SEARCH_MODEL=claude-haiku-5-5` in `~/.profile` |
| 3 | Install "Claude Platform" built-in plugin | `/plugins` → Claude Platform → Install |
| 4 | Update Claude Code to v2.1.351 | `npm update -g @anthropic-ai/claude-code` |

---

## Carried-Forward Gaps (still unresolved from prior reports)

These were flagged previously and remain open:

| Gap | First Flagged | Action |
|-----|---------------|--------|
| `alwaysLoad: true` not set for Telegram MCP plugin | Jul 22 | Add to plugin config |
| `cleanupPeriodDays` not configured — Pi storage will fill | Jul 22 | Set in `settings.json` |
| `sandbox.network` not configured — hook scripts have unrestricted outbound | Jul 22 | Add network policy |
| Telegram automation uses raw `curl`, not MCP hooks — silent failures undetectable | Jul 22 | Migrate to MCP tool call |
| `MEMORY.md` rules not moved to `CLAUDE.md` | Dec 16 | Audit and migrate |
| `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` not set in `claude -p` scripts | Dec 16 | Add to automation scripts |
| `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP=1` not set | Dec 16 | Add to `claude -p` scripts |
| `bwrap` + `socat` install not verified on Pi | Dec 16 | `which bwrap && which socat` |
| `context_window_size` monitoring not in `gsd-context-monitor.js` | Dec 16 | Update hook to read field |
| `CLAUDE_CONFIG_DIR` breaking change — `~/.claude` suppression | Dec 16 | `echo $CLAUDE_CONFIG_DIR` on Pi |
| `Bash(rm *)` allow rules — xargs no longer covered | Dec 16 | Audit `settings.json` |

---

*⚠ DELIVERY NOTE: Telegram API (api.telegram.org) and SMTP (server355.web-hosting.com:465) both blocked by cloud environment egress proxy. GitHub Releases API also blocked (changelogs fetched via WebFetch). Report saved to repo — pull `reports/` on Pi to read.*

— Cipher
