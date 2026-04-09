# BLU G71L Gateway — Session Handoff

**Last updated:** 2026-02-11
**Last phase completed:** Phase 7 (all phases complete)
**Status:** Gateway running, WhatsApp + Telegram connected, watchdog active

---

## Device Connection

- **ADB serial:** `2010308022804741`
- **USB port on Mac:** `usb:20-2.3`
- **Verify connected:** `adb devices -l | grep 2010308022804741`
- **Other devices on this Mac:** A059 (serial `00152154Q001211`, port `usb:20-4`) and Genymotion emulator — always target the G71L explicitly with `-s 2010308022804741`

---

## Execution State

### Phase 1: Data Audit and Selective Backup — COMPLETE

All data backed up to `~/blu-backup/` on the Mac.

| Item | Status | Location on Mac | Verified |
|------|--------|-----------------|----------|
| WhatsApp Databases (605 MB, 8 files) | Done | `~/blu-backup/whatsapp/Databases/` | Yes |
| WhatsApp Media non-video (3.1 GB) | Done | `~/blu-backup/whatsapp/Media/` (13 subdirs) | Yes |
| WhatsApp Video (6656 files, ~35 GB) | Done | `~/blu-backup/whatsapp/Media/WhatsApp Video/` | Yes — 6656/6656 |
| Camera photos (351 files, 1.6 GB) | Done | `~/blu-backup/photos/DCIM/Camera/` | Yes |
| Screenshots (1.3 GB) | Done | `~/blu-backup/photos/Pictures/Screenshots/` | Yes |
| Twitter images (832 MB) | Done | `~/blu-backup/photos/Pictures/Twitter/` | Yes |
| Documents/Work + Mirror + PNGs | Done | `~/blu-backup/docs/Work/`, `Mirror/`, loose PNGs | Yes |
| Documents/Regression (no Anaconda EXE) | Done | `~/blu-backup/docs/Regression/` (18 files) | Yes |
| Documents/sleep-data (3063 m4a files) | Done | `~/blu-backup/docs/Documents/sleep-data/rec/` | Yes — 3063/3063 |
| Music (87 dirs + 2 loose files, 24 GB) | Done | `~/blu-backup/music/Music/` | Yes |
| Downloads (353 MB) | Done | `~/blu-backup/downloads/Download/` | Yes |
| BandLab (28 MB) | Done | `~/blu-backup/misc/bandlab/` | Yes |
| Ringtones (97 MB) | Done | `~/blu-backup/misc/Ringtones/` | Yes |
| Obsidian | Done | Empty (nothing to pull) | N/A |
| **Total** | **71 GB** | `~/blu-backup/` | **All verified** |

**Skipped (by plan):** Movies, YouTube cache, Twitter cache, Telegram cache, Anaconda installer EXE.

**WhatsApp cloud backup (Phase 1.3):** Not done. Optional — do this before cleanup if desired.

### Phase 2: Storage Cleanup — COMPLETE

**Result:** 98 GB free (up from 13 GB). Reclaimed 85 GB.

**Deleted:**
- All WhatsApp Media (37 GB) — used `find -type f -delete` for WhatsApp Video since `rm -rf` timed out on the 6656-file directory
- All Music (25 GB)
- Camera, Screenshots, Twitter, Downloads, Movies, Documents
- YouTube data, Twitter data, Telegram cache
- 97 third-party apps uninstalled via `pm uninstall --user 0`

**Remaining apps (8):** WhatsApp, Telegram, GitHub, Airtel, SafeBoda, Sanlam, SCB Banking, NSSF. Carrier/banking apps are harmless.

**Note:** `rm -rf` on large directories (6000+ files) causes ADB disconnects on this device. Use `find -type f -delete` instead.

### Phase 3: Termux Setup — COMPLETE

**Installed apps (all from F-Droid via ADB sideload):** Termux, Termux:API, Termux:Boot.

**Base packages installed:** openssh, git, curl, wget, jq, termux-api, termux-auth.

**Key fix:** Phone clock was set to Sept 2025; fixed via `settings put global auto_time 1`. Without correct time, `pkg update` fails ("Release file not valid yet").

**Key fix:** Storage permissions granted via `adb shell pm grant com.termux android.permission.WRITE_EXTERNAL_STORAGE`. Running `termux-setup-storage` inside Termux creates `~/storage/` symlinks.

### Phase 4: Node.js + Moltbot Install — COMPLETE

- **Node.js:** v25.3.0 (from Termux pkg)
- **npm:** 11.9.0
- **Build tools:** python3, make, clang, pkg-config, libjpeg-turbo, libpng, libwebp
- **Moltbot:** clawdbot@2026.1.24-3 (npm published name is `clawdbot`, not `moltbot`)
- **npm global prefix:** `~/.npm-global`
- **Symlink:** `~/.npm-global/bin/moltbot -> clawdbot`

