# Lessons Learned: Android Gateway Setup

Everything that went wrong, why, and how we fixed it. Read this before setting up another Android device to avoid repeating these discoveries.

---

## The /tmp Problem

**Symptom:** `ENOENT: no such file or directory, mkdir '/tmp/clawdbot'`

**Root cause:** Android's root filesystem is read-only. There is no `/tmp` directory, and you cannot create one. Moltbot (and many Node.js tools) assume `/tmp` exists.

**Wrong fix:** `termux-chroot` — this provides a full chroot that maps Termux directories to standard Linux paths, but it **blocks access to `/sdcard/`**, which breaks output capture and file sharing between ADB and Termux.

**Right fix:** Use `proot` with a targeted bind mount:

```bash
pkg install -y proot
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot <command>
```

This maps Termux's writable temp directory to `/tmp` without breaking anything else.

**Also do:** Set the logging path in config so Moltbot doesn't try to create `/tmp/moltbot/`:

```bash
moltbot config set logging.file /data/data/com.termux/files/usr/tmp/moltbot/moltbot.log
```

**Convenience alias:**
```bash
echo 'alias mb="proot --link2symlink -b \$PREFIX/tmp:/tmp moltbot"' >> ~/.bashrc
```

---

## Bundled Plugins Are Disabled by Default

**Symptom:** `Error: Unsupported channel: whatsapp` when running `moltbot channels login`

**Root cause:** In `src/plugins/config-state.ts`, the `BUNDLED_ENABLED_BY_DEFAULT` set is **empty**. The `resolveEnableState()` function returns `{enabled: false, reason: "bundled (disabled by default)"}` for any bundled plugin not explicitly enabled in config.

This means WhatsApp, Telegram, and every other bundled channel plugin must be manually enabled:

```bash
moltbot config set plugins.entries.whatsapp.enabled true
moltbot config set plugins.entries.telegram.enabled true
```

**How to discover this:** Run `moltbot config list` and check the `plugins.entries` section. If your channel isn't listed with `enabled: true`, it won't load.

**Why it's confusing:** The channel docs describe config like `channels.telegram.enabled: true`, but that's the *channel* config. The *plugin* must also be enabled separately via `plugins.entries.<id>.enabled: true`.

---

## ADB File Permission Boundaries

**Symptom:** `bash: /sdcard/run.sh: Permission denied` when Termux tries to execute a script pushed via `adb push`

**Root cause:** Android's `/sdcard/` is a FUSE filesystem. Files created by ADB (`adb push`) are owned by the media/MTP UID, which differs from Termux's app UID (u0_a348). Termux can *read* these files but cannot *execute* them.

**Workaround options:**

1. **Type commands directly** via `adb shell input text` (what we used most)
2. **Create files from within Termux** — scripts written by Termux itself are executable
3. **Base64 encode/decode** — encode on host, type the decode command via `input text`:
   ```bash
   # On host:
   cat my-script.sh | base64
   # Copy the output string

   # Type into Termux via ADB:
   echo BASE64STRING | base64 -d > ~/my-script.sh && chmod +x ~/my-script.sh
   ```
4. **Use SSH** — once SSH is set up (Phase 2.4), you can `scp` files directly into Termux's home directory

---

## Shell Escaping Through Four Layers

**Symptom:** Variables get expanded or mangled, quotes disappear, `!` becomes `\!`

**Root cause:** When typing via ADB `input text`, commands pass through four shell layers:
1. macOS bash (host)
2. ADB shell
3. Android `input text` (UI layer)
4. Termux bash (phone)

Each layer interprets quotes, `$`, `!`, and other special characters.

**Specific pitfalls:**

| Character | Problem | Solution |
|-----------|---------|----------|
| Space | `input text` doesn't accept spaces | Use `%s` for every space |
| `$` | Expanded by ADB shell layer | Use `\$` or single-quote the outer ADB command |
| `!` | Bash history expansion in double quotes | Use single quotes for `echo '#!/...'` instead of `echo "#!/..."` |
| `"` inside JSON | Triple-escaped through layers | Use single quotes around JSON values, or use base64 |
| Arrays like `["+num"]` | Nightmare escaping through 4 layers | The working pattern: `"input text \"moltbot%sconfig%sset%skey%s'[\\\"value\\\"]'\""` |

**Best practice:** For anything complex, **use the base64 method**. It completely avoids all escaping issues:

