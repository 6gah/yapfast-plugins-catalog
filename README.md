# yapfast plugins

a catalog of plugins for [Yapfast](https://github.com/yapfast/yapfast), and the registry its plugin marketplace can read. i put it together the same way as the [themes catalog](https://github.com/6gah/yapfast-themes-catalog).

right now it holds my ports of popular vencord, equicord and betterdiscord plugins, each one re-made on yapfast's plugin system. they are early: not every look and setting is final yet, and every readme says what differs from the original.

## what is in here

packages/NAME/ is one plugin, the built package: the manifest, the module, the icon, the pictures and sounds it carries, its readme, port.json (what it ports, who wrote the original, under which licence), the licence text and a note on where the source is.

plugins/ID.json, icons/ID.webp and index.json are what yapfast's marketplace reads. every entry pins one commit of this repo and the sha256 of the module at that commit, so what installs is exactly what was listed.

catalog.json is the same entries in one file with the credits, for people and tools.

tools/repin.py rebuilds all of that from the ports repo. an entry's rev only moves when its own package changed, so a plugin you have installed doesn't show an update just because another one was updated.

## trying it in yapfast

the app reads codeberg.org/yapfast/plugin-registry unless it is told another registry. to use this one:

```
YAPFAST_PLUGIN_REGISTRY=https://github.com/6gah/yapfast-plugins-catalog yapfast
```

then open Settings, Plugins, Marketplace. i checked this against yapfast's plugin system at 269bc8f30 (the head of desu's feat/plugins), not against a release.

## getting your plugin listed

1. build your plugin and put the built package in packages/NAME/ (CONTRIBUTING.md lists the files)
2. check it: `yapfast-plugins verify-entry` has to pass once it is pinned, and it has to load and do what it says in the app
3. open a pull request here. i read the source and the permissions before i merge, then i pin it, which is a second commit by me

a new version is a new pull request, and a new pin, so it is read again.

## what i check

the pull request template has the list. in short: the permissions are the ones it needs and the readme says why, the licence is an osi one with the text in the package, the originals are credited with a link, the source is readable and builds to the module you sent, and it looks and behaves like yapfast's own ui.

## verified

every entry in the catalog was read by a maintainer before it was listed, which is what yapfast shows as Reviewed. verified is one step more: the entry passes `yapfast-plugins verify-entry`, its scenario passes in the plugin sandbox (yport-check and yplug, my own tools), and its credits and licences are filled in. the flag is `"verified": true` in the entry and in catalog.json, and tools/verified.json is the list. yapfast does not read the flag yet.

## licences

the plugins here are GPL-3.0-or-later, like the vencord and equicord plugins they port. the licence text is in LICENSE and in every package. each package has a SOURCE.txt: the module is built from rust source that is not in the folder yet, and i give the complete source of any version to whoever asks, and it goes public with the ports repo. artwork and sounds keep their own licences, listed in port.json and the readme of the plugin that uses them.

## not in here

see NOT-LISTED.md for what i left out and why.
