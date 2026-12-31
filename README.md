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

Everything below was measured on a real Xbox 360.

### Before and now

Average frame rate in the same scene, the opening cutscene:

| Build | 512x448 (original) | 1280x720 (HD) |
|---|---|---|
| 24 December 2026 | 14.0 fps | |
| 25 December 2026 | 17.9 fps | |
| 29 December 2026, first builds of the day | 18.5 fps | 16.4 fps |
| 29 December 2026, last build of the day | 20.2 fps | 17.9 fps |
| 30 December 2026 | 22.0 fps | 19.1 fps |
| **31 December 2026** | not measured yet | **21.2 fps** |

HD now runs faster than the original resolution did six days earlier. Before that, on 21 December, a whole play session at 512x448 had a median of only about 7 fps (on a different route).

The open field at 1280x720 went from about 9 fps in an old build to more than 20 now.

### HD now, 31 December 2026

One play session at 1280x720, from the opening to the second colossus:

| Part of the game | Average | Lowest |
|---|---|---|
| Opening cutscene | 21.2 fps | 13.5 fps |
| Shrine of Worship, playing | 16.9 fps | 16.2 fps |
| Riding Agro across the field and the canyon | 22.2 fps | 19.0 fps |
| Second colossus, fighting on the ground | 18.4 fps | 17.4 fps |
| Second colossus, climbing | 17.4 fps | 15.9 fps |

From the shrine to the fight, every measurement was above 15 fps.

The first colossus fight went from 13.6 to 18.4 fps at 1280x720 (measured in the build just before this one). The heaviest moment is still a colossus falling: it averaged 11.6 fps in that build, with a low of 10.8 (8.4 before). The latest build has a change for that scene, not measured on the console yet.

### Original resolution and HD, 30 December 2026

The same route played twice, once in each resolution:

| Part of the game | 512x448 (original) | 1280x720 (HD) |
|---|---|---|
| Opening cutscene | 22.0 fps | 19.1 fps |
| Shrine of Worship, cutscene | 21.9 fps | 19.5 fps |
| Shrine of Worship, playing | 17.1 fps | 16.8 fps |
| Open field, rocks and bow | 23.5 fps | 22.8 fps |
| **All four together** | **21.8 fps** | **19.6 fps** |
| Lowest moment | 14.4 fps | 14.0 fps |
| Time at 15 fps or more | 99% | 94% |

The 512x448 column comes from the build just before the latest one. The only change since then is a fix for HD.

HD draws four times as many pixels and costs only about 10% of the speed. The original resolution isn't much faster because the graphics chip isn't what limits it: the processor is, and it has almost the same work to do in both.

*Each value is an average over 5 seconds. Menus, loading screens and anything above 30 fps are left out.*

### Compared with the PS2

Digital Foundry described the original as having "sudden lurches between 30, 20 and 15 frames per second" ([Engadget, 2011](https://www.engadget.com/2011-09-08-eurogamer-compares-ico-shadow-of-the-colossus-ps2-and-ps3-incar.html)). The two were not measured side by side.

## Recent fixes

- **Smoother colossus fights in HD:** shadows hidden behind other things are no longer drawn, and the processor spends much less time waiting for the graphics chip. Confirmed on a real Xbox 360.
- **Shorter stalls at scene changes:** riding from one area to another used to stop the game for 0.2 to 0.3 seconds, and now it is about 0.15. Confirmed on a real Xbox 360. One stall of about half a second remains in the opening, at the cut to the rain.
- **Saving:** the screen freezes for about half as long as before, and a game saved this way loads correctly. Confirmed on a real Xbox 360.
- **Slowdowns in HD:** a safety check could wrongly move part of the drawing from the graphics chip to the processor, and the game dropped to about 9 fps. In the same scenes it now stays at 14 fps or more. Confirmed on a real Xbox 360.
- **Smoother opening:** at 1280x720 the game used to stall at the scene changes. Stalls of 150 ms or more went from 14 to 3. Confirmed on a real Xbox 360.
- **Wander's headband:** it no longer shows green lines when seen from a distance. Confirmed on a real Xbox 360.
- **Bow:** aiming no longer goes wild. Confirmed on a real Xbox 360.
- **Agro's steering:** the horse follows both quick taps and holds. Confirmed on a real Xbox 360.

## Features

- Runs from your own disc image, which is never modified
- The 5 original languages (English, French, German, Italian and Spanish), plus Brazilian Portuguese: menus, subtitles, hints and messages
- Xbox 360 button icons instead of the PlayStation ones, in every language
- 16:9 widescreen
- 7 internal resolutions, from the original 512x448 up to 1280x720, changed while you play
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
