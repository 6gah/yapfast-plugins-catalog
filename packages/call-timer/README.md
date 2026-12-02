# Call Timer

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Shows how long everyone else in your voice call has been there, since you saw them join, over your account. Yapfast's own voice panel already shows how long you have been in the call. A port of Vencord's and Equicord's CallTimer and BetterDiscord's CallTimeCounter and AllCallTimeCounter.

**Port of** [CallTimer](https://github.com/Vendicated/Vencord/tree/main/src/plugins/callTimer) (Vencord, by Ven, GPL-3.0-or-later); [CallTimer](https://github.com/Equicord/Equicord/tree/main/src/plugins/callTimer) (Equicord, by Ven, MaxHerbold, D3SOX, GPL-3.0-or-later); [CallTimeCounter](https://betterdiscord.app/plugin/CallTimeCounter) (BetterDiscord, by QWERT, KingGamingYT, GPL-3.0-or-later); [AllCallTimeCounter](https://github.com/Max-Herbold/AllCallTimersDiscordPlugin) (BetterDiscord, by Max, nicola02nb, Witwitchy, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Format | 30:23:00:42 / 30d 23h 0m 42s (default: 30:23:00:42). How a time is written. |
| Show seconds | Switch, off by default. Off (as the original) writes the time to the minute and redraws it every few seconds. |
| Always show the time | Switch, off by default. Off shows a clock beside each name and the time when you point at it. |

## Permissions

- `voice.read`: sees your calls
- `people.read`: reads people's profiles

## What differs from the original

- Yapfast already shows your own time in the call: the voice dock has a live clock beside the call's status, from connecting until you leave (0:42, 12:05, 1:02:03; crates/yapfast-iced/src/call/dock.rs), so this port doesn't draw your time, and drops Show your time in the call, Say "Time elapsed", Also track yourself and the switch for the people's times. It adds only what Yapfast lacks: a time for everyone else in the call, in your format (Format and Show seconds now apply to these).
- The times are rows in the strip over your account (the account panel), where the original adds its line under the channel name in Discord's connection panel; Yapfast has no slot on that panel's own text. They show only while you are in a call with someone.
- A person's time is drawn in Yapfast's own muted text, not Discord's monospace code font.
- Per-person times (Equicord's call timers for all users) are rows of the other people in YOUR call, each with its name and the time at the row's end (or a clock with the time on hover). Yapfast has no slot on the sidebar's voice user list, so people in other voice channels of your servers aren't timed, and a person who was already in the call is counted from when you joined, as the original counts from when it first sees them.
- Watch Large Guilds and the original's passive-update bookkeeping have nothing to act on: Yapfast only sees the call you are in, and it sends the whole call each time it changes. They aren't offered.
- Show Role Color has nothing to read: a call's people carry no role colour for a plugin, so names are drawn in Yapfast's own ink. It isn't offered. needs-host-API: voice person role colour.
- The people are listed again over your account because Yapfast's sidebar voice rows take no plugin drawing on this host, so the times can't hang on the sidebar's own rows as Equicord's do (needs-host-API: ui.mark_row on the sidebar voice rows). The times are therefore always shown by default, since a grey clock alone adds nothing at a glance.
- Show Without Hover off draws a clock icon with the time as its tooltip beside each name, as Equicord's tooltip icon does.
- At most 20 people are listed, then "and N more" (Yapfast takes 64 rows and cells for the strip, three for each person; 24 was refused whole, so a call of 22 or more others showed nothing).
- Added: the format select has a third choice (Equicord's colon-only 30:23:00:42), the people list uses Yapfast's own list rows with the friends' avatars.
- Format has the original's two forms (30:23:00:42 and 30d 23h 0m 42s); an earlier version of this port had a third '30d 23:00:42' form of its own, dropped for parity (a saved 'compact' still reads as 30:23:00:42). Show seconds and Always show the time default off like Equicord's.
