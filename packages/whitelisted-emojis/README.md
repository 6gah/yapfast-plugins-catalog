# Whitelisted Emojis

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Adds the ability to disable all message emojis except for a whitelisted set: custom emoji picked from your servers' (one by one or a whole server at once) and Unicode emoji picked from a set or typed in. Hidden custom emoji can leave their :name: behind. Right-click a reaction or a server to add or remove its emoji; export and import the list. A port of Equicord's WhitelistedEmojis.

**Port of** [WhitelistedEmojis](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/whitelistedEmojis) (Equicord, by creations, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Default Emojis | Switch, on by default. Hide default Unicode emojis from messages unless whitelisted. |
| Server Emojis | Switch, on by default. Hide custom server emojis from messages unless whitelisted. |
| Disable Toasts | Switch, off by default. Don't show toasts when adding or removing emojis. |
| Allow a custom emoji by its name | Switch, off by default. A whitelisted emoji's name lets same-named emoji from other servers show too, as the original matches by name. |
| A hidden custom emoji leaves | Nothing / Its :name: (default: Nothing) |
| Leave your own messages alone | Switch, off by default |
| Show Toasts | Switch, on by default. Kept for older versions: moved once into Disable Toasts. |

## Permissions

- `messages.read`: reads your messages
- `storage`: keeps its own data
- `servers.read`: reads server details
- `files.save`: saves files where you choose
- `files.open`: reads files you pick for it

## What differs from the original

- It hides emoji in messages' text, as its description says. The original's code filters the composer's emoji autocomplete instead; Yapfast's autocomplete, emoji picker and reactions are its own and a plugin can't filter them.
- Added: the page can also add from your servers' custom emoji (one by one or a whole server at once) and from a set of common Unicode emoji or any you type or paste.
- Each whitelisted emoji is a row (picture, name, a small red Remove) in a grid of three, its Unicode ones showing the emoji as their name; the original's centred tiles (name over a 32 px emoji over Remove) in a 300 px scrolling box, and its groups folding shut on a click of their header, have no match.
- The menu rows are on a reaction's right-click (Add to or Remove from Whitelist, one row for both as Yapfast can't show the right one for the emoji) and a server's (Add All Guild Emojis, Remove All Guild Emojis); the expression picker's own menu has no plugin rows in Yapfast.
- Custom emoji match by id; the original matches by name, which is a switch here (Allow a custom emoji by its name).
- Added: a hidden custom emoji can leave its :name:, your own messages can be left alone, and Unicode and custom emoji are switched apart. Skin tones count as their emoji.
- Import reads a JSON file through Yapfast's open dialog and replaces the list, as the original does; the export is in the original's shape so either reads the other's.
