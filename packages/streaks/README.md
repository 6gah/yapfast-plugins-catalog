# Streaks

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Counts how many days in a row you and someone in a DM have both written, and shows it after their name in chat. A port of Equicord's Streaks, kept on this computer.

**Port of** [Streaks](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/streaks) (Equicord, by Moowi, thororen, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Show On Self | Switch, off by default. Show the streak on your own messages in DMs |
| Show Outside DMs | Switch, on by default. Show streaks on messages outside DMs |
| Streak Colors | Switch, on by default. Default (1+ days), Bronze (7+), Silver (14+), Gold (30+), Platinum (45+), Diamond (60+) and Elite (100+), each its own colour. Grey until you both wrote today. |
| On Every Message | Switch, on by default. Off, only on their latest message in a DM. |
| Smallest Streak Shown | integer, default 1. In days. |
| Day Starts At | integer, default 0. Hours from UTC where your day starts and ends: a day counts from midnight in this zone. |

## Commands

- `/streak`: Say how long your streak is in this conversation

## Permissions

- `messages.read`: reads your messages
- `servers.read`: reads server details
- `storage`: keeps its own data

## What differs from the original

- The original keeps streaks on Equicord’s server, which both people sign in to with Discord, so each side sees the same streak. This port needs no account and no server: it counts the days from the messages it can see (it reads the last 100 when you open a DM and watches new ones), so it only knows days it saw, and the other person needs nothing.
- The badge is text after the name (🔥 and the count, its tooltip “N day streak”), in the nearest of Yapfast’s tones to each tier’s colour; the colours can’t be set, and there is no badge in the DM list, which Yapfast draws without plugin badges.
- A group chat counts as a streak when you and anyone else write on the same days.
- A day is a day in UTC plus the hours you set, because a plugin is not told your time zone.
- Added: the smallest streak shown, and whether it shows on every message or only their latest.
