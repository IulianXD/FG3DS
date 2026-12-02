# FG3DS — Forager for Nintendo 3DS

> 🚧 **Work in progress.** Nothing is playable yet.

FG3DS is an unofficial, fan-made homebrew port of **Forager** for the Nintendo 3DS family, inspired by how SV3DS brought Stardew Valley to the 3DS.

**This repository contains no game assets or original game code.** To play, you will need your own legally purchased copy of Forager (e.g. from GOG or Steam). FG3DS will convert *your* game files on the console itself.

## Goals

- Native 3DS homebrew app, distributed as `forager.3dsx` and `.cia`
- On-console content conversion from the user's own copy of the game
- **30 FPS** by default on all models
- Optional **60 FPS** setting for New 3DS / New 2DS XL (set manually in the options — there is no auto-detection)

## Supported hardware (planned)

| Console | Target |
|---|---|
| Old 3DS / 2DS | 30 FPS |
| New 3DS / New 3DS XL / New 2DS XL | 30 FPS (60 FPS optional) |

Requires a console running custom firmware (Luma3DS).

## Status / roadmap

- [ ] On-console content converter (first milestone)
- [ ] Rendering & basic gameplay loop
- [ ] Save system
- [ ] Private testing on 2DS, Old 3DS and New 3DS XL
- [ ] First public release

## Building

Requires [devkitPro](https://devkitpro.org/) with devkitARM, libctru and citro2d/citro3d. Build instructions will be added once there is code to build.

## AI disclosure

FG3DS uses AI assistance (Claude) for parts of the content converter and a small portion of the game content. AI was also used to write this README and set up the repository. All code is reviewed and tested by me on real hardware (2DS, Old 3DS and New 3DS XL) before any release.

## Legal

FG3DS is not affiliated with or endorsed by HopFrog or Humble Games. Forager and all related assets are the property of their respective owners. Please support the developers by buying the game.

## Credits

Made by **IulianXD**.
