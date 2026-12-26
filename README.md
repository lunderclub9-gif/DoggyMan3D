# DRAGONFALL
## RISE OF THE LAST WARRIOR

A third-person, offline single-player action RPG rebrand of the original Doggy Man 3D Unity project.

> **Project status:** The Unity Player Product Name and application identifiers are set to DRAGONFALL, the publisher display name is set to LUNDER, and the main-menu, credits and intro-cinematic title text has been rebranded. Original SEMPA/team attribution is retained. The game icon, splash artwork and remaining in-game branding still need replacement and visual review. No Unity build or runtime verification has been completed.

## About

A dragon destroys the hero's home, setting him on a dangerous path of revenge. Fight through six levels, manage health and stamina, collect items, overcome enemies and traps, and face the dragon.

The inherited game design includes intro and outro cinematics, gates, and a four-slot inventory. This project is intended to remain an **offline, single-player** experience; no multiplayer or always-online server is part of this rebrand.

![Gameplay](./doc/game_img_1.png)

See the [game guide](./doc/GAMEPLAY.md) for details on menus, levels, items, enemies, gates and screenshots.

## Download and play

No Dragonfall-branded public release is published yet. Do not treat upstream Doggy Man 3D builds as Dragonfall releases. A Windows build must be produced and tested from the rebranded Unity project before distribution.

## Controls

| Action | Keyboard and mouse |
| --- | --- |
| Move | WASD or arrow keys |
| Look | Mouse |
| Sprint | Left Shift |
| Attack | Left mouse button |
| Use inventory item | 1-4 |
| Pause | Escape |

The Android version uses on-screen controls. After exhausting stamina, release sprint and press it again once stamina has recovered.

On desktop, adjust mouse-look sensitivity under **Settings** in the main menu and select **Apply** to save and return to the menu. The setting is saved between sessions.

## Open the Unity project

1. Install **Unity 6000.3.8f1** through Unity Hub, including the build support module for each target platform you intend to build.
2. Clone or download this repository.
3. In Unity Hub, add the [Unity project folder](./DoggyMan3D) as an existing project and open it with that editor version.
4. Open [MainMenu.unity](./DoggyMan3D/Assets/Scenes/Menu/MainMenu.unity) and enter Play mode.

The first import can take some time. Keep Unity .meta files with their assets when moving or renaming them so scene and prefab references remain intact.

Gameplay uses a separate post-processing profile from the menu and cinematics. On Android, gameplay uses FXAA, fast bloom and disables screen-space ambient occlusion; baked ambient occlusion remains in the lightmaps.

## Build from source

In Unity, open **File > Build Profiles**, choose the target platform and switch to it if necessary, then build. The enabled scenes and their order are recorded in [EditorBuildSettings.asset](./DoggyMan3D/ProjectSettings/EditorBuildSettings.asset). Android builds also require the Android build support module and its SDK/NDK and JDK dependencies.

Before creating a commercial Windows release, update and verify the Unity Player Product Name, company metadata, application icon, splash screen, title/menu UI, in-game branding and build output name. Do not rename or move Unity assets outside Unity without preserving their .meta files and references.

## Saved games

Start a new game from the main menu or choose an existing save under **Load Game**. Progress is saved when a game is created and when advancing to the next level.

Saves are stored under Unity's Application.persistentDataPath, which varies by platform. Existing saves remain usable; separate games can use the same player name. The inventory is cleared when starting or restarting a level.

## Commercial-use and asset rights

The [MIT License](./LICENSE) applies only to the original game source code and Unity project configuration authored by the original copyright holders. It requires preservation of the copyright and permission notice in copies or substantial portions of that software.

**The MIT license in this repository does not grant rights to game assets** such as models, animations, textures, audio, or third-party code and packages. The project contains team-created and third-party materials, including Unity Asset Store and Freesound assets. Their individual licenses and permissions must be checked and documented before commercial redistribution or sale on Steam. Do not assume that an asset is commercially reusable merely because it is present in the repository.

## Original project attribution

This project is derived from **Doggy Man 3D**, originally created by the SEMPA team as a university project: [0xMartin](https://github.com/0xMartin), [eobadalova](https://github.com/eobadalova), and [PaulieBossCZ](https://github.com/PaulieBossCZ).

The original copyright and MIT notice are retained in [LICENSE](./LICENSE). This rebrand does not claim authorship of the original game code or third-party assets.
