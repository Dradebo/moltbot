# Android Gateway Setup Guide

A complete, reusable guide for turning any Android phone into an always-on Moltbot gateway host using Termux and Node.js.

**Tested on:** BLU G71L (Android 11, 4GB RAM, 128GB storage). Should work on any ARM64 Android 9+ device with Termux support.

---

## Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Android version | 9 (API 28) | 11+ |
| RAM | 2 GB | 4 GB |
| Free storage | 4 GB | 10+ GB |
| Network | WiFi | WiFi (SIM not needed) |
| USB cable | Data cable to host computer | USB-A to USB-C |
| Host computer | macOS/Linux with ADB installed | macOS with Homebrew |

**Important:** The phone does NOT need a SIM card. WiFi is sufficient for all gateway operations (WhatsApp linked device, Telegram bot, AI API calls).

---

## Quick Reference: ADB Command Pattern

All setup commands are typed into Termux on the phone via ADB from the host computer. The pattern:

```bash
# Find your device serial
adb devices -l

# Type a command into Termux (replace SERIAL with your device serial)
adb -s SERIAL shell "input text 'your%scommand%shere'"
adb -s SERIAL shell "input keyevent 66"   # press Enter
```

- `%s` = space (Android `input text` does not accept literal spaces)
- `input keyevent 66` = Enter key
- `input keyevent 67` = Backspace

**Reading output back:** Redirect command output to `/sdcard/cmd_out.txt`, then read it from the host:

```bash
# On the phone (typed via input text):
some-command > /sdcard/cmd_out.txt 2>&1

# On the host:
adb -s SERIAL shell cat /sdcard/cmd_out.txt
```

**Creating files remotely:** Use base64 encoding to avoid shell escaping nightmares:

```bash
# On the host: encode your file content
echo 'file content here' | base64
# Output: ZmlsZSBjb250ZW50IGhlcmUK

# On the phone (typed via input text):
echo ZmlsZSBjb250ZW50IGhlcmUK | base64 -d > ~/target-file.sh
```

---

## Phase 1: Device Preparation

### 1.1 Connect via ADB

```bash
# Enable Developer Options on the phone:
# Settings > About Phone > tap "Build number" 7 times
# Settings > Developer Options > USB Debugging > ON

# Connect USB and verify
adb devices -l
# Note the serial number (e.g., 2010308022804741)
export ADB_SERIAL="YOUR_SERIAL_HERE"
```

### 1.2 Back Up Personal Data (if repurposing a used phone)

See [implementation-guide.md](implementation-guide.md) Phase 1 for a detailed backup procedure.

Key points:
- Use `adb pull` for transfers under 15 GB
- For large directories (20+ GB), pull subdirectories individually
- `rm -rf` on directories with 6000+ files can crash ADB; use `find -type f -delete` instead
- Track progress with file-list diffs when transfers disconnect

### 1.3 Free Storage

Uninstall unnecessary apps to reclaim space:

```bash
# List third-party apps
adb -s $ADB_SERIAL shell pm list packages -3

# Uninstall (user-level, reversible with factory reset)
adb -s $ADB_SERIAL shell pm uninstall --user 0 com.example.app
```

**Keep:** WhatsApp (if using linked device on same number), Settings, F-Droid, Termux suite.

### 1.4 Fix System Clock

Many Termux operations fail silently if the system clock is wrong (package repos reject stale timestamps).

```bash
# Enable automatic time
adb -s $ADB_SERIAL shell settings put global auto_time 1

# Verify
adb -s $ADB_SERIAL shell date
```

---

## Phase 2: Termux Installation

### 2.1 Install from F-Droid (NOT Play Store)

The Play Store version of Termux is deprecated and will not work. Install these from F-Droid:

1. **Termux** — terminal emulator
2. **Termux:API** — `termux-wake-lock`, `termux-toast`, etc.
3. **Termux:Boot** — auto-start scripts on device boot
4. **Termux:Widget** — home screen shortcut tiles (optional)

