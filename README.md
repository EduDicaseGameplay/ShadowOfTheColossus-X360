# ShadowOfTheColossus-X360

*English | [Português](LEIAME.md)*

An unofficial, native Xbox 360 port of **Shadow of the Colossus** (PlayStation 2), **in development**.

It isn't a PS2 emulator. The game is translated from your own disc into a native `.xex` that runs directly on the Xbox 360, with the console's own graphics chip, sound and controller. Base version: the European release (PAL, SCES-53326).

**Status:** it is playable on a real Xbox 360. The first two colossi have been beaten on the console, and saving and loading work. Speed is still what I work on most (see [Performance](#performance)). The other 14 colossi still have to be tested on the console. For now this page only shows the project: there is no code or download here yet.

**No game data is or will be included:** no ISO, no game files, no BIOS and no Sony assets. You need your own copy of the game. Please don't ask me for ISOs.

## Screenshots

| | |
|---|---|
| ![Title screen in Brazilian Portuguese](screenshots/01-title-screen.jpg) | ![Shrine of Worship](screenshots/02-shrine-of-worship.jpg) |
| ![Riding Agro](screenshots/03-riding-agro.jpg) | ![The first colossus](screenshots/04-first-colossus.jpg) |
| ![Climbing the colossus](screenshots/05-climbing.jpg) | ![Striking the sigil](screenshots/06-colossus-sigil.jpg) |

*Captured from a real Xbox 360, at the game's original 512x448 resolution in 16:9.*

## Performance

Measured on a real Xbox 360 at 512x448:

| Play session | Average | Median | Time at 15 fps or more | Time below 10 fps |
|---|---|---|---|---|
| Opening, Shrine of Worship, open field and the whole second colossus fight (12 min, latest build) | 18.1 fps | 15.6 fps | 64% | 5% |
| Opening, menus, Shrine of Worship and riding out to the open field (8 min, earlier build) | 19.0 fps | 16.2 fps | 70% | 0% |
| Opening, open field and the whole first colossus fight (18 min, earlier build, not measured again yet) | 15.9 fps | 14.4 fps | 44% | 6% |

The latest build is mostly about smoothness. In the same opening scenes, the average went from 17.3 to 18.9 fps and the stutters (frames longer than 100 ms) from 41 to 17 per minute. In the second colossus fight they dropped from about 88 to 40 per minute. The slowest moment is now the death of that colossus, at 6 to 9 fps.

At 1280x720 the open field averaged about 9 fps (7 to 10) in an earlier build, not measured again yet, so 512x448 is still the resolution to play at.

The frame rate varies with the region of the map and with what you are doing: colossus fights and wide open areas are heavier than small places.

## Recent fixes

- **Smoother fights and opening:** drawing on the graphics chip got much lighter, and it no longer holds the game back at 512x448. Confirmed on a real Xbox 360.
- **Bow:** aiming no longer goes wild. Confirmed on a real Xbox 360.
- **Agro's steering:** a quick tap to one side could make the horse turn the opposite way first. It now follows both taps and holds. Confirmed on a real Xbox 360.

## Features

- Runs from your own disc image, which is never modified
- The 5 original languages (English, French, German, Italian and Spanish), plus Brazilian Portuguese: menus, subtitles, hints and messages
- Xbox 360 button icons instead of the PlayStation ones, in every language
- 16:9 widescreen
- 7 internal resolutions, from the original 512x448 up to 1280x720, changed while you play (512x448 is the recommended one; 1280x720 works on the console, but at about half the speed)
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
