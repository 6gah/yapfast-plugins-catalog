# Spotify Share Commands

> **Early development:** this ported plugin is very early, wasnt fully quality checked, and its looks and settings will be overhauled.

/track shares a link to the song your linked Spotify is playing, /album and /artist share its album or artist, each with an optional message in front. A port of Vencord's SpotifyShareCommands.

**Port of** [SpotifyShareCommands](https://github.com/Vendicated/Vencord/tree/main/src/plugins/spotifyShareCommands) (Vencord, by katlyn, GPL-3.0-or-later). Re-implemented from the original's behaviour; no code of it is used.

## Commands

- `/track message?`: Share your current Spotify track in chat
- `/album message?`: Share your current Spotify album in chat
- `/artist message?`: Share your current Spotify artist in chat

## Permissions

- `spotify.control`: sees and controls what your Spotify plays
- `messages.send`: can send messages as you

## What differs from the original

- /album and /artist share a Spotify search link for the album or artist's name: Yapfast's Spotify answer carries the track's ID but not the album's or artist's.
- The message option is a plain text option, as in the original.
- The original answers a failure ("You're not listening to any music.") as an ephemeral Clyde message in the chat, "Only you can see this"; Yapfast has no slot for one, so it is a notice banner above the chat.
