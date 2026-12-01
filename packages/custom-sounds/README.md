# Custom Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Replaces Discord's sounds with ones you pick, each with its own volume. Like the original, nothing changes until you choose a sound: no sound is replaced out of the box. A port of Equicord's CustomSounds and BetterDiscord's NotificationSounds.

**Port of** [CustomSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/customSounds) (Equicord, by ScattrdBlade, TheKodeToad, GPL-3.0-or-later); [NotificationSounds](https://betterdiscord.app/plugin/NotificationSounds) (BetterDiscord, by DevilBro, see the original). Re-implemented from the original's behaviour; no code of it is used.

## Permissions


## What differs from the original

- Yapfast lets a plugin replace a sound only through its manifest, fixed when the plugin is installed. Choosing a sound while the app runs (Discord's alternate sounds or a file of your own, and a volume for each) needs a runtime call to replace or clear one sound, which Yapfast doesn't have yet. Until it does the plugin replaces nothing, which is what the original does before you choose a sound.
- Not here for the same reason: the Soundpack choice, the switch, Sound Source, Custom File and Volume of each sound, Import, Export, Reset All and Search, and NotificationSounds' own volume per sound and its muting while Do Not Disturb, streaming or invisible.
- Yapfast's Settings > Sounds already lets you pick a file for the sounds it plays itself.
