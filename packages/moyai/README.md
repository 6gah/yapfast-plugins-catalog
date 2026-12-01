# Moyai

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Plays a deep boom when a 🗿 is sent in the conversation you're looking at, or reacted with it, with its volume, a pause between booms if you want one, and whether it plays while Yapfast is in the background. A port of Equicord's Moyai.

**Port of** [Moyai](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/moyai) (Equicord, by Megu, Nuckyz, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 50. Volume of the boom |
| Trigger when unfocused | Switch, on by default. Boom even when the window is unfocused |
| Ignore bots | Switch, on by default. Messages and reactions from bots make no boom |
| Ignore blocked | Switch, on by default. Ignore blocked users |
| Messages | Switch, on by default. Boom when a message has a moyai |
| Reactions | Switch, on by default. Boom when someone reacts with a moyai |
| Own messages | Switch, on by default. Boom for your own messages and reactions too |
| Current channel only | Switch, on by default. Only in the conversation on screen |
| Cooldown | integer, default 0. Seconds between sounds. 0 plays every one, as the original does. |

## Commands

- `/moyai`: Play the moyai sound

## Permissions

- `messages.read`: reads your messages
- `servers.read`: reads server details
- `audio.play`: plays sounds and speech
- `people.read`: reads people's profiles

## What differs from the original

- The sound is a new one made for this plugin, not the original's recording.
- Not here: the original also plays it when a moyai voice effect is used, which Yapfast doesn't tell plugins about.
- Added: a pause between sounds (off by default), switches for messages, reactions, your own and bots, and a /moyai command that plays the sound.
- The original's switch for playing while the window isn't focused is here, on by default as there. Its quality choice isn't: there is one sound.
- Its Volume is a 0 to 100 slider instead of 0 to 1.
- Ignore Blocked looks at who sent the message, and for a reaction at who reacted (the original looks at the message's author, which a reaction event doesn't name here).
- Volume defaults to 50 like the original's 0.5.