If you can't use F-Droid on the phone, sideload the APKs via ADB:

```bash
# Download APKs from https://f-droid.org/packages/com.termux/
adb -s $ADB_SERIAL install com.termux.apk
adb -s $ADB_SERIAL install com.termux.api.apk
adb -s $ADB_SERIAL install com.termux.boot.apk
```

### 2.2 Grant Storage Permissions

```bash
adb -s $ADB_SERIAL shell pm grant com.termux android.permission.WRITE_EXTERNAL_STORAGE
```

Then inside Termux, run:
```bash
termux-setup-storage
```

This creates `~/storage/` symlinks to `/sdcard/` directories.

### 2.3 Base Packages

Open Termux on the phone (or type via ADB `input text`):

```bash
pkg update && pkg upgrade -y
pkg install -y openssh git curl wget jq termux-api proot
```

**Why proot?** Moltbot expects `/tmp` to exist, but Android's root filesystem is read-only. `proot` provides a bind mount. See [Lessons Learned](lessons-learned.md#the-tmp-problem) for details.

### 2.4 Enable SSH (optional but recommended)

```bash
passwd        # set a password
sshd          # starts on port 8022
ifconfig wlan0 | grep "inet "
```

From the host computer:
```bash
ssh -p 8022 PHONE_IP
```

SSH is much easier than typing everything via `adb shell input text`.

---

## Phase 3: Node.js and Moltbot Installation

### 3.1 Install Node.js

```bash
pkg install nodejs -y
node -v   # Should be v22+ (Termux ships current LTS or newer)
```

### 3.2 Configure npm Global Prefix

Avoid permission issues with global installs:

```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 3.3 Build Tools for Native Addons

```bash
pkg install -y python3 make clang pkg-config libjpeg-turbo libpng libwebp
```

### 3.4 Install Moltbot

```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g moltbot@latest
```

If native dependencies fail completely:
```bash
npm install -g moltbot@latest --ignore-optional
```

### 3.5 Patch Clipboard (Android-specific)

The `@mariozechner/clipboard` package has no ARM64 Android binary. Stub it out:

```bash
cat > ~/.npm-global/lib/node_modules/clawdbot/node_modules/@mariozechner/clipboard/index.js << 'EOF'
const n=()=>{};
module.exports={availableFormats:n,getText:n,setText:n,hasText:n,getImageBinary:n,getImageBase64:n,setImageBinary:n,setImageBase64:n,hasImage:n,getHtml:n,setHtml:n,hasHtml:n,getRtf:n,setRtf:n,hasRtf:n,clear:n,watch:n,callThreadsafeFunction:n};
EOF
```

**This stub must be reapplied after every `npm update -g clawdbot`.**

### 3.6 Verify Installation

```bash
moltbot --version
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot doctor
```

**Important:** All `moltbot` commands on Android need the proot wrapper:
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot <command>
```

Consider adding an alias to `~/.bashrc`:
```bash
echo 'alias mb="proot --link2symlink -b \$PREFIX/tmp:/tmp moltbot"' >> ~/.bashrc
source ~/.bashrc
# Now use: mb doctor, mb config list, mb gateway, etc.
```

---

## Phase 4: Configuration

### 4.1 Gateway Mode

```bash
moltbot config set gateway.mode local
```

### 4.2 Logging Path

Default `/tmp/moltbot` does not exist on Android. Set an Android-friendly path:

```bash
moltbot config set logging.file /data/data/com.termux/files/usr/tmp/moltbot/moltbot.log
```

### 4.3 Enable Channel Plugins

Bundled plugins are **disabled by default**. You must explicitly enable each channel you want:

```bash
moltbot config set plugins.entries.whatsapp.enabled true
moltbot config set plugins.entries.telegram.enabled true
```

Without this step, you will get "Unsupported channel" errors.

### 4.4 AI Provider (OpenRouter)

```bash
moltbot onboard --auth-choice openrouter-api-key
# Paste your OpenRouter API key when prompted
```

