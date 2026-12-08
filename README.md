# Phantasy Star Portable 2 Infinity (Switch 2 Port)

![Running on Switch 2 at 60 fps](docs/screenshot.jpg)

Phantasy Star Portable 2 Infinity running natively on Switch 2 under [kaiHEN](https://github.com/ouncebrew/kaihen).
Based on [PSP2I_Recomp](https://github.com/zmbkilla/PSP2I_Recomp), a static recompilation of the game.

**Status: beta (v0.9.93).** Offline play only.

## Features

- **60 fps** throughout, from the game's own 30 fps. **120 fps is experimental.**
- Up to **5x internal resolution** (4x by default), with crisp or smooth scaling and optional FXAA.
- Anisotropic filtering, mipmaps and a longer draw distance.
- **Custom texture packs** (PPSSPP format), loaded at start-up so they never pop in or stutter.
- **CPU boost** while playing, so even the busiest fights hold 60 fps (can be turned off).
- The ISO is loaded into memory at start-up, so loading never waits on the SD card.
- **Multi Mode on your own**, with no network: the Internet-Multi Mode only missions can be played solo.
- **Gurhal Boost Road** (solo Multi Mode only): two missions a day, on two different planets, give far more EXP, Type Points, meseta and drops, as the game's old online Boost Road did.
- **Enemy health bars** (optional): a small bar over each enemy once it has been hit, and a boss bar at the top of the screen.
- **Instant R palette**: Square, Triangle and Circle always use the palette side R is on when you press them, even mid-combo.
- **Friend characters as files**: share your characters as `.card` files and add other players' characters to your friend list.
- **Adjustable camera distance** and **smaller chat bubbles** if you want them.
- **Action palette on four buttons**: L / R move left and right, ZL / ZR move up and down (or the other way round).
- **Nano Blast on L3**: click the left stick to fire your Nano Blast when the gauge is full.
- **Dark title menu**: an optional darker look for the title and main menus.
- **Japanese version supported**: the original Japanese game (NPJH50332) runs as well as the English patch.
- An in-game settings menu (R3), saved between sessions.

For what changed in each version, see [Releases](https://github.com/Prlxd/psp2i-switch2-port/releases).

## You must supply your own game

This download contains **no game data**. You need your own copy of the game as an `.iso` file, either:

- **Phantasy Star Portable 2 Infinity with the English fan translation patch (v2) applied** (recommended).
  To make it from your own Japanese copy of the game, follow the community guide:
  **[psp2i.wiki: Installation, English patch](https://psp2i.wiki/w/Installation#English_patch)**
- or the **original Japanese game (NPJH50332)**, which also needs one extra file: see
  [Japanese version](#japanese-version) below.

Do not ask for the ISO here.

You also need the PSP's system fonts (`flash0:/font`) from your own PSP or from PPSSPP.

## Install

Everything goes in one folder, `sdmc:/switch/psp2i/`:

1. Download `psp2i.nro` from the [Releases](../../releases) page and copy it to `sdmc:/switch/psp2i/`.
2. Copy your English-patched ISO into the same folder, and the PSP fonts into `sdmc:/switch/psp2i/GameData/flash/font/`, so you have:

   ```
   sdmc:/
   └── switch/
       └── psp2i/
           ├── psp2i.nro
           ├── Phantasy Star Portable 2 Infinity (English v2).iso
           └── GameData/
               └── flash/
                   └── font/
                       └── (the PSP's .pgf font files)
   ```

3. Start it from the homebrew menu.

Keep only one `.iso` in the folder: the port starts the first one it finds. (To keep several, name the one to
start in `psp2i.ini` with `iso=sdmc:/switch/psp2i/<file name>.iso`.)

Each launch loads the ISO into memory first (a loading bar, about 2 seconds), so the game never waits on the
SD card while you play.

**Coming from v0.9.1?** It used `sdmc:/psp2i/`. Move everything in that folder (the ISO, `GameData`, `textures`,
`psp2i.ini`) into `sdmc:/switch/psp2i/`, put the new `psp2i.nro` there too, and delete the old
`sdmc:/switch/psp2i.nro`. The port tells you if it still finds the old folder.

## Japanese version

The original Japanese game (NPJH50332) works too. Its `EBOOT.BIN` (the game's code) is encrypted on the disc, so
you supply a decrypted copy, made once with PPSSPP on a PC:

1. In PPSSPP, turn on **Settings > Tools > Developer tools > Dump decrypted EBOOT.BIN on game boot**.
2. Start your Japanese ISO in PPSSPP and let it reach the title screen, then close it.
3. Find the dumped file in PPSSPP's memory stick folder, under `PSP/SYSTEM/DUMP/` (named `NPJH50332.BIN`).
4. Rename it to `EBOOT.BIN` and copy it to `sdmc:/switch/psp2i/`, next to `psp2i.nro` and your Japanese ISO:

   ```
   sdmc:/switch/psp2i/
   ├── psp2i.nro
   ├── EBOOT.BIN                 (the decrypted Japanese EBOOT)
   ├── (your Japanese ISO).iso
   └── GameData/ ...
   ```

5. Start the port as usual.

The English-patched ISO does not need this file, and ignores it if it is left in the folder. Both versions use the
same save folder.

## Saves

Saves go to `sdmc:/switch/psp2i/GameData/ms/PSP/SAVEDATA/`, in the PSP's own format.

To bring over a save from PPSSPP, copy its `NPJH50332` folders (`NPJH50332`, `NPJH50332SC`, `NPJH50332DL`) from
PPSSPP's `PSP/SAVEDATA/` into that folder.
The save must be **unencrypted**: in PPSSPP, set `EncryptSave = False` in `ppsspp.ini` and save once in the game
before copying.

## Controls

- **R3** (press the right stick): open and close the settings menu.
- **Right stick**: camera.
- **L / R**: move the action palette left / right. **ZL / ZR**: move it up / down a row (swappable in GAMEPLAY).
- **L3** (press the left stick): Nano Blast, when the gauge is full.
- **+ and - together**: quit to the homebrew menu.

## Settings

Open the menu with **R3**. Changes are saved to `sdmc:/switch/psp2i/psp2i.ini` as you make them.

| Setting | Default | Meaning |
|---|---|---|
| Frame rate | 60 FPS | `60` runs the game at 60 fps. `30` is the PSP's own rate. `120` is **experimental**. |
| FPS counter | Off | Shows the frame rate in the corner. |
| Internal resolution | 4x | `4x` is drawn at 1920x1088 and fitted to the 1080p screen, and holds 60 fps. `5x` (2400x1360) is sharper but can drop frames when big effects, such as lightning, fill the screen. `1x` to `3x` also work. |
| Draw distance | Far | Draws distant scenery further away than on the PSP. `Normal` is the PSP's own distance; `Max` brings in every object and can drop below 60 fps. |
| Fog | Off | The game's distance fog. |
| Anisotropic | 4x | Sharper textures on floors and walls seen at an angle. |
| Mipmaps | On | Stops distant textures from shimmering. |
| Custom textures | Off | Loads texture packs from `sdmc:/switch/psp2i/textures/` (see below). |
| Scaling | Nearest | How the picture is scaled to the screen: `Nearest` keeps it crisp, `Bilinear` smooths it. FXAA can be added. |

`cpu_boost=off` in `psp2i.ini` keeps the CPU at its normal speed (less battery use, more slowdown in busy fights).

The **GAMEPLAY** page has:

| Setting | Default | Meaning |
|---|---|---|
| Camera distance | 1.0x | How far the camera follows behind you, 0.8x to 1.5x. |
| Multi enemy boost | Off | In solo Multi Mode, enemies keep their normal single-player stats. `On` gives them Multi Mode's extra HP (x2 to x2.5), as when playing with others. |
| Gurhal Boost Road | On | In solo Multi Mode, two missions a day are on the Boost Road (see below). |
| Enemy health bars | Off | A bar over each enemy once it has taken damage, and a bar at the top of the screen for bosses. Green, then yellow below half HP, red below a quarter. |
| Instant R palette | On | Square, Triangle and Circle use the palette side R is on when you press them. `Off` is the game's own behaviour: during a combo it keeps the old side until the combo ends. |
| Chat bubble size | 100% | The chat speech bubbles over characters' heads, 50% to 100%. NPC and story-scene dialogue keeps its normal size. |
| Palette sideways | L / R | Which triggers move the action palette left and right. `ZL / ZR` swaps them: ZL / ZR move it sideways, L / R up and down. |
| Dark title menu | Off | A darker look for the title screen and main menus. |

Multi Mode runs on your own: nothing is sent and no other players can join. `multi_mode=off` in `psp2i.ini` turns
it off (the game then sees the PSP's WLAN switch as off).

The menu also has volume (master, music, effects), right-stick camera speed and swapping Circle and Cross.

## Gurhal Boost Road

SEGA once ran Gurhal Boost Road on its servers: a few missions at a time gave better rewards. The port brings it
back in solo Multi Mode. Each day, two missions on two different planets (Parum, Neudaiz, Moatoob, Clad 6) are on
the road. They show in orange at the counter and change with the date. On them:

- EXP x8, Type Points x4, meseta x4 (the clear reward and meseta that drops), Drop Rate 500%.
- Enemies are tougher than in a normal solo mission: they use online Multi Mode's stats, with their HP set between
  solo and online (about 1.2 to 1.5 times their normal HP).

Turn it off with **GURHAL BOOST ROAD** on the GAMEPLAY page.

## Friend characters

Friend (support) characters normally come from other players' PSPs. Here they are exchanged as `.card` files, in
`sdmc:/switch/psp2i/GameData/SupportCharacters/`:

| Folder | What it holds |
|---|---|
| `my_characters/` | A card for each of your own characters, kept up to date with their level and gear. Give these to other players. |
| `received/` | A card for every friend character on your list, to keep or share. |
| `SupportCharacters/` itself | Cards to add. Each is put on your friend list when the game loads, if that character isn't on it. A newer card of a character already there replaces it, keeping its friendship level. |

To add a friend, put their card in `SupportCharacters/` and start the game. To update one, replace their card with
the newer one. To remove a friend for good, delete it in the game and take its card out of the folder (otherwise it
comes back next time).

## Custom textures

The port loads PPSSPP-format texture packs: a folder with a `textures.ini` and its PNG files, the kind made for
PPSSPP's `PSP/TEXTURES/NPJH50332` folder. No pack is included; download them from their authors.

1. Put the pack in its own folder in `sdmc:/switch/psp2i/textures/`, for example `sdmc:/switch/psp2i/textures/PSPo2i HD/`.
2. Turn **Custom textures** on in the menu, then restart the port.

The whole pack is loaded behind a second loading bar when the port starts, so textures never pop in or stutter
during play.

- The first start with a new or changed pack decodes every picture and takes a while (about 15 seconds for a
  2,000-picture pack). It also saves them to `sdmc:/switch/psp2i/textures/cache.bin` (around 600 MB for such a pack).
- Later starts read that file instead and take a second or two.
- If you replace a picture in a pack without changing its `textures.ini`, delete `cache.bin` so it is made again.

## Known issues

- Entering a new area can cause one short hitch as it loads.
- Saving the game causes a short pause.
- At 5x, big see-through effects (lightning, warp attacks) close to the camera can drop frames.
- Distant scenery, such as rows of trees on far hills, can flicker as the camera moves.
- The intro movie's sound can be choppy.
- No online play or multiplayer: Multi Mode is solo only.

## Reporting a problem

Open an issue on this GitHub repository and attach `psp2i_log.txt` from `sdmc:/switch/psp2i/logs/`. It is written every
launch. Say which version you ran (shown in the homebrew menu) and what you were doing: area, mission, menu.

## Credits and license

- [PSP2I_Recomp](https://github.com/zmbkilla/PSP2I_Recomp) and [psprecomp](https://github.com/zmbkilla/psprecomp) by zmbkilla (psprecomp is MIT-licensed, originally by sp00nznet)
- The PSP2i community for the English translation patch, research and texture packs
- [kaiHEN](https://github.com/ouncebrew/kaihen), libounce and OunceVK by the ouncebrew contributors
- [OpenH264](https://github.com/cisco/openh264) for movies, Mesa, libnx

The port's source changes are in [`patches/`](patches): one for PSP2I_Recomp and one for psprecomp.

Phantasy Star Portable 2 Infinity is the property of SEGA. This project is not affiliated with SEGA.

## How this port was made

Most of the Switch 2 port's code was written by Claude, Anthropic's AI model.
