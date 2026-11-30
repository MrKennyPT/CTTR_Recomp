<p align="center">
    <img src="https://github.com/MrKennyPT/CTTR_Recomp/blob/master/CTTR_RecompResources/images/logo/logo.png?raw=true" width="1024"/>
</p>

<p align="center">
<<<<<<< HEAD
    <a href="https://github.com/FoxWorkshop/CTTR_Recomp/releases/latest"><b>Download</b></a>
=======
    <a href="https://github.com/MrKennyPT/CTTR_Recomp/releases/latest"><b>Download</b></a>
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1
    ·
    <a href="#minimum-system-requirements"><b>Requirements</b></a>
    ·
    <a href="#features"><b>Features</b></a>
    ·
    <a href="#known-issues"><b>Known Issues</b></a>
    ·
    <a href="#controls"><b>Controls</b></a>
    ·
    <a href="#faq"><b>FAQ</b></a>
    ·
    <a href="#building"><b>Building</b></a>
    ·
    <a href="#credits"><b>Credits</b></a>
</p>

---

<<<<<<< HEAD
CTTR Recompiled is an unofficial PC port of the original Xbox version of Shadow the Hedgehog (2005) created through the process of static recompilation.
The port supports Windows and Linux.

**This project does not include any game assets. You must provide the files from your own legally acquired copy of the game to install or build CTTR Recompiled.**
=======
Crash Tag Team Racing Recompiled is an unofficial PC port of the original Xbox version of Crash Tag Team Racing (2005) created through the process of static recompilation.
The port supports Windows and Linux.

**This project does not include any game assets. You must provide the files from your own legally acquired copy of the game to install or build Crash Tag Team Racing Recompiled.**
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1

