<p align="center">
  <img src="images/banner.jpg" alt="Ski" width="100%">
</p>

A 3D skiing game for Windows. Your tracks stay in the snow, so the mountain gets more skied out with every run you take.

<p>
  <a href="https://github.com/noah-johnson/ski-game/releases/latest"><img src="images/download-button.png" alt="Download for Windows" width="260"></a><br>
  <sub>Free, version 1.1.12, 302 MB</sub>
</p>

https://github.com/user-attachments/assets/2e368b3c-c072-4d9e-8bad-543f536f7047

<table>
  <tr>
    <td width="50%"><img src="images/summit-view.jpg" alt="View from the summit"></td>
    <td width="50%"><img src="images/own-line-in-powder.jpg" alt="A single track in untouched powder"></td>
  </tr>
  <tr>
    <td><img src="images/skied-out-run.jpg" alt="A skied-out run from above"></td>
    <td><img src="images/moguls.jpg" alt="Skiing moguls"></td>
  </tr>
  <tr>
    <td><img src="images/tree-skiing.jpg" alt="Skiing between the trees"></td>
    <td><img src="images/gondola.jpg" alt="A gondola cabin with skiers inside and skis on the door"></td>
  </tr>
  <tr>
    <td><img src="images/lift-line.jpg" alt="Lines merging into rows of four at a chairlift"></td>
    <td><img src="images/ski-patrol.jpg" alt="Patrollers outside a ski patrol hut"></td>
  </tr>
</table>

## What's in it

- Tracks are saved when you quit. They stay until you choose fresh snow in the menu.
- Moguls aren't modeled into the terrain. They build up on ungroomed runs where people keep turning.
- Powder, corduroy and packed snow all ski differently.
- 17 runs, 4 glades, 6 chairlifts and 2 gondolas, with about 1,180 m (3,870 ft) of vertical.
- Up to 1,200 other skiers who wait in line, ride the lifts, look for fresh snow, run into each other and leave their own tracks. You can also turn them off.
- Falls are simulated. Crash hard enough and you lose a ski and have to go get it.
- If you don't want to track out a fresh mountain yourself, there's a skied-out one to start on.

<p align="center"><img src="images/trail-map.jpg" alt="Trail map" width="60%"></p>

## New in 1.1.12

- Trees take less work for the graphics card and look the same. That gave 10 to 21% more FPS on the PC it was measured on.

New in 1.1.11:

- The other skiers need much less processor time, which helps most when there are many of them
- New powder spray that looks more like snow and hides less of the view
- Falls move smoothly at every frame rate
- Your last save is backed up

The full list, and what came with earlier versions, is in the [release notes](https://github.com/noah-johnson/ski-game/releases).

## Controls

A controller works best. Buttons below are for an Xbox controller, and the full list is in the game's menu.

| | Controller | Keyboard |
|---|---|---|
| Steer | Left stick | A, D |
| Push off, tuck | RT | W |
| Brake | LT | S |
| Jump | Hold and release A | Hold and release Space |
| Spin, flip | Left stick | A, D, W, S |
| Look around | Right stick | Drag the mouse |
| Get on a lift | B | E |
| Trail map | View | Tab |
| Change camera | X | C |
| Back to the top | Hold Y | Hold R |
| Pause | Menu | Esc |

## Requirements

- Windows 10 or 11, 64-bit (tested on Windows 11)
- A separate graphics card with Vulkan support and an up-to-date driver
- About 4 GB of free memory
- About 400 MB of disk space
- An Xbox-style controller, or keyboard and mouse

It's made on an RTX 4080 Super. It also runs on an RTX 3080 and an RX 9070 XT, but Medium was slow on those in 1.1. The minimum card isn't known yet. Graphics built into the processor were too slow. If the game runs slowly, try Low graphics and fewer skiers.

## Install

1. Download the zip from the [latest release](https://github.com/noah-johnson/ski-game/releases/latest).
2. Right-click it and choose **Extract All**. Don't start the game from inside the zip.
3. Open the `Ski 1.1.12` folder and run `Ski.exe`. Keep all the files together.

If Windows says "Windows protected your PC", that's because the game isn't signed. Click **More info**, then **Run anyway**.

To update, delete the old game folder and extract the new one. Your tracks and settings are kept in `%APPDATA%\Ski`, so they stay. To remove the game, delete both folders.

Found a bug? [Open an issue](https://github.com/noah-johnson/ski-game/issues) and include your graphics card, processor and the game version.

## Credits

Made by [Noah](https://github.com/noah-johnson) using Claude, in [Godot](https://godotengine.org).

The terrain is based on real elevation data, made steeper. 3DEP data courtesy of the U.S. Geological Survey. The runs, lifts and names are made up.

Fonts: TeX Gyre Heros by B. Jackowski and J. M. Nowacki (GUST Font License) and Barlow Condensed by Jeremy Tribby (SIL Open Font License).
