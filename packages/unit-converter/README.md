# Unit Converter

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Converts the lengths, weights, temperatures, volumes and speeds a message mentions between metric and imperial: from a message's menu, with /convert, or as a line under every message that has any. A port of Equicord's UnitConverter.

**Port of** [UnitConverter](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/unitConverter) (Equicord, by sadan, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| My units | Imperial / Metric / Both ways (default: Imperial). The units you use and want things converted to. Both ways converts metric and imperial into each other. |
| Show the conversions under messages that have units | Switch, off by default |
| Decimal places | integer, default 2 |
| Lengths | Switch, on by default. mm, cm, m, km, in, ft, yd, mi |
| Weights | Switch, on by default. g, kg, oz, lb |
| Temperatures | Switch, on by default. °C, °F, K |
| Volumes | Switch, on by default. ml, l, and US fl oz, cups, pints, gallons |
| Speeds | Switch, on by default. km/h, m/s, mph |
| Kinds to convert (old) | string, default length, weight, temperature, volume, speed |

## Commands

- `/convert text`: Convert the units in some text

## Permissions

- `messages.read`: reads your messages
- `servers.read`: reads server details
- `storage`: keeps its own data

## What differs from the original

- Convert Units is a row in the message's menu (the original's is a hover-bar button); the conversion shows under the message in muted italics with a Dismiss, as "10 km = 6.21 mi" pairs rather than the message rewritten, and without the original's icon. /convert and an optional line under every message with units are added.
- Lengths, weights, temperatures, volumes (US) and speeds are covered; the original's own list may differ.
- A number followed by a short unit spelling counts as that unit, so "3 in the morning" reads as 3 inches; each kind has its own switch to turn it off (the line of kinds an earlier version kept is moved onto them once).
- The original's My units (convert into imperial, its default, or into metric) is here with Both ways as well. The settings are grouped under Converting and Kinds to convert.
