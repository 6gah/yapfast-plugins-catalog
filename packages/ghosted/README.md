# Ghosted

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

A ghost button at the foot of the server rail counts the direct messages you haven't answered, and opens a list of them. A DM is a ghost while its last message is theirs: your reply clears it. Leave out bots and chosen people, only count recent conversations, and unghost a DM from its menu. A port of Equicord's Ghosted.

**Port of** [Ghosted](https://github.com/Equicord/Equicord/tree/8d63e9694b2ef5195806b3f8b2e03135a4b4ea2c/src/equicordplugins/ghosted) (Equicord, by vei, sadan, justjxke, iamme, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| What counts as a ghost | heading. A direct message or group chat whose last message is someone else's. Your reply, or Unghost in its menu, clears it until they write again. Yapfast sees messages only while it runs, so a ghost is found when its message arrives. |
| Ignore bots | Switch, on by default. DMs whose last message is from a bot never count. |
| Exclude group DMs | Switch, off by default. Group chats never count as ghosts, only one to one DMs. |
| Never ghost these people | person. Their messages never count, in a DM or in a group chat. |
| Only count recent messages | No limit / 1 hour / 1 day / 1 week / 1 month (default: No limit). A message older than this no longer counts as a ghost. |
| The button | heading |
| Show indicator | Switch, on by default. The ghost button on the rail. Off takes it away; it also goes away by itself when nobody is waiting. |
| Button icon | Hidden eye / Speech bubble / Smile / Bell / Bot (default: Hidden eye) |
| Count on the button | Switch, on by default. A badge with how many DMs are waiting. |
| Dot for questions | Switch, on by default. The button's dot lights while a waiting message has a question mark, as the original's orange ghost does. |
| Name them in the tooltip | Switch, on by default. Up to five names; more are counted. |

## Permissions

- `messages.read`: reads your messages
- `servers.read`: reads server details
- `storage`: keeps its own data
- `ui.modify`: can change Yapfast's interface

## What differs from the original

- Equicord puts the ghost at the top of the server list; Yapfast draws a plugin's rail button at the rail's foot. The button goes away when nobody is waiting, as the original's ghost does, and the Show indicator switch takes it away for good.
- Equicord also draws a small ghost beside each unanswered DM in the sidebar, orange when the message asks something. Yapfast has no mark for a sidebar DM row (needs-host-API: ui.mark_place place=dm), so the waiting DMs are listed in the dialog the button opens (name, avatar, how long ago, Open and Clear per DM, Clear all), and a question lights the button's dot instead of the DM's ghost; Show ghost icons next to DMs is not there.
- A ghost is found when its message arrives while Yapfast is running (message_create) and kept in the plugin's storage across restarts; the original reads whatever messages Discord's client has loaded. A DM nobody wrote in since Yapfast started is not counted until it gets a new message.
- Exclude group DMs is there: a group chat's message is not counted when it is on. Never ghost these people is a picker of people by name and picture instead of a list of channel ids you copy by hand (it also keeps their group-chat messages from counting).
- The list's dates read as "3 hours ago" instead of mm/dd/yy; the dialog is Yapfast's own list rows and buttons, not Discord's modal. Added: Unghost in a DM's and a group chat's menu, a choice of button icon (Equicord has none: the ghost glyph is not among Yapfast's icons, so the default is the hidden eye), a count badge switch, a dot switch and a names-in-the-tooltip switch. At most 200 ghosts are kept (storage), the oldest drop first.
- Timer cost: while a time limit is set and ghosts exist, one local check a minute that calls nothing on Discord.
