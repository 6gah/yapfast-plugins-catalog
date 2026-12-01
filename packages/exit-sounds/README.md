# Exit Sounds

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Plays a soundboard sound when you disconnect from voice, named by its server and sound ID as in the original, and stays quiet while you are deafened. Heads up: the original plays it into the call so everyone there hears it, which needs a Yapfast call that doesn't exist yet, so the soundboard sound stays silent until it does. Files of your own, several sounds, and per server and channel rules are added on top and play on this computer. A port of Equicord's ExitSounds.

**Port of** [ExitSounds](https://github.com/Equicord/Equicord/tree/main/src/equicordplugins/exitSounds) (Equicord, by prism, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| Server | server. Select the server containing the sound. (The original needs it to send the sound into the call; here the sound plays from its ID alone.) |
| Sound ID | string. Enter the ID of the sound you want to play. |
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
- `voice.control`: changes your microphone, speakers, their volumes and noise suppression, and can join or leave calls for you

## What differs from the original

- needs-host-API: voice.soundboard_play { sound_id, source_guild_id } (play a soundboard sound into the call you are in), and a pre-leave hook so it can be sent before the call closes. The original patches Discord's disconnect() to send the soundboard sound named by Server and Sound ID into the call as you leave, so everyone there hears it. Yapfast has no such call and tells a plugin about the call only after it ended, so the soundboard sound is asked for by that name and the plugin says once that it can't; nothing is made up in its place. Discord's CDN is closed to plugins (a plugin reaches Discord only through Yapfast's own calls), so the sound can't be downloaded and played on this computer either.
- The original's Server and Sound ID settings and its Preview button (which plays the sound from Discord's CDN) are here as settings; Preview can't play for the same reason. There is no Set as global exit sound row on soundboard sounds, because a plugin can't add a row to the soundboard's menu.
- Added, and working today: files of your own (WAV, Ogg or MP3 up to 512 KB and 10 seconds, what Yapfast plays for a plugin), several sounds at random or in turn, a sound or silence per server and per voice channel (picked from your servers and the calls you've been in), a volume for them, DM calls on or off, and a sound when you switch channels if you want one. They play on your own speakers only.
- Like the original it stays quiet when you leave deafened, unless you turn that off.
- It plays as Yapfast notices the call ended, over Yapfast's own leaving sound (Yapfast's Settings > Sounds can quiet that one).
