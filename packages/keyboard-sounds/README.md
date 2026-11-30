# Keyboard Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Plays a small key click as you type in the message box, with a few sounds to choose from and a different one for deleting. A port of Equicord's KeyboardSounds.

**Port of** [KeyboardSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/keyboardSounds) (Equicord, by HypedDomi, Etorix, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 100. Volume of the keyboard sounds. |
| Sound Pack | Soft click / Sharp click / Deep thock (default: Soft click). Sound pack to use. |
| Delete Sound | Switch, on by default. A different sound when you delete |
| Quiet On Send | Switch, on by default. Stay quiet when the box is emptied by sending |

## Permissions

- `drafts.read`: reads what you type before you send it, and the drafts you left
- `audio.play`: plays sounds and speech

## What differs from the original

- The original has the OperaGX and osu! sound packs. Those are other people’s recordings, so this port carries three small clicks made for it, which are tiny synthesized sounds, not those packs.
- A plugin is told what the message box holds after you type, not which key you pressed, and a burst of fast keys is one report, so there is one click per report (an added letter) or one delete sound (a shorter text), not one per key. There is no sound for Enter or Space on their own.
- Nothing is played for text you leave in the box without typing.

## Notes

- This reads what you type in the message box (the drafts permission) to know when to click; it keeps none of it.
