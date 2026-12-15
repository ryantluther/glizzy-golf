# Glizzy Golf

Free golf simulator for Windows: real courses, a driving range, and launch monitor support.

## Download

**[Download the installer (GlizzyGolf-Setup.exe)](https://github.com/ryantluther/glizzy-golf/releases/latest/download/GlizzyGolf-Setup.exe)**, about 1.5 GB.

No installer wanted? Get **[GlizzyGolf-Windows.zip](https://github.com/ryantluther/glizzy-golf/releases/latest/download/GlizzyGolf-Windows.zip)**, unzip it anywhere and run `Glizzy Golf.exe`.

Every version is on the [Releases page](https://github.com/ryantluther/glizzy-golf/releases).

## Install

1. Run `GlizzyGolf-Setup.exe`. It installs just for you and doesn't need administrator rights.
2. **Windows may say "Windows protected your PC".** The game isn't code-signed yet. Click **More info**, then **Run anyway**.
3. If Windows asks to let Microsoft Visual C++ make changes, click **Yes**. The game needs it, and the installer adds it only when your PC lacks it.
4. Start **Glizzy Golf** from the Start menu or the desktop.

You don't need Python, Unreal Engine or anything else installed.

## Requirements

- Windows 10 or 11, 64-bit
- A graphics card with DirectX 12: GTX 1660 Super or better recommended; 6 GB of video memory or more
- 16 GB of memory
- 10 GB of free disk for the game and a few courses; building a course wants 30 GB free while it downloads map data
- Internet to download courses and to build new ones

## Launch monitors

Glizzy Golf takes shots over the GSPro Open Connect protocol on port 921, which most launch monitors' connector apps speak. Pick **Connect a launch monitor** on the home page for steps. Setup guides: [lastminuteglizzy.com/glizzygolf](https://lastminuteglizzy.com/glizzygolf). No launch monitor? Hit shots with the keyboard.

## Courses

- **Augusta National** comes with the game.
- **Get more courses**, on the home page's course library, downloads the others for free.
- **Build a new course**: type a course's name and the game builds it from public maps and satellite photos, usually in a few minutes. Built courses show the real terrain, the satellite photo and trees.

## Updating

When a new version is out, the home page shows a button to get it. Run the new installer over the old one; your courses, scores and settings are kept.

## Uninstalling

Windows Settings > Apps > Glizzy Golf > Uninstall. Your scores and courses stay in `Documents\GlizzyGolf` and `%APPDATA%\GlizzyGolf`; delete those folders too to remove everything.

## Problems

Open an [issue](https://github.com/ryantluther/glizzy-golf/issues) with what happened. The game's log is in `%LOCALAPPDATA%\Programs\Glizzy Golf\Game\PebbleTest\Saved\Logs`.

## Credits

- Map data (c) [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL.
- Land cover: ESA WorldCover (c) ESA, CC BY 4.0. Imagery: Copernicus Sentinel-2 data; USDA NAIP; elevation from USGS 3DEP, Natural Resources Canada HRDEM and Copernicus GLO-30.
- Built with Unreal Engine. Unreal(R) is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal(R) Engine, Copyright 1998-2026, Epic Games, Inc. All rights reserved.
- Course names belong to their owners; Glizzy Golf isn't affiliated with or endorsed by any course.

Glizzy Golf is free. The game's source isn't public.