```bash
# On host: encode the exact content you want
echo 'moltbot config set channels.whatsapp.allowFrom ["+256779006922"]' | base64
# bW9sdGJvdCBjb25maWcgc2V0IC4uLg==

# Type into Termux:
echo bW9sdGJvdCBjb25maWcgc2V0IC4uLg== | base64 -d | bash
```

**Even better:** Use SSH when available. SSH gives you a direct shell with no escaping layers.

---

## QR Code Display Issues

**Symptom:** The WhatsApp QR code is too large to fit on the phone's screen and cannot be scanned.

**Root cause:** QR codes are rendered as Unicode block characters. The phone's small terminal has fewer columns than a desktop terminal, making the QR code wrap and become unscannable.

**Solutions:**

1. **SSH from a wider terminal** — connect to the phone via SSH from your host computer and run the login command there. The wider terminal renders a smaller, scannable QR.
2. **Reduce terminal font size** — pinch-to-zoom in Termux to reduce font size before running the login command.
3. **Use `--verbose` flag** — `moltbot channels login --verbose` may output a pairing code as an alternative to QR scanning.

**Also:** Have your WhatsApp camera ready before running the command. The QR code refreshes every ~20 seconds and the session times out after a few minutes (408 timeout).

---

## Clipboard Native Binding Failure

**Symptom:** `Error: Cannot find module 'clipboard-android-arm64'` during Moltbot startup or various clipboard operations fail.

**Root cause:** The `@mariozechner/clipboard` npm package ships with prebuilt binaries for macOS, Linux, and Windows, but NOT for Android ARM64.

**Fix:** Replace the clipboard module with a no-op stub:

```bash
cat > ~/.npm-global/lib/node_modules/clawdbot/node_modules/@mariozechner/clipboard/index.js << 'EOF'
const n=()=>{};
module.exports={availableFormats:n,getText:n,setText:n,hasText:n,getImageBinary:n,getImageBase64:n,setImageBinary:n,setImageBase64:n,hasImage:n,getHtml:n,setHtml:n,hasHtml:n,getRtf:n,setRtf:n,hasRtf:n,clear:n,watch:n,callThreadsafeFunction:n};
EOF
```

**Impact:** Clipboard features (copy/paste from terminal) will not work, but the gateway doesn't need them.

**Maintenance:** This stub is overwritten by `npm update -g clawdbot`. Reapply after every update.

---

## Android Process Killing

**Symptom:** Gateway stops responding after the screen turns off, or dies randomly.

**Root cause:** Android's battery management (Doze mode, app standby, OEM-specific optimizers) aggressively kills background processes.

**Multi-layer defense (all are needed):**

1. **Doze whitelist** (via ADB):
   ```bash
   adb shell dumpsys deviceidle whitelist +com.termux
   adb shell dumpsys deviceidle whitelist +com.termux.api
   adb shell dumpsys deviceidle whitelist +com.termux.boot
   ```

2. **Battery settings** (on phone):
   - Termux, Termux:API, Termux:Boot all set to "Unrestricted" battery
   - Adaptive Battery OFF
   - OEM optimizers disabled

3. **Wake lock** (in Termux):
   ```bash
   termux-wake-lock
   ```

4. **Stay awake while charging** (Developer Options):
   ```bash
   adb shell settings put global stay_on_while_plugged_in 3
   ```

5. **Watchdog script** that checks every 60 seconds and restarts if needed

6. **Termux:Boot** to auto-start after device reboots

**Testing:** Lock the phone screen, wait 30 minutes, then send a message. If no response, a layer is missing.

---

## USB Transfer Reliability (Backup Phase)

**Symptom:** `adb pull` disconnects after ~20 GB of continuous transfer.

**Root cause:** Hardware/driver limitation on some Android devices (observed on BLU G71L consistently).

**Strategies:**

| Method | Best for | Max reliable size |
|--------|----------|-------------------|
| `adb pull` single dir | <15 GB directories | ~15 GB |
| Per-subdirectory loop | Large dirs with subdirs (Music/) | Unlimited (batched) |
| Per-file loop | Large flat dirs (WhatsApp Video/) | Unlimited (per-file) |
| `adb exec-out tar cf -` | Many small files (Camera/) | ~5 GB per stream |

