# BLU G71L Gateway Implementation Guide

## Objective

Repurpose a BLU G71L Android phone as an always-on Moltbot gateway host, bridging WhatsApp and Telegram to an AI agent via Termux + Node.js.

## Device

- **Model:** BLU G71L (product: G0710WW)
- **OS:** Android 11 (API 30)
- **Hardware:** 4GB RAM, 128GB storage
- **ADB serial:** `2010308022804741`
- **USB port (on Mac):** `usb:20-2.3`

---

## Phase 1: Data Audit and Selective Backup

Back up all personal data from the phone to the Mac via ADB before wiping for server use.

### 1.1 Storage Audit

Run from Mac targeting the BLU via `-s 2010308022804741`:

```bash
adb -s 2010308022804741 shell df -h /data
adb -s 2010308022804741 shell "du -s /sdcard/Music/*/ 2>/dev/null | sort -rn"
adb -s 2010308022804741 shell "du -s /sdcard/Documents/*/ 2>/dev/null | sort -rn"
adb -s 2010308022804741 shell "du -s /sdcard/Android/media/com.whatsapp/WhatsApp/Media/*/ 2>/dev/null | sort -rn"
adb -s 2010308022804741 shell "du -s /sdcard/Android/media/com.whatsapp/WhatsApp/Databases/ 2>/dev/null"
```

Note: Android's `sort` does not support `-h` flag. Use `-rn` (numeric) instead.

### Storage Inventory

| Item | Size | Priority |
|------|------|----------|
| WhatsApp Media (Video dominant: 35 GB of 37.3 GB) | 37.3 GB | MUST |
| WhatsApp Databases | 605 MB | MUST |
| Music/ (87 dirs + 2 loose files) | 24.9 GB | MUST |
| Documents/sleep-data/ (3063 m4a recordings) | ~5 GB | MUST |
| Documents/Regression Hands on/ (minus Anaconda EXE) | ~42 MB | MUST |
| Documents/Work/ + Mirror/ + loose PNGs | ~3 MB | MUST |
| DCIM/Camera/ (351 files) | 1.6 GB | MUST |
| Pictures/Screenshots/ | 1.3 GB | MUST |
| Pictures/Twitter/ | 833 MB | SHOULD |
| Downloads/ | 354 MB | SELECTIVE |
| BandLab data | ~28 MB | MUST |
| Ringtones/ | 90 MB | SHOULD |
| Obsidian data | ~11 KB | MUST (tiny) |
| CamScanner | Not found | SKIP |
| Recordings/ | Empty | SKIP |
| Movies/, YouTube cache, Twitter cache | ~3.3 GB | SKIP |

**Total to back up: ~71 GB**

### 1.2 Pull Backups to Mac

Destination: `~/blu-backup/`

```bash
mkdir -p ~/blu-backup/{whatsapp,photos,docs,music,downloads,misc}
```

#### Pull order (by priority)

**Priority 1 — Small irreplaceable items:**
```bash
adb -s 2010308022804741 pull /sdcard/Android/media/com.whatsapp/WhatsApp/Databases ~/blu-backup/whatsapp/
adb -s 2010308022804741 pull /sdcard/Documents/Work ~/blu-backup/docs/Work/
adb -s 2010308022804741 pull /sdcard/Documents/Mirror ~/blu-backup/docs/Mirror/
adb -s 2010308022804741 pull "/sdcard/Documents/Regression Hands on/Regression" ~/blu-backup/docs/Regression/
adb -s 2010308022804741 pull /sdcard/Android/data/com.bandlab.bandlab ~/blu-backup/misc/bandlab/
```

Note: The Anaconda EXE in `Regression Hands on/` is 997 MB and re-downloadable. Skip it.

**Priority 2 — Personal media:**
```bash
adb -s 2010308022804741 pull /sdcard/DCIM/Camera ~/blu-backup/photos/Camera/
adb -s 2010308022804741 pull /sdcard/Pictures/Screenshots ~/blu-backup/photos/Screenshots/
adb -s 2010308022804741 pull /sdcard/Pictures/Twitter ~/blu-backup/photos/Twitter/
adb -s 2010308022804741 pull /sdcard/Ringtones ~/blu-backup/misc/Ringtones/
adb -s 2010308022804741 pull /sdcard/Download ~/blu-backup/downloads/
```

**Priority 3 — Large items (Music, sleep-data):**
```bash
adb -s 2010308022804741 pull /sdcard/Music ~/blu-backup/music/
adb -s 2010308022804741 pull /sdcard/Documents/sleep-data ~/blu-backup/docs/sleep-data/
```

