# South Park: Recompiled (Brazil)

A PC version of South Park for the Nintendo 64, **Brazilian release** (Portuguese text, game code NDTB), for
Windows 10 or later, 64-bit.

Versão para PC de South Park do Nintendo 64, versão brasileira (texto em português).

This repository holds the releases only. The source is in
[South Park: Recompiled](https://github.com/ADHD-TISM/South-Park-Recomp): both programs are built from it, and each
release here carries that source as a zip. For the USA release (game code NDTE), use that project's download.

No game code or assets are included. You need your own copy of the game. This project is not affiliated with or
endorsed by Comedy Central, Acclaim, Iguana Entertainment or Nintendo; South Park is a trademark of Comedy Central.

## How to play

1. You need your own ROM of the Brazilian release: South Park (Brazil), game code NDTB, as a `.z64`, `.n64` or
   `.v64` file (as a `.z64`: SHA-1 `26623418F8C6F271BA36B68EAECB18DB19563B2B`). A `.zip` that holds one works too.
2. In RecompLauncher: add the game, pick your ROM on its setup screen, and press Play.
3. Without RecompLauncher: download `SouthParkBrazilRecompiled-<version>-Windows-x64.zip` from
   [Releases](https://github.com/ADHD-TISM/South-Park-Recomp-Brazil/releases), unzip it, put the ROM beside
   `SouthParkBrazilRecompiled.exe` as `South Park (Brazil).z64` (or pass `--rom <path>`), and start the program.

`README.txt` in the zip describes the controls, saving, settings and the data folder. Saves go to
`controllerpak-br.mpk`.

## Features

The same as South Park: Recompiled: widescreen, a render resolution that follows the window, 2x to 8x
anti-aliasing, a frame rate that can match your display, up to 4 gamepads, keyboard and mouse with every button
remappable, an in-game settings menu (Escape, or Back / Guide on a gamepad), and Controller Pak saves.

## Known limits

- Faults in the ROM's own text, not the port's: after a save the game says "nota gravada deletada" (the line for
  "successfully" was translated as "deleted"); accented letters are smaller than the others; the credits and
  "(EMPTY)" stay in English.
- Windows only.

## Licence

GNU General Public License version 3 (see `LICENSE`), because the program links N64ModernRuntime (GPL-3.0).
Licence texts for the other parts are in the `licenses` folder of each release zip.
