# Animalese

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Every message that arrives in the conversation you have open is babbled out in tiny voiced blips, one for each letter, like a game's villagers talking. Choose the voice pitch, the speed, the volume and how long a message may be. Heads up: it plays a sound for every message, which gets noisy in a busy channel. A port of Equicord's Animalese.

**Port of** [Animalese](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/animalese) (Equicord, by Mocha, ryanamay, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 50. Volume of the animalese sound |
| Speed | slider, default 1. Speed of the animalese sound. 1 is the usual pace; higher talks faster. |
| Pitch | slider, default 1. Pitch multiplier. Lower is deeper, higher is squeakier. |
| Message Length Limit | integer, default 50. Maximum length of message to process. Longer messages are skipped, or cut with Cut Long Messages; nothing plays longer than ten seconds. |
| Process Own Messages | Switch, on by default. Enable to yap your own messages too |
| Sound Quality | High / Medium / Low / Lowest (default: High). Quality of sound to use |
| Cut Long Messages | Switch, off by default. Babble the start of a long message instead of skipping it |
| Process Bots | Switch, off by default. Babble bots' messages too |

## Permissions

- `messages.read`: reads your messages
- `servers.read`: reads server details
- `audio.play`: plays sounds and speech

## What differs from the original

- The nine blips are synthesised for this port by make_sounds.py, not taken from the game the original imitates; letters share blips, so it is a babble rather than a spelling.
- A repeating timer can't be faster than a second, so the babble is made into one sound inside the plugin, each blip bent to your pitch and laid at your speed, and played in one call.
- Nothing plays longer than ten seconds, which is the most Yapfast plays from a plugin.
- Sound Quality keeps every sample of the babble (High), or every second, third or fourth at a lower rate (Medium, Low, Lowest), where the original picks smaller recordings. It plays for messages arriving in the conversation you have open, skipping bots and messages over the length you set, as the original does.
- Added: switches to babble bots, and to babble the start of a long message instead of skipping it. Links are left out of the babble instead of silencing the whole message.
