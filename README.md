# Ore Finder (Fabric, Minecraft 26.3, client-side)

Draws glowing boxes through walls around deepslate emerald ore, deepslate coal ore and ancient debris (nearest 400, 32-block radius) and posts chat alerts for emerald and debris
`/orefinder` toggles it, `/orefinder reset` clears the found list.

## Get the jar (no installs)
1. Create a free GitHub account and a new empty repository.
2. Upload everything in this folder (including the hidden `.github` folder) to it.
3. Open the **Actions** tab -> "Build mod jar" -> wait ~3 minutes.
4. Open the finished run and download the **orefinder-jar** artifact. Unzip it: `orefinder-1.0.0.jar` is the mod.

## Install
Modrinth App: create a Fabric 26.3 profile -> add **Fabric API** from the content tab ->
drag `orefinder-1.0.0.jar` into the profile (or Add content -> From file).
Other launchers: put the jar and Fabric API in the `mods` folder.

## Publish on Modrinth (optional)
Create a project at modrinth.com, then upload the jar as a version:
game version 26.3, loader Fabric, environment Client, dependency Fabric API (required).

## Notes
- Boxes are drawn with a custom through-walls pipeline from the Fabric 26.3 docs. They are drawn in the
  *classic transparency* pass, so if boxes don't appear, set Graphics to Fast or Fancy (not Fabulous).
- If the game crashes on launch with a Mixin error, the vanilla method names changed: send me the crash log.
