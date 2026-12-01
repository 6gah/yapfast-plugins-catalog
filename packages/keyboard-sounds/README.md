# Keyboard Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Adds OperaGX or osu! sound effects when typing on your keyboard. Heads up: when it starts it downloads its click sounds from GitHub (raw.githubusercontent.com, Equicord's Equibored repository), as the original does. A port of Equicord's KeyboardSounds.

**Port of** [KeyboardSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/keyboardSounds) (Equicord, by HypedDomi, Etorix, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 100. Volume of the keyboard sounds. |
| Sound Pack | OperaGX / osu! (default: OperaGX). Sound pack to use. |
| Delete Sound | Switch, on by default. A different sound when you delete |
| Quiet On Send | Switch, on by default. Stay quiet when the box is emptied by sending |

## Permissions

- `drafts.read`: reads what you type before you send it, and the drafts you left
- `audio.play`: plays sounds and speech
- `network`: uses network
- hosts: `raw.githubusercontent.com`

## What differs from the original

- A plugin is told what the message box holds after you type, not which key you pressed, and a burst of fast keys is one report. So there is one click per report (an added letter) or one Backspace sound (a shorter text), not one per key: no separate sound for Caps Lock, Enter or the arrow keys (the osu! pack's), and none for Space on its own.
- Nothing is played for text you leave in the box without typing. Quiet On Send (on by default) keeps the box being emptied by a send from sounding like a delete.
- Added: Delete Sound, which turns the Backspace sound off so a delete uses the typing click.

## Notes

- Downloads its sounds from raw.githubusercontent.com (Equicord's Equibored repository) when it starts, as the original does; the network permission is for that host only. The OperaGX and osu! recordings are not bundled.
- This reads what you type in the message box (the drafts permission) to know when to click; it keeps none of it.