**Key fix:** `@mariozechner/clipboard` fails on Android (no `clipboard-android-arm64` binary published). Fixed by patching `~/.npm-global/lib/node_modules/clawdbot/node_modules/@mariozechner/clipboard/index.js` with a no-op stub. This patch must be reapplied after `npm update -g clawdbot`.

**Key fix:** PATH management through `adb shell input text` is fragile (`$` signs get eaten). Used absolute paths in exports: `export PATH=/data/data/com.termux/files/usr/bin:/data/data/com.termux/files/home/.npm-global/bin`.

### Phase 5: Channel Configuration — COMPLETE

- **Gateway mode:** `local` (configured)
- **Gateway auth token:** generated via `moltbot doctor`
- **AI provider:** OpenRouter (key stored in `~/.clawdbot/agents/main/agent/auth-profiles.json`)
- **WhatsApp:** Connected (selfChatMode, allowFrom +256779006922, QR scan completed)
- **Telegram:** Connected (@SeanVonMoltbot, dmPolicy: pairing)
- **Plugins enabled:** `whatsapp`, `telegram` (both via `plugins.entries.<id>.enabled: true`)
- **Logging:** Set to `/data/data/com.termux/files/usr/tmp/moltbot/moltbot.log`

**Critical discovery:** Bundled plugins are disabled by default (`BUNDLED_ENABLED_BY_DEFAULT` is empty in `src/plugins/config-state.ts`). Must explicitly enable each channel plugin.

**Critical discovery:** Android has no `/tmp`. All `moltbot` commands require the proot wrapper:
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot <command>
```

### Phase 6: Battery and Background Survival — COMPLETE

**ADB-automated settings:**
- Doze whitelist: com.termux, com.termux.api, com.termux.boot
- RUN_IN_BACKGROUND: allowed for all three
- Adaptive battery: disabled
- Stay awake while plugged: enabled (value 3 = USB + AC + wireless)
- Wake lock: active

**Manual settings still needed on phone:**
- Settings > Apps > Termux > Battery > Unrestricted
- Disable BLU DuraSpeed if present (no DuraSpeed package found)

### Phase 7: Persistent Gateway Service — COMPLETE

**Boot script:** `~/.termux/boot/start-moltbot.sh`
- Waits 10s after boot, acquires wake lock, sets PATH, starts gateway on port 18789

**Watchdog:** `~/moltbot-watchdog.sh`
- Checks every 60s, restarts gateway if not running

**Widget shortcuts:** `~/.shortcuts/`
- `moltbot-status.sh` — runs `moltbot channels status --probe`
- `moltbot-restart.sh` — kills and restarts gateway
- `moltbot-logs.sh` — shows last 30 lines of gateway log

### Phase 8: Verification — COMPLETE

- Gateway running (port 18789 listening)
- WhatsApp connected and auto-replying ("Listening for personal WhatsApp inbound messages")
- Telegram **disabled** (was crashing the gateway — see Known Issues)
- Watchdog running (auto-restarted gateway successfully)
- Boot script written and verified
- AI provider: **Google Gemini 2.5 Flash (direct)** — free tier, no credit limits
- Self-chat verified: inbound message received and auto-replied
- Model switching via `/model` command available (16 models configured)

**Provider history:**
1. Initially configured with `anthropic/claude-opus-4-5` → failed (no Anthropic auth, only OpenRouter)
2. Switched to `openrouter/google/gemini-2.5-flash` → 402 errors (OpenRouter credit pre-authorization exceeded balance)
3. Switched to `google/gemini-2.5-flash` (direct Google API key) → **working**

---

## Known Issues and Workarounds

### Telegram crashes the gateway

Telegram's `setMyCommands` API call fails on the phone's network, triggering an unhandled promise rejection that kills the entire Node.js process. This creates a crash loop (start → Telegram fails → crash → watchdog restart → repeat). WhatsApp works fine on its own.

**Current state:** Telegram disabled (`channels.telegram.enabled: false`, `plugins.entries.telegram.enabled: false`).

**To re-enable:** Fix the Telegram network issue first (may be carrier DNS, bot token, or transient), then:
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set channels.telegram.enabled true
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set plugins.entries.telegram.enabled true
pkill -f "moltbot gateway"
```

### OpenRouter credit pre-authorization

OpenRouter pre-authorizes the full `max_tokens` from your credit balance before generating. Even "free" models fail with 402 if your balance can't cover the max. Setting `params.maxTokens` in the model config helps but doesn't fully solve it with very low balances. **Recommendation:** Use a direct provider API key (Google, Anthropic, OpenAI) instead of OpenRouter when credits are limited.