**Priority 4 — WhatsApp Media (largest, pull last):**
```bash
# Non-video first (~3 GB)
for dir in "WhatsApp Images" "WhatsApp Documents" "WhatsApp Audio" "WhatsApp Voice Notes" \
           "WhatsApp Stickers" "WhatsApp Video Notes" "WhatsApp Animated Gifs" \
           "WhatsApp Profile Photos" "WhatsApp Sticker Packs" "WhatsApp AI Media" \
           "WhatsApp Backup Excluded Stickers" "WallPaper" " AI Media"; do
  adb -s 2010308022804741 pull "/sdcard/Android/media/com.whatsapp/WhatsApp/Media/$dir" ~/blu-backup/whatsapp/Media/
done

# Video (~35 GB) — see transfer strategies below
adb -s 2010308022804741 pull "/sdcard/Android/media/com.whatsapp/WhatsApp/Media/WhatsApp Video" ~/blu-backup/whatsapp/Media/
```

#### Transfer strategies for large pulls

USB transfers to this device disconnect after ~20 GB of continuous transfer. Mitigations:

1. **Tar streaming** (best for many small files):
   ```bash
   adb -s 2010308022804741 exec-out "tar cf - -C /sdcard DCIM/Camera" > ~/blu-backup/photos/camera.tar
   ```
   Caveat: also truncates on very long streams (>5 GB). Split into batches if needed.

2. **Batch file pulling** (best for large directories with known file lists):
   ```bash
   # Get file list, split into batches, pull individually
   adb shell 'ls "/sdcard/path/"' | tr -d '\r' | sort > /tmp/phone.txt
   ls ~/blu-backup/local/ | sort > /tmp/local.txt
   comm -23 /tmp/phone.txt /tmp/local.txt > /tmp/missing.txt
   # Loop over missing files
   while IFS= read -r file; do
     adb -s 2010308022804741 pull "/sdcard/path/$file" ~/blu-backup/local/
   done < /tmp/missing.txt
   ```

3. **Per-directory pulling** (best for Music with special chars in names):
   ```bash
   # Pull each album directory individually
   while IFS= read -r dir; do
     adb -s 2010308022804741 pull "/sdcard/Music/$dir" ~/blu-backup/music/Music/
   done < /tmp/music-dirs.txt
   ```

### 1.3 WhatsApp Cloud Backup (optional)

Briefly connect to WiFi: WhatsApp > Settings > Chats > Chat Backup > Back Up Now (Google Drive). Then back to airplane mode.

### 1.4 Verify Backups

```bash
du -sh ~/blu-backup/*/
# Cross-reference against inventory sizes
```

Expected totals:
- `whatsapp/`: ~38 GB
- `photos/`: ~3.8 GB
- `docs/`: ~5.1 GB
- `music/`: ~24 GB
- `downloads/`: ~353 MB
- `misc/`: ~117 MB
- **Total: ~71 GB**

---

## Phase 2: Storage Cleanup

Target: 60+ GB free on the phone. Only proceed after verifying corresponding backups.

### 2.1 Delete backed-up media

```bash
# WhatsApp media (~37 GB)
adb -s 2010308022804741 shell rm -rf /sdcard/Android/media/com.whatsapp/WhatsApp/Media

# Music (~25 GB)
adb -s 2010308022804741 shell rm -rf /sdcard/Music/*

# Camera/Photos (~3 GB)
adb -s 2010308022804741 shell rm -rf /sdcard/DCIM/Camera/*
adb -s 2010308022804741 shell rm -rf /sdcard/Pictures/Screenshots/*
adb -s 2010308022804741 shell rm -rf /sdcard/Pictures/Twitter/*

# Documents (~6 GB)
adb -s 2010308022804741 shell rm -rf /sdcard/Documents/*

# Downloads (~354 MB)
adb -s 2010308022804741 shell rm -rf /sdcard/Download/*

# Movies (~500 MB)
adb -s 2010308022804741 shell rm -rf /sdcard/Movies/*
```

### 2.2 Clear app caches

```bash
adb -s 2010308022804741 shell pm clear com.google.android.youtube
adb -s 2010308022804741 shell pm clear com.twitter.android
adb -s 2010308022804741 shell rm -rf /sdcard/Android/data/org.telegram.messenger/cache/*
```

### 2.3 Uninstall unused apps

For a dedicated server, keep only: WhatsApp (if using same number for linked device), Telegram (optional), Settings, basic system apps, F-Droid, Termux suite.

Remove via ADB:
```bash
adb -s 2010308022804741 shell pm uninstall --user 0 <package.name>
```

Categories to remove:
- AI/Chat: Claude, ChatGPT, DeepSeek, Grok, Perplexity, Poe, AbacusAI
- Social: Instagram, Threads, Snapchat, Twitter/X, Bluesky, Clubhouse, Pinterest
- Streaming: Spotify, SoundCloud, YouTube Music, Podcasts, Podbean, NewPipe
- Games: Chess, Habitica
- Productivity: CamScanner, Obsidian, Google Docs/Sheets/Keep
- Shopping/Other: Glovo, Jumia, OLX, Livescore, Duolingo, WeTransfer, Shazam

### 2.4 Verify cleanup

```bash
adb -s 2010308022804741 shell df -h /data
# Target: 60+ GB free
```

---

## Phase 3: Termux Setup

### 3.1 Install from F-Droid (NOT Play Store)

