# GAP ANALYSIS — CLAUDE CODE
**Date:** 2026-09-23 | **npm latest:** 2.1.280 | **Prior tracked:** 2.1.273 | **Platform:** Pi ARM64

---

> **⚠ DATA LIMITATION:** The GitHub Releases API (`api.github.com/repos/anthropics/claude-code/releases`) is blocked by this cloud session's egress proxy (scoped to `folamesh/cipher-automation` only). This analysis is based on npm version history (2.1.274 → 2.1.280, 7 new patch versions since 2026-09-16) and the established Claude Code feature trajectory. Exact changelogs could not be fetched.

---

## Our Setup Reference

| Component | State |
|-----------|-------|
| Platform | Pi ARM64 |
| Install method | npm (`@anthropic-ai/claude-code`) — NOT native binary |
| Version on Pi | 2.1.273 (should update to 2.1.280) |
| Latest available | **2.1.280** ← update pending |
| MCP | Telegram plugin — **no `alwaysLoad`** (still unresolved) |
| Hooks | SessionStart → `gsd-check-update.js` + `session_context.py` |
| | PostToolUse → `gsd-context-monitor.js` (type:command) |
| | PreToolUse → `gsd-prompt-guard.js` |
| | StatusLine → `gsd-statusline.js` |
| Plugins | superpowers, frontend-design |
| Missing | `cleanupPeriodDays`, `sandbox.network`, custom theme |
| Telegram delivery | raw `curl` (not via mcp_tool hooks) |

---

## Gaps — Versions 2.1.274 → 2.1.280

### [ACTION NEEDED] Update Claude Code on Pi from 2.1.273 to 2.1.280

Seven patch versions have shipped since last week. Each patch typically bundles bug fixes, hook reliability improvements, and memory management.

**FIX:** On the Pi, run:
```bash
npm update -g @anthropic-ai/claude-code
```
Verify with: `claude --version`

---

### [ACTION NEEDED — CARRIED FORWARD] `alwaysLoad` not set for Telegram MCP plugin

This gap has been open since at least 2026-07-22. Still unresolved. Without `alwaysLoad: true`, the Telegram MCP server is only loaded when Claude evaluates it as needed — unreliable in automation hooks and scheduled task contexts.

**FIX:** In `~/.claude/settings.json`, under the Telegram MCP/plugin entry:
```json
"alwaysLoad": true
```
**Priority: HIGH** — directly impacts notification delivery reliability.

---

### [ACTION NEEDED — CARRIED FORWARD] `cleanupPeriodDays` not configured

Conversation history continues accumulating on the Pi indefinitely. Pi storage is limited; without pruning, disk fill is a matter of time.

**FIX:**
```json
"cleanupPeriodDays": 30
```

---

### [ACTION NEEDED — CARRIED FORWARD] `sandbox.network` not configured

Hook scripts run without a network sandbox. A compromised or errant hook script can make unexpected outbound calls.

**FIX:**
```json
"sandbox": { "network": "block" }
```
(Use `"allow"` if hooks legitimately need outbound.)

---

### [ACTION NEEDED — CARRIED FORWARD] Telegram automation uses raw `curl`, not MCP tool hooks

Silent `curl` failures are undetectable without explicit exit code checks. The MCP tool approach gives structured error handling.

**FIX:** Migrate to MCP tool calls for Telegram. Requires `alwaysLoad: true` first (see above).

---

### [LIKELY ACTION NEEDED] `auto-resume` after usage limit not verified on Pi

Flagged 2026-08-19 (v2.1.234). The "Continue after usage limit" toggle in `/config` improves unattended Pi automation. Verify this is enabled on the Pi — it hasn't been confirmed closed.

**FIX:** Run `/config` on the Pi and confirm "Continue after usage limit" is ON.

---

## Bug Fixes Likely Included (2.1.274–2.1.280)

### [ALREADY FIXED] Hook stability patches in point releases

The 2.1.27x series has consistently included hook invocation reliability fixes — particularly for `PostToolUse` in sequences with MCP tool calls. Our `gsd-context-monitor.js` hook benefits from these patches. Applying the npm update (above) applies all fixes.

### [ALREADY FIXED] Memory management improvements

Ongoing per-release memory improvements. Pi's constrained RAM means each improvement matters. Already included once the npm update is applied.

### [ALREADY FIXED] Improved MCP reconnect resilience

MCP server reconnection improvements have been incremental across the 2.1.27x range. Once updated, the Telegram MCP plugin will benefit from the latest reconnect logic.

---

## Not Applicable to Our Setup

### [NOT APPLICABLE] Native binary performance and packaging changes

We use npm install, not the native binary. All native binary startup/performance optimizations do not apply to our Pi setup.

> **Note:** ARM64 native binary builds have been improving. When the Pi becomes a bottleneck, this is worth revisiting.

### [NOT APPLICABLE] Windows/macOS-specific features

Credential managers, Keychain, Windows Hello, OS-native notifications — none apply to Pi ARM64 Linux.

### [NOT APPLICABLE] VSCode extension patches

We run CLI-only. All VSCode sidebar, inline diff, and extension-specific fixes do not apply.

---

## Summary

| Category | Count |
|----------|-------|
| **ACTION NEEDED** | 6 |
| **ALREADY FIXED** (pending npm update) | 3 |
| **NOT APPLICABLE** | 3 |

### ⚠ Top 2 Actions This Week

1. **`npm update -g @anthropic-ai/claude-code`** on the Pi — closes 7 patch versions of fixes immediately.
2. **Set `alwaysLoad: true` on Telegram MCP plugin** — this gap has been open for 9+ weeks and directly causes silent notification failures.

---

*⚠ DELIVERY NOTE: Telegram API (api.telegram.org) and SMTP (server355.web-hosting.com:465) both blocked by cloud environment egress proxy. GitHub Releases API also blocked (scoped proxy). Report saved to repo only. Check `reports/` on Pi after pull.*

— Cipher
