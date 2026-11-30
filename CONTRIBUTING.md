# adding a plugin

a submission is a pull request to this repo that adds one folder, packages/NAME/. i read it, merge it, and pin it myself (see below), so you never edit plugins/, icons/, index.json or catalog.json.

## the package

packages/NAME/ holds the built plugin, nothing else you don't ship:

yapfast-plugin.json: the manifest. its `id` is reverse-dns (io.github.you.name), its `license` is an osi one written as spdx, `api` is 1.
plugin.wasm: the module, at most 8 MiB.
icon.webp: 128 by 128, at most 24 KiB. the marketplace shows it.
the pictures and sounds the manifest names under `assets`, at most 512 KiB each.
README.md: what it does, its settings, its permissions and why, and what differs from the original if it is a port.
port.json: `original` (a list of what you ported: `name`, `mod`, `url`, `license`, `authors`; an empty list for an original plugin), `category`, `tags`.
LICENSE: the licence text. any artwork or sound with another licence gets its own LICENSE file next to it.
yplug.yml: a scenario that exercises it, if you have one.

NAME is lowercase letters, digits and dashes.

## the source

a maintainer reads the source before listing, so the source has to be there: either a src/ folder in your package, or a public repo and the exact commit in the pull request. it has to build to the module you sent. i rebuild it and compare.

if the plugin is GPL, the source is part of the licence, not a favour.

## credits and licences

a port credits every original it follows: the name, the client mod, the authors, a link and the licence, in port.json and in the readme. if you don't know an original's licence write `not stated`, don't guess. a plugin that carries someone's artwork or sound needs that licence in the package. no licence, no listing.

## what i won't list

plugins that read or send the account token, rewrite network traffic, or fake nitro. plugins that do what yapfast already does itself: check the settings first.

## what i check

the pull request template is the list. i run these before i merge:

1. the manifest loads, `id` matches the folder's entry, the licence is osi
2. every capability and every network host in the manifest is one the plugin uses, and the readme says why. a bare `*` host is refused
3. i read the source, and it builds to plugin.wasm
4. i run it in yapfast (yport-check and yplug on my side) on a test account, and it does what the readme says
5. it looks like yapfast's own ui and follows the theme, nothing hard-coded
6. credits and licences are complete

## after the merge

i pin it: `python3 tools/repin.py pin` writes plugins/ID.json, icons/ID.webp, index.json and catalog.json for the commit that holds the packages, with the sha256 of each module. then `yapfast-plugins verify-entry plugins/ID.json` has to pass (it comes with yapfast's plugin helper, `cargo build --profile fast -p yapfast-plugin-host`). that is a second commit by me on main.

## updating a plugin

change the files in packages/NAME/, bump `version` in the manifest, open a pull request. it is read again and pinned again.

## refreshing from the ports repo (maintainers)

```
python3 tools/repin.py sync --ports PATH_TO_PORTS --sha SHA
git add -A packages PORTS-SHA && git commit
python3 tools/repin.py pin
git add -A plugins icons index.json catalog.json && git commit
```

tools/excluded.json lists the ports that are not synced and why. tools/verified.json lists the verified ones.
