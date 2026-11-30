# Split View

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Opens a channel, thread or DM beside the open one, with its own messages and composer: from its menu, with Ctrl+click or a middle click on its row, or from a message notification. Ctrl+clicking the open room moves it to the split and the conversation goes back to the room before it. The split stays beside other rooms and comes back on the next start. A port of the Split view in Yapfast's own pull request #344 (not a Vencord plugin).

**Port of** [Split view (Yapfast pull request #344)](https://github.com/yapfast/yapfast/pull/344) (Yapfast, by 6gah, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Split view | Switch, on by default. A channel, thread or DM opens beside the open one with its own messages and composer. Off, the plugin does nothing and a split goes away. Not offered for voice channels, forums, locked channels, message requests or Matrix rooms. |
| Ctrl+click and middle click to open | Switch, on by default. Ctrl+click or a middle click on a channel or DM in the sidebar opens it in the split. Off, those clicks open the room as a plain click does. |
| Reopen the split on start | Switch, on by default. If Yapfast closes with a split open, it comes back on the next start. Turning this off also forgets the kept room. |
| Notification button | Switch, off by default. Adds an Open in split view button to a message's notification by replacing Yapfast's own with the plugin's (no avatar). Skipped in Do Not Disturb. Linux only. |

## Keybinds

- Swap the split's sides (Settings → Keybinds)
- Open the split in full view (Settings → Keybinds)
- Close the split view (Settings → Keybinds)

## Permissions

- `storage`: keeps its own data
- `servers.read`: reads server details
- `channels.decorate`: uses channels.decorate
- `keybinds`: offers actions you can bind to keys; it never sees your keys
- `startup.open`: uses startup.open
- `notifications`: shows notifications
- `notifications.intercept`: sees your notifications about messages and can change them, keep them back or show them through Do Not Disturb

## What differs from the original

- A plugin, not part of Yapfast: the pane is Yapfast's own room-beside panel (ui.open_beside), so it has history, replies, files, mentions and emoji, and it stays beside other channels, servers, DMs, friends and a call. Voice channels, forums, locked channels, message requests and Matrix rooms are refused by Yapfast (the menu row still shows for a voice channel and says so in a toast).
- The Split view switch is on by default here (the pull request's is off): installing and enabling the plugin is the opt-in. Turn it off and a split goes away, the menu rows hide and Ctrl+click opens a room as a plain click.
- Ctrl+click and middle click take the click in place of the room opening (row_clicks is fixed in the manifest); with 'Ctrl+click and middle click to open' off, the plugin opens the room plainly for them, so those clicks act as a plain click rather than as Yapfast's own Ctrl+click.
- The pane's header (room name, more, open in full view, close) is Yapfast's own room-beside header, which a plugin cannot add buttons to. Its Open in full view and Close buttons are used as they are, so the plugin draws only Swap sides beside the composer's own buttons; Open in full view, Close split view and Swap sides are also keybinds to bind in Settings > Keybinds. needs-host-API: a button slot in the beside pane's header.
- Swap sides uses the 'refresh' icon: the pull request's lucide arrows-left-right is not in the plugin icon list. needs-host-API: icon 'arrows-left-right' in ui::ICONS.
- The notification button replaces Yapfast's own notification with the plugin's (titled 'Split View', no avatar) because notification_pre_show cannot add a button; so it is OFF by default here (on in the pull request). It is skipped for the open room, the split's room, Do Not Disturb, held-back notifications and Matrix. The button is drawn on Linux only, as the original. needs-host-API: buttons on notification_pre_show's answer.
- Not ported: Ctrl+Tab moving typing between the two sides (no call moves focus; needs-host-API: focus_beside) and the unread dot by the pane's name when someone writes in the split while you type on the other side (needs-host-API: beside focus state + a mark on the pane header). The 'Unread dot' switch is left out, as it would do nothing.
- Open in split view is not on a 1:1 DM's menu (the pull request offers it there): the manifest menu rows are channel, thread and group DM only. needs-host-API: dm menu target. Ctrl+click or middle click still opens a 1:1 DM beside.
- Not ported: Ctrl+W closing the split only while one shows (a plugin keybind is global, bound by the person in Settings > Keybinds, so it is a Close split view keybind with no default keys) and the pane's own width, kept by Yapfast; double click on its edge going back to half is Yapfast's.
- Reopen on start uses the startup.open capability: the kept room is opened once, in the first minute after start, when a conversation is open; it is kept by the plugin in its own storage (split_room), not layout.json. The 'move the open room to the split' click calls discord.open_room for the room before it and then ui.open_beside; the two calls run one after the other on the same click.

## Notes

- The Split view of Yapfast's own pull request #344 is owner work, so this port follows that pull request's wording: 'Open in split view', Swap sides, and the settings Split view, Ctrl+click and middle click to open, Reopen the split on start, Notification button.