Or configure directly:
```bash
moltbot config set auth.profiles.openrouter:manual.provider openrouter
moltbot config set auth.profiles.openrouter:manual.mode token
# Then set the token in ~/.clawdbot/agents/main/agent/auth-profiles.json
```

See [Expanding Providers](expanding-providers.md) for other AI backends.

### 4.5 WhatsApp Configuration

```bash
# Self-chat mode: message yourself to talk to the bot
moltbot config set channels.whatsapp.selfChatMode true

# Restrict who can message the bot
moltbot config set channels.whatsapp.dmPolicy allowlist
moltbot config set channels.whatsapp.allowFrom '["+YOURPHONENUMBER"]'
```

### 4.6 WhatsApp Login (QR Code)

```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot channels login --verbose
```

A QR code will appear in the terminal. Scan it with WhatsApp on your primary phone:
- WhatsApp > Settings > Linked Devices > Link a Device > scan the QR code

**Tips:**
- Use SSH from a wider terminal window if the QR code is too large to scan
- The QR code refreshes every ~20 seconds; have your phone camera ready before running the command
- After successful scan, you'll see: "WhatsApp Web connected" and "Linked after restart; web session ready"

### 4.7 Telegram Configuration

1. Create a bot via Telegram's @BotFather (send `/newbot` and follow prompts)
2. Copy the bot token

```bash
moltbot config set channels.telegram.enabled true
moltbot config set channels.telegram.botToken "YOUR_BOT_TOKEN"
moltbot config set channels.telegram.dmPolicy pairing
```

### 4.8 Verify Configuration

```bash
moltbot config list > /sdcard/cmd_out.txt 2>&1
```

Expected output should show all your channel configs, plugins enabled, and auth profiles.

---

## Phase 5: Battery and Background Survival

Android aggressively kills background processes. This phase is critical for an always-on gateway.

### 5.1 Phone Settings (manual)

- Settings > Apps > Termux > Battery > **Unrestricted**
- Settings > Apps > Termux:Boot > Battery > **Unrestricted**
- Settings > Apps > Termux:API > Battery > **Unrestricted**
- Settings > Battery > Adaptive Battery > **OFF**
- Developer Options > Stay awake (while charging) > **ON**
- Check for OEM battery optimizers (Samsung "Device Care", Xiaomi "Battery Saver", BLU "DuraSpeed") and disable or whitelist Termux

### 5.2 Doze Whitelist (via ADB)

```bash
adb -s $ADB_SERIAL shell dumpsys deviceidle whitelist +com.termux
adb -s $ADB_SERIAL shell dumpsys deviceidle whitelist +com.termux.api
adb -s $ADB_SERIAL shell dumpsys deviceidle whitelist +com.termux.boot
```

### 5.3 Wake Lock

Inside Termux:
```bash
termux-wake-lock
```

### 5.4 Power

Keep the phone plugged in with a slow charger (5V/1A) in a ventilated spot. Fast chargers generate excessive heat and degrade the battery faster for always-on use.

---

## Phase 6: Start the Gateway

### 6.1 Test Run

```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot gateway --port 18789 --verbose
```

Watch the log for:
- `[gateway] listening on ws://127.0.0.1:18789`
- `[whatsapp] [default] starting provider (+YOURNUMBER)`
- `WhatsApp Web connected`
- `[telegram] [default] starting provider (@YourBotName)`

Ctrl+C to stop the test.

### 6.2 Boot Script

Create `~/.termux/boot/start-moltbot.sh`:

```bash
#!/data/data/com.termux/files/usr/bin/bash
sleep 10
termux-wake-lock
export PATH="$HOME/.npm-global/bin:$PATH"
export NODE_OPTIONS="--max-old-space-size=1536"
nohup proot --link2symlink -b $PREFIX/tmp:/tmp moltbot gateway --port 18789 --force > ~/moltbot-gateway.log 2>&1 &
echo $! > ~/moltbot-gateway.pid
```

```bash
mkdir -p ~/.termux/boot
chmod +x ~/.termux/boot/start-moltbot.sh
```

