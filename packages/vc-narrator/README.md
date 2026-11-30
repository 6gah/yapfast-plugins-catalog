# VC Narrator

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Says out loud, in your system's voice, who joins and leaves your voice call and who mutes, deafens, starts streaming or turns their camera on, with every line's words yours to change. A port of Vencord's VcNarrator.

**Port of** [VcNarrator](https://github.com/Vendicated/Vencord/tree/main/src/plugins/vcNarrator) (Vencord, by Ven, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Voice | string. One of your system's voices by name (spd-say -L, say -v '?', or Windows' voices). Empty is the default. |
| Volume | slider, default 100. Narrator Volume |
| Rate | slider, default 100. Narrator Speed, in percent of the voice's normal speed. |
| Say Own Name | Switch, off by default. Say own name |
| Latin Only | Switch, off by default. Strip non latin characters from names before saying them |
| Join Message | string, default {user} joined. Join Message |
| Leave Message | string, default {user} left. Leave Message |
| Move Message | string, default {user} moved to {channel}. Move Message: when you switch to another channel. |
| Mute Message | string, default {user} muted. Mute Message |
| Unmute Message | string, default {user} unmuted. Unmute Message |
| Deafen Message | string, default {user} deafened. Deafen Message |
| Undeafen Message | string, default {user} undeafened. Undeafen Message |
| Your join message | string, default You joined {channel}. When you join a call. |
| Stream message | string, default {user} started streaming |
| Camera message | string |
| Narrate what you do yourself | Switch, off by default. Your own mutes, deafens, streams and cameras too. |
| Name for someone Yapfast can't name | string, default Someone |
| Most lines at once | integer, default 3. When many people join together, say how many instead. |

## Commands

- `/narrator-test`: Say a test line in the narrator's voice

## Permissions

- `voice.read`: sees your calls
- `audio.speak`: plays sounds and speech
- `people.read`: reads people's profiles

## What differs from the original

- The voice is your system's (spd-say, say, SAPI), chosen by name, with its speed and volume.
- Added: lines for streaming and cameras, a name for someone Yapfast can't name, and a count when many change at once.
- Voice is typed by name, not picked from Language and Voice lists: Yapfast doesn't tell plugins which voices the system has.
- Rate goes from 50 to 200 percent of the voice's speed, as far as Yapfast's speech goes, where the original's goes from a tenth to ten times.
- The placeholders are written {user} and {channel}, where the original writes {{USER}} and {{CHANNEL}}.
- Mutes, unmutes, deafens and undeafens are said for everyone in the call, not only for you as in the original.
- Move Message is said when you switch channels; someone else leaving your call for another channel reads as leaving, since Yapfast tells plugins only about the call you're in.
- As in the original, your own lines say your name only with Say Own Name on.
