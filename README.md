<p align="center">
  <img src="images/banner.jpg" alt="Ski: Tracked Out" width="100%">
</p>

Ski: Tracked Out is a 3D skiing game for Windows. Your tracks stay in the snow, so the mountain gets more skied out with every run you take.

<p>
  <a href="https://github.com/noah-johnson/ski-game/releases/latest"><img src="images/download-button.png" alt="Download for Windows" width="260"></a><br>
  <sub>Free, version 1.4.8, 92 MB</sub>
</p>

https://github.com/user-attachments/assets/2e368b3c-c072-4d9e-8bad-543f536f7047

<table>
  <tr>
    <td width="50%"><img src="images/summit-view.jpg" alt="View from the summit"></td>
    <td width="50%"><img src="images/own-line-in-powder.jpg" alt="A single track in untouched powder"></td>
  </tr>
  <tr>
    <td><img src="images/skied-out-run.jpg" alt="West Bowl, skied out"></td>
    <td><img src="images/moguls.jpg" alt="Skiing moguls"></td>
  </tr>
  <tr>
    <td><img src="images/tree-skiing.jpg" alt="Skiing between the trees"></td>
    <td><img src="images/gondola.jpg" alt="A gondola above the trees"></td>
  </tr>
  <tr>
    <td><img src="images/lift-line.jpg" alt="Lines merging into rows of four at a chairlift"></td>
    <td><img src="images/ski-patrol.jpg" alt="A patroller bringing a toboggan down a run"></td>
  </tr>
</table>

## What's in it

- Tracks are saved when you quit. They stay until you clear them in the menu.
- Moguls aren't modeled into the terrain. They build up on ungroomed runs where people keep turning.
- Powder, corduroy and packed snow all ski differently. You choose how deep the powder is, from 20 to 120 cm.
- Spins, flips, four grabs and four style moves, and two terrain parks with jumps, rails and boxes.
- Watch your last run again with rewind and slow motion, see your line on the mountain, and save the runs you like.
- First chair: be first in line at 9:00 on fresh snow, and ski one whole day until 4:00.
- Ski with up to three friends on the same mountain, over the internet or at home.
- 17 runs, 4 glades, 6 chairlifts and 2 gondolas, with about 1,180 m (3,870 ft) of vertical.
- Up to 1,200 other skiers who wait in line, ride the lifts, look for fresh snow, run into each other and leave their own tracks. You can also turn them off.
- Sun, overcast or flat light.
- Falls are simulated. Crash hard enough and you lose a ski and have to go get it.
- Pick your skier, hair and the colors of your outfit.
- Set how tracked out the mountain is before you start, from fresh snow to fully skied out.

<p align="center"><img src="images/trail-map.jpg" alt="Trail map" width="60%"></p>

## New in 1.4

New in 1.4.8: new cliff rock, a calmer camera in moguls, clearer lift rides with friends and lift cables that cast a shadow. To ski together, everyone needs 1.4.8.

New in 1.4.7: instant replay, a page where you can practice every trick, a guided first run, camera and controller settings, and an easier way to find your friends.

New in 1.4.2: a **Tracked out** slider, rails and boxes, a large terrain park, snow ramps at the top of every lift, and a much smaller download.

Since 1.4:

- Ski with friends, up to four of you on one mountain
- Grabs, style moves, faster spins and flips, and a terrain park
- First chair, a whole day on the mountain in two hours
- Choose the snow depth and the weather
- Softer landings in powder, wobbly ones when you come down crooked, and more natural falls
- West Bowl is a real bowl: wide open and steeper
- Two arrival lodges with roads and parked cars
- Skip most of a lift ride by holding a button
- A calmer first person view with your hands and poles in it
- New boots, bindings and clothes that move in the wind
- A redrawn trail map, and signs where you get off the lifts

<table>
  <tr>
    <td width="50%"><img src="images/replay.jpg" alt="The replay with the line of a run in the colors of its speed, and its numbers"></td>
    <td width="50%"><img src="images/arrival-lodge.jpg" alt="An arrival lodge with lit rooms behind a glass front"></td>
  </tr>
  <tr>
    <td>Your line in the colors of your speed, with the numbers of the run.</td>
    <td>Skiers walk out of two new lodges at the bottom.</td>
  </tr>
</table>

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
| Grab a ski | In the air, LB and right stick | In the air, 1 to 4 |
| Style moves | In the air, RB and right stick | In the air, 5 to 8 |
| Look around | Right stick | Drag the mouse |
| Get on a lift | B | E |
| Skip most of a lift ride | Hold A | Hold Space |
| Replay your last run | D-pad left | B |
| Trail map | View | Tab |
| Change camera | X | C |
| Free camera | D-pad up | V |
| Back to the top | Hold Y | Hold R |
| Pause | Menu | Esc |

## Ski with friends

This is new, so expect some rough edges. It has worked between two homes.

1. One of you chooses **Game modes**, **Ski with friends** and **Open a mountain** in the menu, and sends the invite to the others.
2. The others copy the invite, open the same page and choose **Join a friend**.

Everyone needs the same version of the game. The mountain starts clean, has no other skiers and isn't saved. Your own tracks stay as they are.

The invite holds the internet address of the home it comes from, so only send it to people you know. Some home routers won't let friends in. If yours doesn't, let someone else open the mountain, or forward UDP port 27015 to your PC in the router's settings.

[Tailscale](https://tailscale.com) should be an easier way that needs no port forwarding, but we haven't tried it. Everyone installs it and joins the same network. Whoever opens the mountain sends their Tailscale address, which starts with 100. The others copy only that address, open the **Ski with friends** page and paste it at **Join a friend**.

## Requirements

- Windows 10 or 11, 64-bit (tested on Windows 11)
- A separate graphics card with Direct3D 12 or Vulkan support and an up-to-date driver
- About 4 GB of free memory
- About 200 MB of disk space, and up to 600 MB more if you use the Tracked out slider
- An Xbox-style controller, or keyboard and mouse

It's made on an RTX 4080 Super. Version 1.1 also ran on an RTX 3080 and an RX 9070 XT, but Medium was slow on those. The minimum card isn't known yet. Graphics built into the processor were too slow. If the game runs slowly, try Low graphics and fewer skiers.

## Install

1. Download the zip from the [latest release](https://github.com/noah-johnson/ski-game/releases/latest).
2. Right-click it and choose **Extract All**. Don't start the game from inside the zip.
3. Open the `Ski 1.4.8` folder and run `Ski.exe`. Keep all the files together.

If it doesn't start, crashes, shows a broken picture or runs much slower than an older version, install the newest graphics driver. If that doesn't help, add `--rendering-driver vulkan` to the target of a shortcut to `Ski.exe`. The steps are in the Read me that comes with the game.

If Windows says "Windows protected your PC", that's because the game isn't signed. Click **More info**, then **Run anyway**.

To update, delete the old game folder and extract the new one. Your settings are kept in `%APPDATA%\Ski`, so they stay. To remove the game, delete both folders.

Found a bug? [Open an issue](https://github.com/noah-johnson/ski-game/issues) and include your graphics card, processor and the game version.

## Credits

Made by [Noah](https://github.com/noah-johnson) using Claude, in [Godot](https://godotengine.org).

The terrain is based on real elevation data, made steeper. 3DEP data courtesy of the U.S. Geological Survey. The runs, lifts and names are made up.

Lift station sounds from a [recording](https://freesound.org/s/631815/) by Dan_AudioFile ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), edited.

Fonts: TeX Gyre Heros by B. Jackowski and J. M. Nowacki (GUST Font License) and Barlow Condensed by Jeremy Tribby (SIL Open Font License).
