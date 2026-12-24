<p align="center"><img src="images/roadzilla.jpg" alt="ROADZILLA, a giant green road builder, with a fresh road behind it"></p>

<p align="center">
  <a href="https://github.com/SoL0moon/ROADZILLA/releases/download/v1.0.1/ROADZILLA-1.0.1-installer.zip"><img alt="DOWNLOAD INSTALLER (recommended)" width="720" src="images/download-installer.svg"></a>
</p>

<p align="center">
  <b>1.</b> Close the game &nbsp;➜&nbsp; <b>2.</b> Unpack the whole zip &nbsp;➜&nbsp; <b>3.</b> Double-click <b>CLICK HERE TO INSTALL.bat</b> &nbsp;➜&nbsp; <b>4.</b> Type <b>YES</b><br>
  You need <a href="https://www.nexusmods.com/dirttown/mods/87">Keem's Dirt Town Mod Loader</a> first.
</p>

<p align="center">
  <sub>Installing by hand? <a href="https://github.com/SoL0moon/ROADZILLA/releases/download/v1.0.1/ROADZILLA-1.0.1.zip">Download the plain zip without installer</a> and turn on <code>extended luau = true</code> yourself.</sub>
</p>

<h1 align="center">🦖 ROADZILLA 🛣️</h1>

<p align="center"><b>Eats the hill in front, lays a finished asphalt road behind, in one pass.</b><br>A drivable road builder for <b>Dirt Town</b>.</p>

<p align="center">
  <img alt="Version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-43a047?style=for-the-badge">
  <img alt="Dirt Town 0.2.0" src="https://img.shields.io/badge/Dirt%20Town-0.2.0-ff8a65?style=for-the-badge">
  <a href="https://www.nexusmods.com/dirttown/mods/87"><img alt="Needs Keem's Dirt Town Mod Loader 4.1.0 or newer" src="https://img.shields.io/badge/needs-Keem's%20Mod%20Loader%204.1.0+-4fc3f7?style=for-the-badge"></a>
  <a href="LICENSE.txt"><img alt="All rights reserved" src="https://img.shields.io/badge/licence-all%20rights%20reserved-e53935?style=for-the-badge"></a>
</p>

> [!IMPORTANT]
> ROADZILLA is made for **Keem's [Dirt Town Mod Loader](https://www.nexusmods.com/dirttown/mods/87) 4.1.0 or newer**. Install the loader first, it is not included. It does not run on Open Dirt Mod Loader.

> [!CAUTION]
> **Do NOT upload this mod to the Steam Workshop or anywhere else.**

## 🟢 What it does

- 🦷 **Cuts:** the drums in front take the ground away right at the teeth.
- 🛣️ **Paves:** the paver behind lays gravel and asphalt while you drive, through curves too.
- 🌲 **Shreds:** trees, felled wood and rocks at the drums are gone at once while it builds.
- 📏 **Follows your grade sticks:** it cuts down exactly to their height. Or it follows the land, or cuts straight through every hill.
- 📐 **Shows the height first:** a line grid in front of the drums lies where the road will be. Green fits, red has to go, blue is lower than the road.

It only takes ground away and never fills holes. Where the land is lower, the road lies on the land.

## 🟡 Install

1. Install the **[Dirt Town Mod Loader](https://www.nexusmods.com/dirttown/mods/87)**, start the game once to the main menu and close it.
2. Back up your saves (`AppData\Roaming\Dirt Town`).
3. **[Download the installer](https://github.com/SoL0moon/ROADZILLA/releases/download/v1.0.1/ROADZILLA-1.0.1-installer.zip)** and unpack the whole zip.
4. Double-click **CLICK HERE TO INSTALL.bat**, read the notice, type YES. It checks for the loader, copies the mod and sets `extended luau = true`.
5. Start the game and buy ROADZILLA at the forward station (VEHICLES).

Windows says "Windows protected your PC"? Click **More info > Run anyway**.

**Without the installer:** unpack [ROADZILLA-1.0.1.zip](https://github.com/SoL0moon/ROADZILLA/releases/download/v1.0.1/ROADZILLA-1.0.1.zip) into the game folder and set `extended luau = true` in `mod_configs\mod_loader.ini`.

> [!WARNING]
> `extended luau` lets all mod scripts use more of the game, also scripts of a multiplayer host. Only use mods and join hosts you trust.

## 🔵 Controls

| Key | What it does |
|---|---|
| **W S A D** | drive |
| **1 2 3** | speed (1 is good for building) |
| **N** | start / stop building |
| **K** | height: GRADE STICKS, LAND (follows the hills) or STRAIGHT (cuts through them) |
| **Home / End** | hold to raise / lower the drums |
| **PageUp / PageDown** | slope, 1 % per press (STRAIGHT only) |

**When you stop building:** drive on for about 20 m, so the last piece gets its asphalt too. Or drive 1 m backwards or stop the engine, then it is laid at once.

A switch at the bottom of the screen shows the height mode in use in green, and the card under it how far the grade sticks are away.

**N and K do nothing?** Then `extended luau` is off. The card in the machine says so: press N once and restart the game.

The building keys, the line grid, lane markings and shredding can be changed in `mod_configs\roadzilla.ini`.

## 🟠 Known limits

- Turning on the spot leaves a gap in the road.
- The paver has no collision, it can pass through things. Where the slope changes very suddenly it can still dip a little into the ground.
- The asphalt looks a bit coarse and its edges are jagged.
- In sand, gravel and snow the cut gets wider, so the banks do not slide onto the road.
- **Multiplayer is not tested yet.** Only the host can build, rocks are not shredded, and every player needs the mod and the loader.
- Made for Dirt Town 0.2.0 public, build `8bc760ee0dcf` (December 20 update). A game update can break it.

## 🕒 Free-time project

I make this **for fun in my free time**. I only fix things **when I have time**, so please don't expect quick updates or support.

## 💚 Shoutouts

- **keemm4 / veilednet** for the [Dirt Town Mod Loader](https://www.nexusmods.com/dirttown/mods/87) ([GitHub](https://github.com/veilednet/DirtTownModLoader)). Without it there would be no ROADZILLA.
- **The makers of Dirt Town** for a game with so much dirt to move.
- **Everyone** who plays, tests and reports bugs.

Idea, design and testing in the game: **SoL0moon**.

More from me: [GRAVELGENERATOR](https://github.com/SoL0moon/GRAVELGENERATOR)

## 🔴 Licence

**All rights reserved. Do NOT upload this mod to the Steam Workshop or anywhere else.** You may download it here or on Nexus Mods and play with it. You may **not** copy, change, re-upload or share it, or use parts of it in other mods. See [LICENSE.txt](LICENSE.txt).

The plugin interface of the Dirt Town Mod Loader stays under veilednet's MIT licence, Dear ImGui under Omar Cornut's MIT licence (both included in the download).

Use at your own risk, no warranty. This is an unofficial fan mod.
