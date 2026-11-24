# MEModKit instructions

## Install

1. Make sure that the game folder contains the Steam exe `Binaries\MirrorsEdge.exe`, or the Softsound "Unlocked" exe `Binaries\MirrorsEdge_Unlocked.exe`. The installer uses the Unlocked exe when it exists. It does not change either exe.
2. Close the Mirror's Edge editor.
3. Copy all MEModKit files into the game folder. The game folder contains `Binaries` and `TdGame`.
4. Run `Install.bat` in the game folder.
5. Read the output. Each step must show no `ERROR` line.

The installer does these tasks:

- It makes `Binaries\MirrorsEdge_Patched.exe` with the patcher, if the package contains the patcher.
- It copies `CustomStretches.u` and makes a stub `PX_GlassEffects.upk` in `TdGame\CookedPC`, if they are missing. The script compiler needs them.
- It adds `+ModPackages=ME1XImport` to `TdGame\Config\DefaultEditor.ini`. The backup is `DefaultEditor.ini.bak_memodkit`.
- It copies `ME1XImport.u` to `Documents\EA Games\Mirror's Edge\TdGame\Unpublished\CookedPC\Script`.

## Start the editor

1. If the patched exe came from the Steam exe, start Steam first. The Steam exe has the Steam DRM, and the patched copy keeps it.
2. Open a command prompt in the `Binaries` folder.
3. Type `MirrorsEdge_Patched.exe editor` and push Enter.

`me1x_hook.dll` must stay in `Binaries`. The patched exe does not start without it.

## Import a mesh from Blender

1. Export the mesh from Blender as a `.mems` file.
2. To set materials, put `<file>.mems.materials.json` next to the `.mems` file. Example: `{"materials": ["B_C_05.M_C_05_Storefront", "B_C_05.M_C_05_Facade"]}`.
3. In the editor, select File > Import, then select the `.mems` file.
4. Type the package and the name of the mesh.
5. To get player collision, set `bBuildCollision`. Leave the `UseSimple...Collision` boxes of the mesh clear.
6. Click OK. The editor log shows one `ME1X: import` line for the mesh.

## Edit a mesh in Blender

1. If Blender is not in the Steam folder, set its path in `Binaries\MEModKit.ini`:
   ```ini
   [Blender]
   Exe=C:\Program Files\Blender Foundation\Blender 4.2\blender.exe
   ```
2. Right-click a static mesh in the generic browser, or a StaticMeshActor in a level viewport.
3. Click **Edit Mesh in Blender**. For a level actor, you can also click **Edit Mesh in Blender (with surroundings)**.
4. Edit the mesh in Blender.
5. Click **Update Mesh** in the 3D view header. The editor updates the mesh in about 1 second.

A level actor gets its own copy of the mesh in `<Map>_content.upk`, next to the map file. Save the map to keep the actor change. After an MEModKit update, close Blender, so that it loads the new addon.

## Bake a material node to a texture

The bake renders the network of one material node into a 2D texture (`Texture2D`). Then it adds a TextureSample node that samples the texture.

1. Open the material in the material editor.
2. Start the bake in one of two ways:
   - Right-click the node, then click **Bake to Texture...**.
   - Drag a line from an output pin of the node and release it on empty space. In the search window, click **Sampler2D from Bake...** above the search field. This bakes only the channels of that output.
3. In the dialog, type the package, the group and the name of the texture. If the package of the material is cooked, use an uncooked package, for example `MyPackage`.
4. Set the options:
   - **Resolution**: `Auto` uses the largest texture of the network.
   - **RangeMode**: `NormalizeWithMultiply` keeps values above 1 with a Multiply node. `Clamp` maps `ClampMin` to `ClampMax` into 0 to 1.
   - **bNormalMap**: set it for a normal map. The bake sets it for a TextureSample with a normal map texture.
   - Compression, color and sampling: the same settings as the texture properties.
5. Click OK. The texture appears in the generic browser. The new nodes appear at the end of the line, or above the node.
6. Save the package of the texture.

Ctrl+Z removes the new nodes. It does not remove the texture.

Nodes that need mesh data give no useful image: VertexColor, WorldPosition, ScreenPosition, CameraVector, LightVector, ReflectionVector, SceneTexture, DestColor, DestDepth and PixelDepth. A TextureCoordinate with `CoordinateIndex` above 0 also gives no data.

## Bake the lighting of selected actors

1. Select the static mesh actors and BSP surfaces to bake.
2. Start the distributed external bake, with "selected only" set.
3. Do not change the selection until the import is complete.
4. Examine the result. The other actors keep their lighting.
5. Save the map.

If you changed the geometry or the UVs of a mesh at the same light map resolution, or changed the lights, do a full build. A partial bake keeps the old light map of that mesh.

## Compile your own scripts

1. Put the sources in `TdGame\Src\<Package>\Classes\`.
2. Add `+ModPackages=<Package>` to `[ModPackages]` in `TdGame\Config\DefaultEditor.ini`. Do not put the new line last in the section. The editor ignores the last entry.
3. In `Binaries`, run `MirrorsEdge_Patched.exe make -nopause`.

`make` compiles all mod packages each time. A compile of a few small packages takes about 5 seconds.

## Cook a map

1. Put the map in `Documents\EA Games\Mirror's Edge\TdGame\Unpublished\CookedPC\`. A map in a linked folder cooks to nothing.
2. In `Binaries`, run `MirrorsEdge_Patched.exe cookpackages <MapName> -platform=PC`.
3. Find the output in `Documents\EA Games\Mirror's Edge\TdGame\Published\CookedPC\`.

## If the exe does not start

- Make sure that `Binaries\me1x_hook.dll` exists.
- Read `Binaries\me1x_hook.log`. Each hook writes one line at startup.

## Uninstall

1. Delete `Binaries\MirrorsEdge_Patched.exe` and `Binaries\me1x_hook.dll`.
2. Restore `TdGame\Config\DefaultEditor.ini` from `DefaultEditor.ini.bak_memodkit`.
3. Delete `ME1XImport.u` from `Documents\EA Games\Mirror's Edge\TdGame\Unpublished\CookedPC\Script`.
