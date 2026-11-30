# GIF Provider Switcher

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

A GIFs tab in the emoji and sticker picker that searches Tenor or Giphy, with trending GIFs when the search is empty, and puts the GIF's link in your message or sends it. It needs your own free API key for the provider you choose. Heads up: what you search for is sent to Tenor or Giphy, with your key. A port of Vencord's GifProviderSwitcher.

**Port of** [GifProviderSwitcher](https://github.com/Vendicated/Vencord/tree/main/src/plugins/gifProviderSwitcher) (Vencord, by Lunascape, Ven, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Provider | Tenor / Giphy / Klipy (default: Tenor). The provider to use. You can also change this directly in the GIF picker |
| Several providers | Switch, off by default. Search Tenor and Giphy together and show both their GIFs, as Equicord's Providers select with both picked. Each needs its key below. |
| Tenor API key | string. Free from the Google Cloud console (Tenor API v2). |
| Giphy API key | string. Free from developers.giphy.com. |
| When you pick a GIF | Add to my message / Send it at once (default: Add to my message) |
| GIFs shown | integer, default 12 |
| Content rating | G / PG / PG-13 / R (default: PG-13). Giphy's rating, and Tenor's closest filter. |

## Permissions

- `network`: uses network
- `images.web`: shows pictures from the sites it lists
- `messages.send`: can send messages as you
- `storage`: keeps its own data
- `servers.read`: reads server details
- hosts: `api.giphy.com`, `media.giphy.com`, `i.giphy.com`, `media0.giphy.com`, `media1.giphy.com`, `media2.giphy.com`, `media3.giphy.com`, `media4.giphy.com`, `tenor.googleapis.com`, `media.tenor.com`, `c.tenor.com`

## What differs from the original

- A plugin can't change the provider behind Yapfast's own GIF picker, so this is a GIFs tab of the picker of its own.
- It needs your own API key for Tenor (v2) or Giphy, entered in settings; the original uses its own access.
- Picking a GIF puts its link in your message, or sends it, as you choose; the original sends it at once.
- Previews are small pictures from the provider's hosts, which the manifest lists.
- Discord's picker searches as you type; this tab searches on Enter or its search button, beside the field and Vencord's Provider select. Klipy (Discord's own provider) is in the select: picked, the tab points to Yapfast's own GIF tab, as Vencord leaves Discord's picker alone. Several providers (Equicord's multi-select) is a switch that searches Tenor and Giphy together.

## Notes

- Your searches and your key go to the provider you choose.
