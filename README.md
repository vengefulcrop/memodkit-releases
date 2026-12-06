# MEModKit

MEModKit adds mod tools to the Mirror's Edge (2008) editor.

This repository holds the MEModKit releases and the public documentation. The source code is not public yet.

## Download

Get the newest version from [Releases](../../releases/latest). The editor checks this page at start and offers each new version. You can turn the check off in the MEModKit preferences.

## Install

1. Close the game and the editor.
2. Download the newest `setup.exe` from [Releases](../../releases/latest) and run it.
3. Choose the Mirror's Edge folder (the folder with `Binaries` and `TdGame`).
4. Start Steam, then start `Binaries\MirrorsEdge_Patched.exe editor`.

Setup does not change `MirrorsEdge.exe`. It makes a patched copy, and it keeps a backup of each game file that it replaces. To remove MEModKit, use **Apps and features**.

Manual install: unpack the zip into the game folder and run `Install.bat`. The full steps are in [docs/INSTRUCTIONS.md](docs/INSTRUCTIONS.md).

## Requirements

- Mirror's Edge for PC, Steam version. Other versions are not tested.
- Windows 10 or later.
- Blender 4.2 or later, for the Blender tools and the live link (optional).

## Features

- Compile your own UnrealScript packages with `make`, and cook maps with `cookpackages`.
- Import and export static meshes for Blender (`.mems`), with LODs and convex collision.
- Edit meshes in Blender with a live link, and start Play in Editor from Blender.
- Mesh editing tools in the editor.
- Lightmap tools: a UV check, a repack, and baking of selected actors.
- Material editor tools: node search, bake to texture, autosave.
- A dark theme for the editor.

## Credits

- **Softsound**: the original "Unlocked" Mirror's Edge exe. MEModKit is built on it, with permission.
- **corny**: MEModKit.

See [docs/CREDITS.md](docs/CREDITS.md).

Mirror's Edge is a trademark of Electronic Arts. Unreal Engine is a trademark of Epic Games. MEModKit is a fan project. EA, DICE and Epic Games do not support it.
