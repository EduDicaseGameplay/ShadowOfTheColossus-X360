# ShadowOfTheColossus-X360

*English | [Português](LEIAME.md)*

An unofficial, native Xbox 360 port of **Shadow of the Colossus** (PlayStation 2), **in development**.

It isn't a PS2 emulator. The game is translated from your own disc into a native `.xex` that runs directly on the Xbox 360, with the console's own graphics chip, sound and controller. Base version: the European release (PAL, SCES-53326).

**Status:** it is playable on a real Xbox 360. The first two colossi have been beaten on the console, and saving and loading work. Speed is still what I work on most (see [Performance](#performance)). The other 14 colossi still have to be tested on the console. For now this page only shows the project: there is no code or download here yet.

**No game data is or will be included:** no ISO, no game files, no BIOS and no Sony assets. You need your own copy of the game. Please don't ask me for ISOs.

## Screenshots

| | |
|---|---|
| ![Title screen in Brazilian Portuguese](screenshots/01-title-screen.jpg) | ![Arriving at the Shrine of Worship](screenshots/02-arriving-at-the-shrine.jpg) |
| ![Raising the sword](screenshots/03-raising-the-sword.jpg) | ![Riding out to the open field](screenshots/04-open-field.jpg) |
| ![Riding Agro](screenshots/05-riding-agro.jpg) | ![Aiming the bow](screenshots/06-aiming-the-bow.jpg) |

*Captured from a real Xbox 360, with the game running at 1280x720.*

## Performance

Measured on a real Xbox 360 at **1280x720**, with menus and loading screens left out:

| Part of the game | Average | Lowest to highest |
|---|---|---|
| Opening cutscene | 18.3 fps | 12 to 28 |
| Shrine of Worship, cutscene | 16.5 fps | 13 to 23 |
| Shrine of Worship, playing | 16.5 fps | 15 to 19 |
| Riding across the open field | **20.0 fps** | 18 to 21 |
| Rocks, trees and bow | **21.2 fps** | 18 to 24 |
| First colossus fight (slightly earlier build) | 13.6 fps | 11 to 17 |

Each value is an average over 5 seconds. In the latest session, 89% of the time was at 15 fps or more and it never went below 10. The slowest moment measured so far at 720p is the fall of the first colossus, at 8.4 fps in the slightly earlier build.

In an old build the open field ran at about 9 fps at 1280x720. It now runs at about 20.

**Compared with the PS2:** Digital Foundry described the original as having "sudden lurches between 30, 20 and 15 frames per second" ([Engadget, 2011](https://www.engadget.com/2011-09-08-eurogamer-compares-ico-shadow-of-the-colossus-ps2-and-ps3-incar.html)). Outside the colossus fights, this port is mostly in the 15 to 20 range while drawing four times as many pixels (1280x720 instead of 512x448). The two were not measured side by side.

The frame rate varies with the region of the map and with what you are doing: colossus fights are the heaviest part.

## Recent fixes

- **Smoother opening:** at 1280x720 the game used to stall at the scene changes. Stalls of 150 ms or more went from 14 to 3. Confirmed on a real Xbox 360.
- **Wander's headband:** it no longer shows green lines when seen from a distance. Confirmed on a real Xbox 360.
- **Bow:** aiming no longer goes wild. Confirmed on a real Xbox 360.
- **Agro's steering:** the horse follows both quick taps and holds. Confirmed on a real Xbox 360.

## Features

- Runs from your own disc image, which is never modified
- The 5 original languages (English, French, German, Italian and Spanish), plus Brazilian Portuguese: menus, subtitles, hints and messages
- Xbox 360 button icons instead of the PlayStation ones, in every language
- 16:9 widescreen
- 7 internal resolutions, from the original 512x448 up to 1280x720, changed while you play (the lower ones are faster)
- Controller vibration
- Saves on a virtual PS2 memory card

## Controls

| Button | Action |
|---|---|
| Left stick / Right stick | Move / camera |
| Y | Jump |
| B | Action, raise the sword |
| A | Call and control Agro, confirm in menus |
| X | Attack |
| RB (hold) | Grab |
| LB | Look at the colossus |
| LT / RT | Centre the camera / zoom |
| D-pad left and right | Change weapon |
| Start | Map |
| Both sticks pressed together | Next resolution |

These are the defaults. The buttons can be changed in the game's own options.

## Found a bug?

Please open an [issue](../../issues) and tell me what you were doing. The `ps2x_log.txt` file next to `default.xex` helps a lot.

## Credits

- [recomp-ShadowOfTheColossus-pc](https://github.com/volstants/recomp-ShadowOfTheColossus-pc) by volstants (GPL-3.0): the PC port this one started from
- [PS2Recomp](https://github.com/ran-j/PS2Recomp) by ran-j and contributors (GPL-3.0): the recompiler and runtime behind it
- [PCSX2](https://pcsx2.net) and [Xenia](https://xenia.jp): used for comparison and testing
- Team Ico and Japan Studio, for the game

Shadow of the Colossus, PlayStation and PlayStation 2 are trademarks of Sony Interactive Entertainment. Xbox 360 is a trademark of Microsoft. This is an unofficial fan project, not affiliated with or endorsed by either company.