**Recovery pattern when a pull disconnects:**
```bash
# 1. Wait for device to reconnect
adb wait-for-device

# 2. Diff file lists
adb shell 'ls "/sdcard/path/"' | tr -d '\r' | sort > /tmp/phone.txt
ls ~/backup/local/ | sort > /tmp/local.txt
comm -23 /tmp/phone.txt /tmp/local.txt > /tmp/missing.txt

# 3. Pull missing files
while IFS= read -r f; do
  adb pull "/sdcard/path/$f" ~/backup/local/
done < /tmp/missing.txt
```

---

## rm -rf on Large Directories

**Symptom:** `adb shell rm -rf /sdcard/WhatsApp/Media/WhatsApp Video/` causes the ADB connection to drop, and the directory is only partially deleted.

**Root cause:** Deleting 6000+ files in a single `rm -rf` overwhelms the FUSE filesystem or the USB connection.

**Fix:** Use `find` for incremental deletion:

```bash
adb shell 'find "/sdcard/path/to/large/dir" -type f -delete'
adb shell 'find "/sdcard/path/to/large/dir" -type d -empty -delete'
```

---

## Android sort Command Limitations

**Symptom:** `sort: invalid option -- 'h'`

**Root cause:** Android's toybox `sort` doesn't support `-h` (human-readable numeric sort).

**Fix:** Use `sort -rn` (reverse numeric) instead of `sort -rh`. The output will be in bytes/KB rather than human-readable, but it works.

---

## OpenRouter 402 "Not Enough Credits" Error

**Symptom:** `402 This request requires more credits, or fewer max_tokens. You requested up to 32000 tokens, but can only afford 15280.`

**Root cause:** OpenRouter pre-authorizes the full `max_tokens` value from your credit balance before generating a response. Even "free" models on OpenRouter charge a small amount per token, and the pre-authorization can exceed your available credits if `max_tokens` is high.

**Fix:** Set `maxTokens` to a lower value (4096 is plenty for chat) on all models in `clawdbot.json`:

```bash
node -e '
  const fs = require("fs");
  const p = require("path").join(process.env.HOME, ".clawdbot/clawdbot.json");
  const c = JSON.parse(fs.readFileSync(p, "utf8"));
  for (const [k, v] of Object.entries(c.agents.defaults.models || {})) {
    v.maxTokens = 4096;
  }
  fs.writeFileSync(p, JSON.stringify(c, null, 2));
'
pkill -f "moltbot gateway"  # watchdog restarts it
```

**Raising later:** When you add credits, increase `maxTokens` to 8192 or higher for longer responses. See [Expanding Providers](expanding-providers.md#controlling-max-output-tokens-credit-budgeting) for details.

---

## Telegram setMyCommands Crash Loop

**Symptom:** Gateway starts, WhatsApp connects, then crashes ~15 seconds later. Watchdog restarts it, creating a crash loop. WhatsApp messages get no response because the gateway is almost never running.

**Root cause:** Telegram's `setMyCommands` API call fails with a network error. This triggers an unhandled promise rejection in Node.js that crashes the entire gateway process — taking WhatsApp down with it.

**Fix:** Disable Telegram temporarily to stabilize WhatsApp:

```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set channels.telegram.enabled false
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set plugins.entries.telegram.enabled false
pkill -f "moltbot gateway"  # watchdog restarts it
```

Re-enable once the Telegram API connectivity issue is resolved.

---

## Summary: The Setup Checklist

Before deploying to a new Android device, verify:

- [ ] System clock is correct (`adb shell date`)
- [ ] Sufficient free storage (4+ GB)
- [ ] Termux installed from F-Droid (NOT Play Store)
- [ ] `proot` installed (`pkg install proot`)
- [ ] Clipboard stub applied
- [ ] `plugins.entries.<channel>.enabled true` for each channel
- [ ] `logging.file` set to Termux-compatible path
- [ ] All moltbot commands use `proot --link2symlink -b $PREFIX/tmp:/tmp` wrapper
- [ ] Doze whitelist set for all Termux packages
- [ ] Battery set to Unrestricted for all Termux packages
- [ ] Wake lock active
- [ ] Boot script in `~/.termux/boot/`
- [ ] Watchdog running
- [ ] Phone plugged in with slow charger
- [ ] `maxTokens` set to 4096 (or appropriate value for your credit balance)
- [ ] Test each channel independently — if one crashes the gateway, disable it
