---
name: muse-wechat-ilink
description: Connect Muse itself to WeChat over Tencent's official iLink protocol, with QR login, owner binding, hook driver, proactive pushes and watchdog. Use when the user asks to connect Muse to WeChat, receive Muse reminders on WeChat, or fix a WeChat bridge that stopped replying or pushing.
---

# Muse WeChat iLink

Connect **Muse itself** to WeChat, so you can talk to Muse in WeChat with its memory, goals and reminders intact. Not a separate bot that imitates Muse. It speaks Tencent's official iLink protocol, logs in by QR code scan, and runs in Muse hook mode with long polling about every 5 seconds.

The bridge code lives upstream at https://github.com/gfydfhcf/wechat-ilink-muse-bridge (MIT). This skill teaches the agent to clone it, deploy it following its `AGENTS.md`, and apply production lessons verified in a real deployment on 2026-11-26 to 2026-11-28. The full skill repository, with deployment checklist and troubleshooting guide, is https://github.com/samirlindskog538-web/muse-wechat-ilink-skill

## When to Use This Skill

- The user asks to connect Muse itself to WeChat so they can talk to Muse in WeChat.
- The user asks to receive Muse reminders, alerts or proactive pushes on WeChat.
- An existing WeChat bridge stops receiving, stops replying or stops pushing, and the user asks you to fix it.

## What This Skill Does

1. **QR login**: Generates a login QR code, waits for the user to scan it in WeChat, and saves the session.
2. **Owner binding**: Opens one 10-minute binding window. The first account to message the bot becomes its owner, and only allowlisted senders can wake it afterwards.
3. **Hook driver**: Wires the long-polling watch script as a Muse hook that runs about every 5 seconds, claims each batch atomically, merges burst messages into one composed reply, and sends with an idempotency key so nothing is delivered twice.
4. **Proactive pushes**: Sends reminders and alerts to the owner on WeChat through the cached context token, with a watchdog that reports only the first heartbeat expiry and the recovery.
5. **Failure diagnosis**: Covers the production failures that actually happened, including a cached context token expiring after about 4.5 hours and a watch script waking dozens of workers for one unclaimed batch.

## How to Use

### Basic Usage

```
Help me connect WeChat to you with the muse-wechat-ilink skill.
```

The agent clones the upstream bridge, runs `ilink.py preflight`, shows you a QR code to scan, then asks you to send the bot any WeChat message within 10 minutes to bind yourself as owner.

### Advanced Usage

```
My WeChat bridge stopped pushing reminders. Diagnose it and fix it.
```

Check `send_audit.jsonl` for recent send results first, then run `ilink.py health`. Do not judge the send path by the watchdog alone, because the watchdog only checks the poll heartbeat. When proactive sends fail with `prepare failed` and the cached token is about 4.5 hours old, ask the owner to send any WeChat message, which refreshes the token on the next poll. No re-scan is needed.

## Example

**User**: "Help me connect WeChat to you."

**Agent**: Clones the bridge, runs the preflight check, generates a QR code and shows it to the user. After the scan, it opens a 10-minute binding window and asks the user to send the bot a first WeChat message.

**User**: Sends "hello" to the bot in WeChat.

**Output**: The bot replies in WeChat, the owner is bound, and the hook driver starts. A test proactive push confirms reminders can reach the user on WeChat.

## Tips

- Never start the hook or the daemon before binding completes. A running driver would consume the binding message as an ordinary turned-away sender.
- Keep `session.json` private. It is a login credential. Never commit it, never send it anywhere.
- Never approve a new sender from inside WeChat. Unknown senders go to `unknown_senders.json` for the owner to approve in the main chat only.
- The bot only receives messages sent to the bot. It cannot read the user's main-account chats, contacts or Moments.
- Treat `TOKEN_STALE` as transient and retry later. Treat `TOKEN_EXPIRED` as a re-scan signal.

## Common Use Cases

- Talking to Muse from WeChat instead of opening the Muse app.
- Getting Muse reminders, OKX alerts and daily nudges pushed to WeChat.
- Fixing a bridge that receives messages but no longer pushes, or that replies twice to one batch.
- Adding a second WeChat account of the same person to the owner allowlist.

## References

- `references/deployment-checklist.md` - step-by-step deployment checklist.
- `references/troubleshooting.md` - production failure diagnosis, in check order.
- `references/hook-definition.json` - hook definition template (placeholders must be replaced).
- `references/watchdog.md` - watchdog cron template.
- `scripts/check-bridge.sh` - read-only health check: `health`, heartbeat age, recent send results with recipient ids redacted.
