# Auto DND While Playing

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Switches your status (Do Not Disturb by default) while a game runs and puts it back when the game closes. Pick the status, what comes back and after how long, and which games count, by allow or block list. A port of Vencord's and Equicord's AutoDNDWhilePlaying and BetterDiscord's AutoDNDOnGame and GameZen.

**Port of** [AutoDNDWhilePlaying](https://github.com/Vendicated/Vencord/tree/main/src/plugins/autoDndWhilePlaying.discordDesktop) (Vencord, by thororen, GPL-3.0-or-later); [AutoDNDWhilePlaying](https://github.com/Equicord/Equicord/tree/main/src/plugins/autoDndWhilePlaying.discordDesktop) (Equicord, by thororen, GPL-3.0-or-later); [AutoDNDOnGame](https://github.com/xenoncolt/AutoDNDOnGame) (BetterDiscord, by Xenon Colt, GPL-3.0-or-later); [GameZen](https://github.com/TheoEwzZer/GameZen) (BetterDiscord, by Theo EwzZer, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Status to set while playing | Online / Idle / Do Not Disturb / Invisible (default: Do Not Disturb). What your status becomes while a game that counts is running. |
| Wait before switching, in seconds | integer, default 0. A game has to run this long first, so a launcher that opens and closes doesn't flip your status. 0 switches at once. |
| Leave Invisible alone | Switch, on by default. If you are Invisible when a game starts, your status isn't changed. |
| Status after the game | The one I had before / Online / Idle / Do Not Disturb / Invisible (default: The one I had before). Previous puts back the status you had before the game. |
| Wait before switching back, in seconds | integer, default 10. How long after the last game closes your status stays as it is, so a game that restarts doesn't flip it twice. 0 switches back at once. |
| Keep a status I changed myself | Switch, on by default. If you picked another status while the game ran, it isn't put back over yours. |
| Put the status back after a restart | Switch, on by default. If Yapfast was closed while a game had switched your status, put it back when it starts and no game is running. |
| Which games count | Every game / Every game except the ones on the list / Only the games on the list (default: Every game). The list is on the plugin's page, under this setting. |
| Say when it changes your status | Switch, on by default. A line at the top when a game switches your status and when it goes back. |

## Permissions

- `activity.read`: sees which game you're playing as you start and stop it, even when you hide it
- `presence.write`: changes your status
- `storage`: keeps its own data

## What differs from the original

- Reading your status uses account.me, which Yapfast documents only as 'the account signed in'; its status field is what Yapfast last knew. If it can't be read, the plugin takes it as Online (the original's own fallback), and with Keep a status I changed myself on, a change you made while the game ran is spotted only when that field is current.
- needs-host-API: a documented own-status read (a status field named in the account.me docs, or an own_status_change event): without a change event the plugin can't notice you changing your status during a game until the game ends, where it compares; the original (Vencord) forgets the saved status the moment you change it.
- needs-host-API: game details in game_start (state, details, application id): GameZen's League of Legends rule (only 'In Game', not the lobby) needs the game's state, which the event doesn't carry, and BetterDiscord's list is by application id; here the list is by game name.
- Games are listed by name, as GameZen's list is, because game_start carries only a name. Instead of typing every name, the plugin's page lists the games Yapfast has seen you play with a switch each (BetterDiscord's Games List), and lets you add one by name. Whether the list means 'only these' or 'all but these' is the new Which games count setting (BetterDiscord switches games off, GameZen ignores listed ones, Vencord has no list).
- Games are the ones Yapfast sees, with its own detection and Discord's, and game_start comes whether or not the game is shared on your profile. The originals look at Discord's presence, so a hidden game didn't count in BetterDiscord's.
- BetterDiscord's Back to Online Delay and GameZen's three-second wait are two settings, Wait before switching and Wait before switching back (the original had no wait before switching, GameZen a fixed three seconds). BetterDiscord's Set Online on Startup became Put the status back after a restart: it puts back the status this plugin replaced, rather than forcing Online.
- BetterDiscord's limit of five automatic changes in ten minutes isn't here; the waits stop the flicker, and the plugin changes your status twice per game session at most. Vencord's Invisible rule is the setting Leave Invisible alone, on by default.
- Added: the status to put back (the one before, or Online, Idle, Do Not Disturb, Invisible), Keep a status I changed myself, the toast switch (BetterDiscord's Show Notification) with Yapfast's own toast, and a settings page with the game list. The plugin sleeps with no game running and polls nothing; a restart while a game had switched the status is picked up after 20 seconds.
