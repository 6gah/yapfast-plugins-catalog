# Show Badges In Chat

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Shows who someone is in a server beside their name in chat: OWNER, ADMIN, MOD and BOT, and their top role, as small badges. A port of Equicord's and BetterDiscord's ShowBadgesInChat.

**Port of** [ShowBadgesInChat](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/showBadgesInChat) (Equicord, by Inbestigator, KrystalSkull, GPL-3.0-or-later); [ShowBadgesInChat](https://betterdiscord.app/plugin/ShowBadgesInChat) (BetterDiscord, see the original). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Show staff badges | Switch, on by default. Shows OWNER, ADMIN and MOD badges in chat. |
| Show bot badges | Switch, on by default. Shows BOT badges in chat. |
| Show top role | Switch, off by default. Shows their highest role in chat. |
| First message only | Switch, on by default. Only on the first of someone's messages in a row. |

## Permissions

- `people.read`: reads people's profiles
- `servers.read`: reads server details

## What differs from the original

- No badge pictures: the original's whole look is Discord's profile badge pictures after the name, and here they are text badges. Yapfast has no read of Discord's profile badges (Nitro, HypeSquad, early supporter) or the Equicord and Vencord donor and contributor badges, so it shows server badges (OWNER, ADMIN, MOD, BOT and the top role) as text badges after the name, at most three, in a fixed order rather than the original's drag-to-reorder row.
- It knows a member once the member list has shown them, since the list's questions carry their roles, ownership and permissions.
