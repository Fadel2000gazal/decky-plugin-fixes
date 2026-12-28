# Decky plugin fixes

> ## ⚠️ These fixes are vibe coded
> I would rather they weren't. But I'm not a programmer, I'm a complete beginner, and I wanted to fix these problems, so I did what I could: I used AI. **An AI (Claude) wrote all of the changes and this page.**
>
> Expect mistakes, and please read the code before you use it.

Small fixes for Decky Loader plugins that I use on my Steam Deck. **The plugins are not mine.** All credit for them goes to their developers. This page only holds the changes, so the developers can look at them.

| File | Plugin | What it fixes |
|---|---|---|
| `protondb-badges-1.4.1.patch` | [ProtonDB Badges](https://github.com/bschelst/protondb-decky) | Badge hidden on the game page |
| `deck-progress-tracker-1.5.2.patch` | [Deck Progress Tracker](https://github.com/maroun2/deck-progress-tracker) | Badges missing on Home, in the library and on game pages |
| `hltb-for-deck-2.1.0.patch` | [HLTB for Deck](https://github.com/morwy/hltb-for-deck) | Store box missing in Big Picture opened from Desktop Mode |
| `decky-direct-updater-0.2.8.patch` | [Decky Direct Updater](https://github.com/nukeador/deckyup) | More release tag styles, and Decky Store versions |

The first three were tested on a computer only. They are not confirmed on a Steam Deck yet.

## How to use a patch
These are for developers. In a copy of the plugin's code, run `git apply name.patch`.

## License
Each patch has the same license as the plugin it changes: ProtonDB Badges GPL (see its LICENSE file), Deck Progress Tracker BSD-3-Clause, HLTB for Deck MIT, Decky Direct Updater AGPL-3.0. My changes were made on 28/12/2026.

## Is this your code?
If you made one of these plugins and you don't want this here, **just message me (open an issue) and I will take it down or archive it.** The same goes for anyone whose code the AI used.
