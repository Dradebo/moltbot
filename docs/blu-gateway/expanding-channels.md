# Expanding Channels

How to add messaging channels to your Android Moltbot gateway beyond the initial WhatsApp + Telegram setup.

---

## How Channels Work

Each channel is a **bundled plugin** in Moltbot's `extensions/` directory. To add a channel:

1. **Enable the plugin** — `moltbot config set plugins.entries.<channel-id>.enabled true`
2. **Configure the channel** — set credentials, policies, and options under `channels.<channel-id>`
3. **Restart the gateway** — kill the process; the watchdog auto-restarts it

The general pattern for every channel:
```bash
# Enable the plugin
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set plugins.entries.CHANNEL.enabled true

# Configure it
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set channels.CHANNEL.KEY VALUE

# Restart gateway
kill $(cat ~/moltbot-gateway.pid)
# Watchdog restarts it within 60 seconds
```

---

## Available Channels

### WhatsApp (already configured)

**Plugin ID:** `whatsapp`
**Protocol:** Baileys (WhatsApp Web linked device)
**Docs:** [WhatsApp Channel](../channels/whatsapp.md)

Typical config:
```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      selfChatMode: true,
      allowFrom: ["+YOURNUMBER"],
      groupPolicy: "allowlist",
      mediaMaxMb: 50
    }
  },
  plugins: { entries: { whatsapp: { enabled: true } } }
}
```

**Android notes:**
- QR login requires `proot --link2symlink -b $PREFIX/tmp:/tmp moltbot channels login --verbose`
- Linked device sessions can expire; re-scan QR if the gateway logs show reconnection failures
- selfChatMode is ideal for a personal gateway (message yourself to talk to the bot)

---

### Telegram

**Plugin ID:** `telegram`
**Protocol:** Telegram Bot API
**Docs:** [Telegram Channel](../channels/telegram.md)

```bash
# Create a bot via @BotFather on Telegram, copy the token
moltbot config set plugins.entries.telegram.enabled true
moltbot config set channels.telegram.enabled true
moltbot config set channels.telegram.botToken "BOT_TOKEN_FROM_BOTFATHER"
moltbot config set channels.telegram.dmPolicy pairing
```

**Config options:**
```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "7763049736:AAE...",
      dmPolicy: "pairing",      // or "allowlist", "open"
      groupPolicy: "allowlist",
      streamMode: "partial",     // "partial" for streaming responses
      allowFrom: ["123456789"]   // Telegram user IDs (for allowlist mode)
    }
  }
}
```

**Android notes:**
- No special setup needed beyond config
- Telegram bots work purely over HTTPS; no linked-device QR scanning

---

### Discord

**Plugin ID:** `discord`
**Protocol:** Discord Bot (discord.js)
**Docs:** [Discord Channel](../channels/discord.md)

```bash
moltbot config set plugins.entries.discord.enabled true
moltbot config set channels.discord.enabled true
moltbot config set channels.discord.botToken "YOUR_DISCORD_BOT_TOKEN"
```

**Setup steps:**
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a New Application
3. Go to Bot section, create a bot, copy the token
4. Under OAuth2 > URL Generator, select `bot` scope with `Send Messages`, `Read Message History`, `Add Reactions` permissions
5. Use the generated URL to invite the bot to your server

**Config options:**
```json5
{
  channels: {
    discord: {
      enabled: true,
      botToken: "YOUR_TOKEN",       // raw token only, no prefix
      dmPolicy: "pairing",
      guilds: {
        "GUILD_ID": {
          channels: ["CHANNEL_ID"], // restrict to specific channels
          mentionOnly: true         // only respond when @mentioned
        }
      }
    }
  }
}
```

**Android notes:**
- Discord.js has native dependencies (sodium) that may fail on ARM64 Android
- If install fails: `npm install -g clawdbot --ignore-optional` and Discord may work with the JS fallback
- Store the **raw token** only in config (no `DISCORD_BOT_TOKEN=` prefix)

---

### Signal

**Plugin ID:** `signal`
**Protocol:** Signal CLI (linked device)
**Docs:** [Signal Channel](../channels/signal.md)

```bash
moltbot config set plugins.entries.signal.enabled true
moltbot config set channels.signal.enabled true
moltbot config set channels.signal.number "+YOURNUMBER"
```

**Setup steps:**
1. Install `signal-cli` in Termux: `pkg install signal-cli` (or build from source)
2. Link as a secondary device: `signal-cli link -n "Moltbot Gateway"`
3. Scan the QR code from your primary Signal app

**Android notes:**
- Signal CLI is Java-based; requires `pkg install openjdk-17`
- Java on Termux uses significant RAM; may be tight on 4GB devices
- Consider whether the RAM overhead is worth it alongside WhatsApp + Telegram

