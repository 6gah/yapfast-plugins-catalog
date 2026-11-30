# Steam Workshop Embed

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Draws a card under a message for each Steam Workshop item it links to: the item's name, picture, description, game, creators, size, dates and rating. It reads each item's public Steam page (steamcommunity.com), once for each item in half an hour, and the pictures come from Steam's picture host. A port of BetterDiscord's Steam Workshop Embed.

**Port of** [Steam Workshop Embed](https://github.com/doggybootsy/BDPlugins/tree/71d18a13c4c99d32db754445f3a36ed68b52c39f/SteamWorkshopEmbedder) (BetterDiscord, by doggybootsy, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Most items under one message | integer, default 10. The original stops at ten embeds on a message. |
| Under your own messages too | Switch, on by default |
| Also steam:// links | Switch, on by default. A link written as <steam://url/CommunityFilePage/123>. |
| Hide Discord's own preview of the link | Switch, off by default. Discord unfurls some of these links itself, so the item can show twice. This hides every link preview of a message that has a card, for you alone. |
| Show the item's picture | Switch, on by default |
| Show its description | Switch, on by default |
| Characters of the description | integer, default 280 |
| Name its game | Switch, on by default |
| Name its creators | Switch, on by default |
| Show its file size | Switch, on by default |
| Show when it was posted and updated | Switch, on by default |
| Show its rating | Switch, on by default |
| Show how many subscribers it has | Switch, off by default |
| An Open on Steam's site button | Switch, on by default. Opens the item's page in your browser, after Yapfast asks. |
| An Open in Steam button | Switch, off by default. Hands the item to the Steam app through its steam:// address, after Yapfast asks. |
| Keep an item's page for (minutes) | integer, default 30. Each item costs one request to Steam, then none until this has passed. The original keeps it 30 minutes. |

## Permissions

- `messages.read`: reads your messages
- `messages.filter`: can hide messages from you
- `network`: uses network
- `images.web`: shows pictures from the sites it lists
- `open.app`: opens other apps
- hosts: `steamcommunity.com`, `images.steamusercontent.com`

## What differs from the original

- The original asks its author's web service (doggybootsy.com) for an embed of each item and pushes it into the message's embeds, and its one setting is that service's address. Here the item's own public page on steamcommunity.com is read instead, so no third party hears which items you look at; the address setting is not kept, since Yapfast only talks to the hosts the manifest names (steamcommunity.com, and images.steamusercontent.com for the pictures, which you confirm when you install).
- A plugin can't add to a message's own embeds in Yapfast, so the item is drawn as Yapfast's embed card under the message, for you alone. It appears a moment after the message, once the page has been read, and not at all for an item Steam doesn't answer for.
- Like the original, a link in code, a link in <angle brackets> (the author's own no-preview mark) and the same item twice are skipped, and at most ten items show under a message (Most items, up to ten). The original's steam://url/CommunityFilePage/<id> support never matched anything in its code (it checks a path the address doesn't have); here a <steam://...> link does show a card, and Also steam:// links turns that off.
- Added: the www.steamcommunity.com spelling and /filedetails without the trailing slash are accepted, and the card's contents (game, creators, description, picture, size, dates, rating, subscribers) and its Open on Steam's site / Open in Steam buttons are each a setting.
- Added: Hide Discord's own preview of the link (off by default, like the original, which shows both). It hides every link preview of a message that has a card, since a plugin can't hide just one.
- Each item's page is read once and kept for 30 minutes (Keep an item's page for), as the original keeps its answer; a page Steam refuses is not asked again for a minute. At most six pages are being fetched at a time. The page is about 100 to 200 KB, read on your screen when its message is shown.
- The card's picture is Steam's own preview picture at 512 px; a picture from any other host than images.steamusercontent.com is not drawn.

## Notes

- Each workshop item shown in a message you read is requested from steamcommunity.com once per half hour, which tells Steam you looked at the item.