[XboxRecomp2] (previously [XboxRecomp](https://github.com/FoxWorkshop/XboxRecomp)) is the main recompiler used for converting the game's original x86 code into compatible C++. 
The development of that recompiler was directly inspired by [XenonRecomp](https://github.com/hedge-dev/XenonRecomp), which was used to create [Sonic Unleashed Recompiled](https://github.com/hedge-dev/UnleashedRecomp).

## Minimum System Requirements

- CPU: Sandy Bridge (2011) equivalent or newer
- GPU with support for Direct3D 12.0 (Shader Model 6) or Vulkan 1.2
    - Anything 2012+ for AMD/Nvidia and 2015+ for Intel
- Operating System:
    - Windows 10 (1909+)
    - A modern Linux distro
- Storage:
    - 2.4 GiB required

## Features

### Easy to Use Installer

A built-in installer will guide you through the game installation process, performing many integrity checks to ensure the process goes as smoothly as possible.

### Options Menu

A new options menu for PC has been added, replacing the game's original settings. 
Get access to many quality of life features and graphics options directly in-game with navigation that is fully compatible with a controller.

### Widescreen and Ultrawide Support

Aspect ratios for 16:9 and 16:10, as well as ultrawide displays (such as 21:9 or even wider) are supported with options to adjust the alignment of the UI.

### High Frame Rate Support

Support for high frame rate has been added as an available option. Many glitches that normally occur at higher frame rates have been fixed and are included as part of the recompilation.
Cutscenes have also an option to play at unlocked frame rate.

## Controls

Default keyboard controls:

- Loosely based on Dolphin Emulator's default keyboard layout
    - Adapted to the Xbox controller
- Remap them in the in-game options, or in `config.toml`

![Keymap](docs/assets/controls-xbox.webp)

| Hotkey    | Action                          |
| --------- | ------------------------------- |
| Alt+Enter | Toggle fullscreen/windowed mode |
| Ctrl+1    | Keyboard controls port 1        |
| Ctrl+2    | Keyboard controls port 2        |
| Ctrl+3    | Keyboard controls port 3        |
| Ctrl+4    | Keyboard controls port 4        |
| F1        | Toggle profiler                 |
| F5        | Reset controller ports          |
| F8        | Toggle HUD                      |

## FAQ

### Do you have a website?

<<<<<<< HEAD
CTTR Recompiled does not have an official website.
=======
Crash Tag Team Racing Recompiled does not have an official website.
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1

**Please link here when directing anyone to the project.**

> [!CAUTION]
<<<<<<< HEAD
> Do not download builds of CTTR Recompiled from anywhere but our [Releases](https://github.com/FoxWorkshop/CTTR_Recomp/releases/latest) page.
=======
> Do not download builds of Crash Tag Team Racing Recompiled from anywhere but our [Releases](https://github.com/MrKennyPT/CTTR_Recomp/releases/latest) page.
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1
>
> **We will never distribute builds on other websites, via Discord servers or via third-party update tools.**

### Can I install the game using a GameCube / PlayStation 2 version?

**You cannot use the files from the GameCube or PlayStation 2 version of the game.**  
Supporting these files would require an entirely new recompilation to handle all the differences.

<<<<<<< HEAD
### Where are save data & configs?

- Windows: `%APPDATA%\CTTR_Recomp\`
- Linux: `~/.config/CTTR_Recomp/`

Inside, saves are in `save/` and settings in `config.toml`.

=======
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1
You can also create `portable.txt` beside the `.exe` to keep everything in
your game folder.

### How do I update?

Copy the files from a new [release][all releases] over your existing install.

- Saves and settings are kept
- Reinstall not needed afterwards. Just boot the game

### How do I run the installer again?

Launch the game with `--install`.
In a console/terminal window.

You'll only need this if you changed the game files; and
want to revert to a stock setup.

<<<<<<< HEAD
### Why does some of the UI have visible lines or gaps?

This is a vanilla game issue.
Higher resolutions unfortunately make this issue easier to see.

- Please don't open an issue for it.
- To fix it, use the [UI Fixes mod](https://gamebanana.com/mods/745199) or any other HD GUI mod(s).

### Why were some of the model defects not fixed?

These required asset modifications and we felt it was better suited to a mod to not conflict with overhaul mods.

- Please don't open an issue for it.
- To fix it, you can use the [Model Fixes mod](https://gamebanana.com/mods/744779).

### Why are some sound effects missing

The Xbox version of the game has several missing sound effects.
See [details here][issue 44] if interested.

You will need to use a SFX Restoration mod to fix these defects.

### What other platforms will be supported?

Experimental ARM and MacOS builds can be found [here](https://github.com/FoxWorkshop/CTTR_Recomp/issues/270)

Platforms that require more significant modifications (such as touch screen / mobile support) should make a fork.

## Known Issues

Before reporting any issues, check if they are listed [here][issues].

=======
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1
## Building

[Check out the building instructions here][BUILDING.md].

## Credits

<<<<<<< HEAD
### CTTR Recompiled
=======
### Crash Tag Team Racing Recompiled
>>>>>>> c932e4b3449a7ffa3cb7b332430db69d5f36eef1

- [Sora](https://github.com/Sora-yx): Creator and Lead Developer of Shadow Recompiled (the recompilation project in which this was based), as well as the developer of technologies created for it such as [XboxRecomp](https://github.com/FoxWorkshop/XboxRecomp) (before the XboxRecomp2 switch) and [XShaderRecomp](https://github.com/FoxWorkshop/XShaderRecomp). 

- [Sewer56](https://github.com/Sewer56): Implemented better widescreen, better framepacing and >4x'd performance with shaders and [XboxRecomp2].

- [Kondrashov's Lair](https://www.youtube.com/channel/UCUU-r-7kVY3ig-GY7KTFvlw): Produced the [installer music](https://www.youtube.com/watch?v=7_pwiwb9V14) (original prod. by Sins Of A Divine Mother).

### Tester Thanks
- [Rawlins]
- [DarkShadow17]
- [The Spectral Star]
- [Pixel The Retro]
- [ultra0000]
- Many others who helped briefly test

### Special Thanks

- CXBX-Reloaded Development Team: This project would not have been possible without the [CXBX emulator](https://github.com/Cxbx-Reloaded/Cxbx-Reloaded-legacy). Nearly every aspect of the development was guided by referencing CXBX's research on the original Xbox, especially the graphics part.

- [extract-xiso](https://github.com/XboxDev/extract-xiso): extract-xiso devs (in@fishtank.com and other extract-xiso contributors) for core extraction in the installer.

- Unleashed Recompiled Development Team: Created much of the ground work that made all of this possible and sped up development time considerably.

- [Marathon Recompiled](https://github.com/sonicnext-dev/MarathonRecomp): Used as a reference for various features and help with debugging.

- [Skyth](https://github.com/blueskythlikesclouds): Provided help to understand how Recompilation works, also the author of the original graphics pipeline code which was (mostly) reused here.

- [Darío](https://github.com/DarioSamo): Creator of the graphics hardware abstraction layer [plume](https://github.com/renderbag/plume), used by the project's graphics backend.

- [MattKC](https://github.com/itsmattkc): Useful explanation of Xbox's Push Buffers system on [his blog with Reburn3.](https://forum.mattkc.com/viewtopic.php?t=154)

- [ocornut](https://github.com/ocornut): Creator of Dear ImGui, which is used as the backbone of the custom menus.


[issues]: https://github.com/FoxWorkshop/CTTR_Recomp/issues
[all releases]: https://github.com/FoxWorkshop/CTTR_Recomp/releases
[issue 44]: https://github.com/FoxWorkshop/CTTR_Recomp/issues/44
[BUILDING.md]: /docs/BUILDING.md
[Shadow Recompiled]: https://github.com/FoxWorkshop/ShadowRecomp
[XboxRecomp2]: https://github.com/Sewer56/XboxRecomp2
[ultra0000]: https://github.com/ultra0000
[Rawlins]: https://www.youtube.com/channel/UCjbUqRzVay-6HjoJjODre5w
[DarkShadow17]: https://www.youtube.com/@DarkShadowtH
[The Spectral Star]: https://www.youtube.com/@the-spectral-star5086
[Marathon Recompiled]: https://github.com/sonicnext-dev/MarathonRecomp
[Pixel The Retro]: https://www.youtube.com/@PixelTheRetro
[Unleashed Recompiled]: https://github.com/hedge-dev/UnleashedRecomp
