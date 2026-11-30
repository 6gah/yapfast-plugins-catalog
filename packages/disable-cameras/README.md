# Disable Cameras

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

Keeps your own camera off in calls: turns it off whenever it comes on, or only when you join a call. Yapfast's own Voice & Video settings can start a call with the microphone on but have nothing for the camera. It can also hide other people's cameras, which is off to start with. A port of Equicord's DisableCameras.

**Port of** [DisableCameras](https://github.com/Equicord/Equicord/tree/8d63e9694b2ef5195806b3f8b2e03135a4b4ea2c/src/equicordplugins/disableCameras) (Equicord, by Joona, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Settings

| Setting | |
| --- | --- |
| When to turn the camera off | Always, the whole call / Only when joining a call (default: Always, the whole call). Always keeps it off for the whole call. Only when joining lets you turn it on yourself afterwards. |
| Seconds after joining | number, default 10. A camera that comes on this soon after you join a call is turned off, such as a video call's own camera. |
| Hide other people's cameras too | Switch, off by default. Other people's cameras stop showing in your calls, as if they had them off. Off shows them as usual. |

## Permissions

- `voice.read`: sees your calls
- `voice.control`: changes your microphone, speakers, their volumes and noise suppression, and can join or leave calls for you

## What differs from the original

- The original patches Discord's voice state so the camera flag is always false. Yapfast has no flag to patch, so the port watches the call (voice_state) and turns your camera off with voice.set_camera whenever it comes on. The camera can flicker on for a moment before the host turns it off.
- Built in already (checked: Settings > Voice & Video in crates/yapfast-iced/src/settings/voice.rs, docs/voice.md, the call dock): the page can turn the microphone on when you join a call (line 470) and has a camera test, but nothing for the camera in a call, so this port adds that part only.
- Added: a mode. Always keeps the camera off for the whole call, as the original does; Only when joining turns it off only within a number of seconds after you join (a video call's own camera), so you can turn it on afterwards.
- The original also hides other people's cameras: it rewrites the raw self_video field of every voice state Discord sends (its patch matches self_video||!1 in Discord's voice-state handling, not a setting for your own camera), so the client treats everyone's camera as off. 'Hide other people's cameras too' does that with voice.hide_video and is off to start with.
- When it switches your camera off it says so once per call (a toast), so a camera that goes off a second after Turn on camera does not look broken. Started in the middle of a call, Only when joining does not treat that moment as a join, so a camera already on is left alone.
- Uses voice.set_camera (voice.control), which turns the camera off in the call you are in. It costs one request each time a state shows the camera on, at most one a second, and nothing otherwise.
