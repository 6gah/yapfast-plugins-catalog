# Normalize Message Links

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Takes ptb. and canary. out of Discord message links you send, so they open for everyone. A port of Equicord's NormalizeMessageLinks.

**Port of** [NormalizeMessageLinks](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/normalizeMessageLinks) (Equicord, by bb010g, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Fix edits too | Switch, on by default |
| Also turn discordapp.com links into discord.com | Switch, off by default |

## Permissions

- `messages.intercept`: can change what you send

## What differs from the original

- The original changes the link that Copy Message Link puts on the clipboard. Yapfast builds that link itself, so this port fixes message links you type or paste into a message instead: any discord.com/channels link on the ptb. or canary. host is sent on discord.com.
- Added: edits, and an optional switch for discordapp.com links.