**To create this file remotely via ADB**, encode with base64 on the host and decode on the phone. See [Lessons Learned](lessons-learned.md#creating-files-remotely-via-adb).

### 6.3 Watchdog

Create `~/moltbot-watchdog.sh`:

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

```bash
chmod +x ~/moltbot-watchdog.sh
```

### 6.4 Start Everything

```bash
~/.termux/boot/start-moltbot.sh
nohup ~/moltbot-watchdog.sh > /dev/null 2>&1 &
```

---

## Phase 7: Verification

Run these checks to confirm everything works:

### Process check
```bash
ps aux | grep -E "moltbot|watchdog" | grep -v grep
```
Should show both the gateway proot process and the watchdog.

### Port check
```bash
ss -tlnp | grep 18789
```

### Log check
```bash
tail -30 ~/moltbot-gateway.log
```

### Channel status
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot channels status --probe
```

### End-to-end test
1. **WhatsApp:** Send a message to yourself (if selfChatMode) or to the bot's number. Expect an AI response within 10-30 seconds.
2. **Telegram:** DM @YourBotName. If dmPolicy is `pairing`, follow the pairing prompt first.
3. **Lock the phone screen**, wait 10 minutes, send another message. Should still respond.
4. **Reboot the phone.** Termux:Boot should auto-start the gateway within ~20 seconds. Send a message. Should respond.

---

## Phase 8: Ongoing Maintenance

### Updating Moltbot

```bash
proot --link2symlink -b $PREFIX/tmp:/tmp npm update -g clawdbot
# Reapply the clipboard stub (see Phase 3.5)
# Restart the gateway
kill $(cat ~/moltbot-gateway.pid)
# Watchdog will auto-restart it within 60 seconds
```

### Log Rotation

Gateway logs grow indefinitely. Add a cron job or periodic cleanup:

```bash
# Truncate log if over 50MB
find ~/moltbot-gateway.log -size +50M -exec truncate -s 0 {} \;
```

### Media Cleanup

Moltbot caches media in `~/.clawdbot/media/`. Clean periodically:

```bash
find ~/.clawdbot/media/ -mtime +30 -delete
```

### Monitoring from Host Computer

```bash
# Check if gateway is responding
adb -s $ADB_SERIAL shell "curl -s http://127.0.0.1:18789/health"

# Tail the gateway log
adb -s $ADB_SERIAL shell "tail -f ~/moltbot-gateway.log"

# SSH in for full terminal access
ssh -p 8022 PHONE_IP
```

---

## Final Config Reference

A complete working configuration (`~/.clawdbot/clawdbot.json`):

```json5
{
  logging: {
    file: "/data/data/com.termux/files/usr/tmp/moltbot/moltbot.log",
    redactSensitive: "tools"
  },
  gateway: { mode: "local" },
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      selfChatMode: true,
      allowFrom: ["+YOURPHONENUMBER"],
      groupPolicy: "allowlist",
      mediaMaxMb: 50
    },
    telegram: {
      enabled: true,
      botToken: "YOUR_BOT_TOKEN",
      dmPolicy: "pairing",
      groupPolicy: "allowlist"
    }
  },
  plugins: {
    entries: {
      whatsapp: { enabled: true },
      telegram: { enabled: true }
    }
  },
  agents: {
    defaults: {
      compaction: { mode: "safeguard" },
      maxConcurrent: 4,
      subagents: { maxConcurrent: 8 }
    }
  }
}
```

---

## See Also

- [Lessons Learned](lessons-learned.md) — Every pitfall from the first setup and how to avoid them
- [Expanding Channels](expanding-channels.md) — Add Discord, Signal, Slack, Matrix, and more
- [Expanding Providers](expanding-providers.md) — Switch between OpenRouter, Anthropic, OpenAI, and local models
- [Implementation Guide](implementation-guide.md) — Original BLU G71L step-by-step with device-specific details
- [Handoff](handoff.md) — Session state and execution history