### USB transfer reliability

The USB connection to this device drops after approximately 20 GB of continuous `adb pull` transfer. This was consistent across multiple attempts.

**Working strategies (in order of preference):**
1. **Per-directory `adb pull`** — pull each subdirectory individually in a loop. Most reliable, handles special characters in filenames.
2. **Per-file `adb pull`** — for directories with thousands of files (WhatsApp Video). Track progress with missing-file diffs.
3. **`adb exec-out tar`** — streams a tarball. Good for many-small-file dirs (Camera, sleep-data). Can truncate on streams >5 GB.
4. **Bulk `adb pull`** — works for directories <15 GB. Will disconnect on larger pulls.

**Recovery pattern when a pull disconnects:**
```bash
# 1. Verify device is back
adb devices -l | grep 2010308022804741
# 2. Get file lists from phone and local
adb -s 2010308022804741 shell 'ls "/sdcard/path/"' | tr -d '\r' | sort > /tmp/phone.txt
ls ~/blu-backup/local/ | sort > /tmp/local.txt
# 3. Find missing files
comm -23 /tmp/phone.txt /tmp/local.txt > /tmp/missing.txt
# 4. Pull missing files in a loop
while IFS= read -r file; do
  adb -s 2010308022804741 pull "/sdcard/path/$file" ~/blu-backup/local/
done < /tmp/missing.txt
```

### Android shell quirks

- `sort -h` (human-readable) is not supported. Use `sort -rn` (reverse numeric).
- Shell quoting: use single quotes around the entire shell command to avoid double-escaping spaces in paths.
- `du -sh` works but `du` output is in KB (not human-readable by default on some Android shells).
- `rm -rf` on directories with 6000+ files causes ADB disconnects. Use `find /path -type f -delete` instead — it works incrementally and survives.

### Clipboard native binding (Termux-specific)

`@mariozechner/clipboard` expects a platform-specific binary `clipboard-android-arm64` which does not exist on npm. The workaround is a no-op stub replacing the clipboard `index.js`:

```bash
# Stub content (all functions return no-op):
cat > ~/.npm-global/lib/node_modules/clawdbot/node_modules/@mariozechner/clipboard/index.js << 'EOF'
const n=()=>{};
module.exports={availableFormats:n,getText:n,setText:n,hasText:n,getImageBinary:n,getImageBase64:n,setImageBinary:n,setImageBase64:n,hasImage:n,getHtml:n,setHtml:n,hasHtml:n,getRtf:n,setRtf:n,hasRtf:n,clear:n,watch:n,callThreadsafeFunction:n};
EOF
```

This must be reapplied after each `npm update -g clawdbot`.

### ADB input text limitations

`adb shell input text` cannot reliably pass `$` characters (they get expanded by the ADB shell layer). Workarounds:
- Use absolute paths instead of `$HOME` or `$PATH` variables
- Use heredocs with `<< 'EOF'` (single-quoted delimiter) for multi-line file writes
- Use `adb shell 'single-quoted-outer'` to prevent ADB shell expansion

### Mac disk space

Pulling 71 GB of backups filled the Mac's disk. If continuing work that involves large data on the Mac, ensure sufficient free space first (`df -h /System/Volumes/Data`).

---

## File Locations

| What | Where |
|------|-------|
| Phone backups | `~/blu-backup/` on Mac |
| Implementation guide | `docs/blu-gateway/implementation-guide.md` |
| This handoff | `docs/blu-gateway/handoff.md` |
| Context flow | `docs/blu-gateway/context-flow.md` |
| Boot script (on phone) | `~/.termux/boot/start-moltbot.sh` |
| Watchdog (on phone) | `~/moltbot-watchdog.sh` |
| Widget shortcuts (on phone) | `~/.shortcuts/moltbot-{status,restart,logs}.sh` |
| Clipboard stub (on phone) | `~/.npm-global/lib/node_modules/clawdbot/node_modules/@mariozechner/clipboard/index.js` |
| Gateway log (on phone) | `~/moltbot-gateway.log` |
| Moltbot config (on phone) | `~/.clawdbot/` |
| Termux widget script references | `scripts/termux-quick-auth.sh`, `scripts/termux-auth-widget.sh` |
| WhatsApp channel docs | `docs/channels/whatsapp.md` |
| Telegram channel docs | `docs/channels/telegram.md` |
| Gateway runbook | `docs/gateway/index.md` |
| Raspberry Pi guide (similar pattern) | `docs/platforms/raspberry-pi.md` |
