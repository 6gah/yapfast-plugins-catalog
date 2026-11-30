# Exit Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Plays a sound on this computer when you leave a voice call: one of its own five or a file you add, picked at random or in turn, with a different sound or silence for the servers and channels you choose. Yapfast already plays one leaving sound, which Settings > Sounds can swap for a file of yours, so this adds only the choice between several, the per-server and per-channel rules and the channel-switch sound. Only you hear it: unlike the original, which plays a soundboard sound into the call as you go, the people in the call hear nothing, because Yapfast doesn't let plugins use the soundboard. A port of Equicord's ExitSounds.

**Port of** [ExitSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/exitSounds) (Equicord, by prism, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Volume | slider, default 70 |
| When several sounds are on | Pick one at random / Take turns, in order (default: Pick one at random) |
| Play it even when you leave deafened | Switch, off by default. The original stays quiet while you're deafened. |
| Also when you switch to another channel | Switch, off by default |
| Also when you leave a DM or group call | Switch, on by default |

## Permissions

- `voice.read`: sees your calls
- `audio.play`: plays sounds and speech
- `files.open`: reads files you pick for it
- `servers.read`: reads server details
- `storage`: keeps its own data

## What differs from the original

- Yapfast already plays a leaving sound when you leave a call (the "Someone leaves the call" sound in Settings > Sounds, which can be one of its six sound sets or a file of your own, with its own volume), so this port isn't a single-leaving-sound picker. It adds only what Yapfast lacks: several sounds picked at random or in turn, a different sound or silence per server and per voice channel, a sound when you switch channel, and DM calls on or off. Yapfast's sound is one slot shared with other people leaving the call, so to hear only this port's sound on your own exit, turn "Someone leaves the call" off in Settings > Sounds (Adjust each sound), which also silences it for others leaving.
- Only you hear it. The original plays a Discord soundboard sound into the call as you disconnect, so the people still there hear it; Yapfast has no plugin call that plays a soundboard sound into a call (its soundboard isn't open to plugins), so this plays a sound on your own speakers as you leave, and nobody in the call hears anything.
- The sounds are the plugin's own five or files you add (WAV, Ogg or MP3 up to 512 KB and 10 seconds, what Yapfast plays for a plugin), not soundboard sounds picked by server and ID, and there's no Set as exit sound row on soundboard sounds.
- Added: several sounds at random or in turn, a sound or silence per server and per voice channel (picked from your servers and the calls you've been in), a volume, DM calls on or off, and a sound when you switch channels if you want one.
- Like the original it stays quiet when you leave deafened, unless you turn that off.
- It plays as Yapfast notices the call ended, over Yapfast's own leaving sound (Custom Sounds or Yapfast's settings can quiet that one).

## Notes

- The sounds are synthesised by make_sounds.py in this folder.