On the phone browser, install from F-Droid:
- **Termux**
- **Termux:API**
- **Termux:Boot**
- **Termux:Widget**

### 3.2 Base packages

```bash
pkg update && pkg upgrade -y
pkg install -y openssh git curl wget jq termux-api
termux-setup-storage
```

### 3.3 Enable SSH

```bash
passwd
sshd          # port 8022
ifconfig wlan0 | grep "inet "
# From Mac: ssh -p 8022 <phone-ip>
```

---

## Phase 4: Node.js 22 + Moltbot Install

### 4.1 Node.js

```bash
pkg install nodejs -y
node -v   # if v22+, done; otherwise use nvm
```

### 4.2 npm global prefix

```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 4.3 Build tools

```bash
pkg install -y python3 make clang pkg-config libjpeg-turbo libpng libwebp
```

### 4.4 Install Moltbot

```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g moltbot@latest
```

### 4.5 Verify

```bash
moltbot --version
moltbot doctor
```

---

## Phase 5: Channel Configuration

### 5.1 Gateway mode

```bash
moltbot config set gateway.mode local
```

### 5.2 AI provider

```bash
moltbot models auth setup-token --provider anthropic
```

### 5.3 WhatsApp (Baileys linked device)

```bash
moltbot config set channels.whatsapp.dmPolicy allowlist
moltbot config set channels.whatsapp.allowFrom '"+YOURNUMBER"'
moltbot channels login --verbose
# Scan QR from primary WhatsApp phone
```

### 5.4 Telegram

```bash
moltbot config set channels.telegram.enabled true
moltbot config set channels.telegram.botToken "TOKEN_FROM_BOTFATHER"
moltbot config set channels.telegram.dmPolicy pairing
```

---

## Phase 6: Battery and Background Survival

### 6.1 Phone settings

- Settings > Apps > Termux > Battery > **Unrestricted** (also Termux:Boot, Termux:API)
- Settings > Battery > Adaptive Battery > **OFF**
- Developer Options > Stay awake (while charging) > **ON**
- Disable BLU "DuraSpeed" or similar if present

### 6.2 ADB Doze whitelist

```bash
adb -s 2010308022804741 shell dumpsys deviceidle whitelist +com.termux
adb -s 2010308022804741 shell dumpsys deviceidle whitelist +com.termux.api
adb -s 2010308022804741 shell dumpsys deviceidle whitelist +com.termux.boot
```

### 6.3 Wake lock

```bash
termux-wake-lock
```

### 6.4 Power

Slow charger (5V/1A), ventilated spot. Avoid fast chargers for long-term use.

---

## Phase 7: Persistent Gateway Service

### 7.1 Test manually

```bash
moltbot gateway --port 18789 --verbose
```

### 7.2 Boot script: `~/.termux/boot/start-moltbot.sh`

```bash
#!/data/data/com.termux/files/usr/bin/bash
sleep 10
termux-wake-lock
export PATH="$HOME/.npm-global/bin:$PATH"
export NODE_OPTIONS="--max-old-space-size=1536"
nohup moltbot gateway --port 18789 --force > ~/moltbot-gateway.log 2>&1 &
echo $! > ~/moltbot-gateway.pid
```

```bash
chmod +x ~/.termux/boot/start-moltbot.sh
```

### 7.3 Watchdog: `~/moltbot-watchdog.sh`

```bash
#!/data/data/com.termux/files/usr/bin/bash
while true; do
  if ! pgrep -f "moltbot gateway" > /dev/null; then
    echo "[$(date)] Restarting gateway..." >> ~/moltbot-watchdog.log
    ~/.termux/boot/start-moltbot.sh
  fi
  sleep 60
done
```

### 7.4 Widget shortcuts: `~/.shortcuts/`

Reference patterns: `scripts/termux-quick-auth.sh`, `scripts/termux-auth-widget.sh`

- **moltbot-status.sh** — `moltbot channels status --probe` + `termux-toast`
- **moltbot-restart.sh** — kill + restart gateway
- **moltbot-logs.sh** — `tail -30 ~/moltbot-gateway.log`

---

## Phase 8: Verification

1. `moltbot channels status --probe` — WhatsApp + Telegram connected
2. WhatsApp message > AI response
3. Telegram message > AI response
4. Lock screen, wait 30 min, message > still responds
5. Reboot phone > Termux:Boot auto-starts > message > still responds

---

## Key Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| Android kills Termux | Wake lock + Doze whitelist + unrestricted battery + watchdog |
| `sharp` native addon fails | `SHARP_IGNORE_GLOBAL_LIBVIPS=1` or `--ignore-optional` |
| Storage fills up | Log rotation, periodic `~/.clawdbot/media/` cleanup |
| Node OOM (4GB RAM) | `--max-old-space-size=1536`, watchdog auto-restart |
| WhatsApp linked device disconnects | Auto-reconnect; re-scan QR if session revoked |
| USB transfers disconnect | Batch pulls, tar streaming, per-directory pulls |
