# Custom Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

A soft sound pack in place of Yapfast's own sounds: new messages, mentions, joining and leaving calls, muting, deafening, streams and viewers, each synthesised for this pack. /sounds plays any of them. A port of Equicord's CustomSounds and BetterDiscord's NotificationSounds.

**Port of** [CustomSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/customSounds) (Equicord, by ScattrdBlade, TheKodeToad, GPL-3.0-or-later); [NotificationSounds](https://betterdiscord.app/plugin/NotificationSounds) (BetterDiscord, by DevilBro, see the original). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 100. Volume of the sounds Preview and /sounds play. |

## Commands

- `/sounds sound`: Play one of the pack's sounds

## Permissions

- `sounds.replace`: replaces Yapfast's sounds with its own
- `audio.play`: plays sounds and speech

## What differs from the original

- A fixed pack: Yapfast's sounds.replace maps sound events to the package's own assets in the manifest, so you can't pick your own files or change the mapping in settings. Fork the folder and swap the WAVs to make your own pack.
- Twelve of Yapfast's sound events: message, mention, join, leave, mute, unmute, deafen, undeafen, stream start and stop, viewer join and leave.
- Not here, because the pack is fixed in the manifest and Yapfast offers no way to change a plugin's sounds while it runs: the original's Soundpack choice, the switch, Sound Source, Custom File and Volume of each sound, Import, Export, Reset All and Search, and NotificationSounds' own volume per sound and its muting while Do Not Disturb, streaming or invisible.
- The settings page lists the pack's twelve sounds under the names the original gives Discord's, each with Preview, as the original's list of sounds does.
- Volume defaults to 100 like NotificationSounds' global volume.

## Notes

- The sounds are synthesised by make_sounds.py in this folder.
