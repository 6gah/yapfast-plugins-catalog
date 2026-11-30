# not listed

what is in the ports repo or on the list and is not in this catalog, and why.

## held back for a licence

oneko: four of its sprite sheets have unclear licences (the spicetify and neko-ts sheets, the lots-o-nekos ones), and the sakura and tomoyo sprites are CLAMP's. it goes in once each sheet has a licence i can point at.

## needs more than yapfast has

every plugin here was checked against yapfast's plugin system at 269bc8f30. none of the ports needs anything newer, so nothing is out for that reason yet. a plugin that needs an api that is not in the app at the time stays out until it is.

not built, because the api is missing: show all voice, collapse panels, shortcut screenshare screen.

## not built on purpose

silent typing, vc panel settings, no blocked messages, user notes, channels preview, mic loopback tester, direct file download and frequent quick switcher: yapfast does these itself now.

betterinvites: not ported. it does what the invite cards plugin does (my pull request #342 to yapfast), which is in.

## never

anything that reads or sends the account token, rewrites network traffic, or fakes nitro.