---

### Slack

**Plugin ID:** `slack`
**Protocol:** Slack Bot (Socket Mode)
**Docs:** [Slack Channel](../channels/slack.md)

```bash
moltbot config set plugins.entries.slack.enabled true
moltbot config set channels.slack.enabled true
moltbot config set channels.slack.botToken "xoxb-YOUR-BOT-TOKEN"
moltbot config set channels.slack.appToken "xapp-YOUR-APP-TOKEN"
```

**Setup steps:**
1. Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps)
2. Enable Socket Mode
3. Add Bot Token Scopes: `chat:write`, `app_mentions:read`, `channels:history`, `im:history`, `im:write`
4. Install to your workspace
5. Copy the Bot Token (`xoxb-...`) and App-Level Token (`xapp-...`)

**Android notes:**
- Slack uses WebSocket (Socket Mode); works well on Android
- No special Termux considerations

---

### Matrix

**Plugin ID:** `matrix`
**Protocol:** Matrix client-server API
**Docs:** [Matrix Channel](../channels/matrix.md)

```bash
moltbot config set plugins.entries.matrix.enabled true
moltbot config set channels.matrix.enabled true
moltbot config set channels.matrix.homeserverUrl "https://matrix.org"
moltbot config set channels.matrix.userId "@yourbot:matrix.org"
moltbot config set channels.matrix.accessToken "YOUR_ACCESS_TOKEN"
```

**Setup steps:**
1. Create a Matrix account for the bot (or use an existing one)
2. Get an access token (via Element > Settings > Help & About > Access Token, or via the login API)
3. Invite the bot to rooms you want it active in

---

### Microsoft Teams

**Plugin ID:** `msteams`
**Protocol:** Microsoft Bot Framework
**Docs:** [MS Teams Channel](../channels/msteams.md)

```bash
moltbot config set plugins.entries.msteams.enabled true
```

**Android notes:**
- Teams requires Azure Bot registration and a public HTTPS endpoint
- An Android phone behind WiFi NAT will need a tunnel (e.g., Cloudflare Tunnel, ngrok, or Tailscale Funnel) to receive Teams webhooks
- This is the most complex channel to add on Android

---

### Other Channels

Moltbot also supports these channels (see `docs/channels/` for each):

| Channel | Plugin ID | Protocol | Android Feasibility |
|---------|-----------|----------|-------------------|
| iMessage | `imessage` | BlueBubbles | Needs macOS (not for Android) |
| BlueBubbles | `bluebubbles` | BlueBubbles API | Needs macOS server |
| Google Chat | `googlechat` | Google Workspace | Needs service account |
| Twitch | `twitch` | IRC/EventSub | Works on Android |
| LINE | `line` | LINE Messaging API | Works on Android |
| Nostr | `nostr` | Nostr protocol | Works on Android |
| Zalo | `zalo` | Zalo OA API | Works on Android |
| Mattermost | `mattermost` | Mattermost Bot | Works on Android |
| Nextcloud Talk | `nextcloud-talk` | Nextcloud API | Works on Android |

---

## Adding Multiple Instances of the Same Channel

Some channels support multiple instances (e.g., multiple WhatsApp numbers or multiple Telegram bots). Check the channel docs for multi-instance configuration.

For WhatsApp, each linked device needs a separate login session.

---

## Channel Policy Quick Reference

| Policy | Behavior |
|--------|----------|
| `open` | Anyone can message the bot |
| `allowlist` | Only numbers/IDs in `allowFrom` can message |
| `pairing` | Users must pair first (bot sends a confirmation) |

For a personal gateway, `allowlist` or `pairing` is recommended.

---

## Troubleshooting Channel Issues

### "Unsupported channel: X"
The plugin is not enabled. Run:
```bash
moltbot config set plugins.entries.X.enabled true
```

### Channel shows "starting provider" but never connects
Check the gateway log for errors:
```bash
tail -50 ~/moltbot-gateway.log | grep -i "error\|fail\|reject"
```

### WhatsApp disconnects frequently
- Check if the linked device session was revoked (open WhatsApp > Linked Devices on your primary phone)
- Re-scan QR: `proot --link2symlink -b $PREFIX/tmp:/tmp moltbot channels login --verbose`

### Telegram bot doesn't respond
- Verify the bot token is correct: `curl https://api.telegram.org/botYOUR_TOKEN/getMe`
- Check if `channels.telegram.enabled` AND `plugins.entries.telegram.enabled` are both `true`
- If using `dmPolicy: pairing`, the user must pair first by sending any message and following the prompt
