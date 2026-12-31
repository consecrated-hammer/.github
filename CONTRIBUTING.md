# Contributing

Thanks for wanting to help. This covers all the Consecrated Hammer addons, and
HammerCore, the shared code underneath them.

## Bugs and ideas

Post in the [Consecrated Hammer Discord](https://discord.gg/z3xKxRygDc), or open
an issue on the addon's GitHub page. For a bug, please include:

- the addon and its version
- whether you're on Retail or WoW Forever
- your class, and what you were doing at the time
- the error text, if there was one
- a screenshot, if it's something you can see

## Pull requests

Small fixes are welcome, so go ahead and send one. For a new feature or anything
bigger, open an issue first so we can talk it through before you put the time in.

- Keep each pull request to one thing, and say what it changes and how you
  checked it in game.
- Most of the addons run on both Retail and WoW Forever. `<Addon>.toc` loads on
  Retail and `<Addon>_Camelot.toc` on Forever, so if you add a file, check
  whether it belongs in both. Don't assume a spell or function exists on both
  clients.
- New features need a setting to go with them.
- Don't edit anything in `Libs/HammerCore`. It's a copy that gets replaced, so
  send the change to [HammerCore](https://github.com/consecrated-hammer/HammerCore)
  instead.
- Automatic checks run on every pull request. If the addon has a `tests` folder,
  add or update a test when you change how something works.
- Leave the version number and changelog alone. They're updated at release time.

## Licence

The addons are GPL v3, and anything you contribute is released under the same
licence. Only send code and artwork you have the right to share.
