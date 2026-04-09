# BLU G71L Gateway — Context Flow

How this task flows across sessions. Read this before starting work.

---

## Task Nature

This is a **physical device provisioning task**, not a codebase change. All work happens via ADB commands from the Mac to the phone, and later via SSH/Termux on the phone itself. No Moltbot source code is modified.

## User Profile

- The user (Sean) is hands-on and prefers to be consulted at decision points rather than having the agent act autonomously on destructive operations.
- When the phone disconnects or something fails, the user re-connects and says "check again" — don't troubleshoot extensively, just re-verify.
- The user manages multiple devices on this Mac (BLU A059, BLU G71L, Genymotion emulator). Always target the G71L explicitly with `-s 2010308022804741`.
- Disk space on the Mac is tight. Check `df -h /System/Volumes/Data` before any large pull and alert if <5 GB free.
- The user may need to free space between pull rounds — wait for their confirmation before continuing.

## Decision Points Encountered

These decisions were already made and should be carried forward:

1. **Anaconda EXE in Documents:** Skip (re-downloadable, 997 MB saved).
2. **Sleep-data backup approach:** Batch pull in groups of 500 files (chosen over skip or WiFi-later).
3. **WhatsApp cloud backup (1.3):** Deferred — not done yet. Optional before Phase 2.
4. **Documentation format:** Three documents (implementation guide, handoff, context flow) — not a public platform doc.

## Interaction Patterns

### Confirming before destructive operations

Always confirm with the user before:
- Deleting files on the phone (Phase 2 cleanup)
- Uninstalling apps
- Any operation that can't be undone

The backup verification table in the handoff is the source of truth for what's safe to delete.

### Handling USB disconnects

This device's USB connection drops during long transfers (~20 GB continuous). This is a hardware/driver limitation, not a bug. The pattern is:
1. Start a pull (background or foreground)
2. It disconnects after 15-25 minutes of continuous transfer
3. Device reconnects automatically (transport_id increments)
4. Diff what was pulled vs what's needed, pull the remainder

Don't treat disconnects as failures — they're expected. Build recovery into the workflow.

### Background tasks

Long-running pulls were run as background tasks. Multiple background task notifications may arrive after the task is already handled. Check the handoff state before acting on stale notifications.

### Phase transitions

Each phase has a clear prerequisite:
- Phase 2 requires Phase 1 backups verified
- Phase 3 requires Phase 2 cleanup (enough storage for Termux)
- Phase 5 requires Phase 4 (Node.js installed)
- Phase 7 requires Phase 5+6 (channels configured, battery optimized)
- Phase 8 is verification of all prior phases

Don't skip phases. Don't start cleanup before confirming backups.

## Token Budget Guidance

- **Phase 2 (cleanup):** Low token cost. Mostly ADB shell commands. Should complete in one session.
- **Phase 3-4 (Termux + Node):** Medium cost. Package installs may need troubleshooting. May require user action on the phone (F-Droid install, granting permissions).
- **Phase 5 (channels):** Medium cost. WhatsApp QR scan requires user's primary phone. Telegram needs a BotFather token.
- **Phase 6 (battery):** Low cost from agent side. Mostly phone Settings UI actions by the user + a few ADB commands.
- **Phase 7 (persistent service):** Low-medium cost. Creating scripts, testing boot behavior.
- **Phase 8 (verification):** Low cost. Running status checks and sending test messages.

Phases 2 through 4 can likely fit in a single session. Phases 5-8 depend on user actions (QR scanning, phone settings) and may span sessions.
