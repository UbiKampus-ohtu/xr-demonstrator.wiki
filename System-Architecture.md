# System Architecture

## Descriptions in this section
  * [File structure](#File-structure)
  * [Server](#Server)
  * [Libraries](#Libraries)
  * [Scene structure](#Scene-structure)
  * [Classes](#Classes)

## File structure
## Server
blabalabaa

## Assemblies
The code, which can be found at path Assets/Scripts, is logically separated into folders, and [assembly definitions](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html). With assembly definitions, the project will be compiled into separate libraries. This also means, that code in an assembly can reference external code only, if it's manually added to assembly definition references. Assembly definitions reduce compilation time significantly, and promotes modularity in code.

Assemblies and subassemblies:
* `Effects` Controllers for DecalManager
* `Inputs` Classes for reading user inputs
* `Managers` Event broker singletons, for passing information undirectly between objects
* `Minigames/Nopeustesti` Minigame
* `Player/Hand` Classes for spawning and moving player hands
* `Player/Interactables` Classes for objects that player can manipulate
* `Player/Movement` Classes for moving the player
* `SensorDisplay` Classes for animating UI icons
* `Utils` Generally reusable code
* `Utils/ColliderGenerator` Class for generating box colliders in a scene, based on data [imported from blender.](https://github.com/UbiKampus-ohtu/blender-collider-exporter)
* `Utils/Debug` Debug classes
* `World` Contains XRDemoLauncher, which initializes and starts the game

External assemblies:
* `Unity.InputSystem` Unity's new input system that is set to replace the old one someday. Using this is more futureproof than using the stock system.
* `Mirror` [Package](https://mirror-networking.com/) responsible for networking

Uncontained assemblies:
* `Player/Misc` Placeholder menu for player & initialization code for local player
* `Room` Custom editor code prevents assembly definition, due to circular dependency
* `Tutorial` Example code for using EventManager

### Assembly relations
![image depicting assembly relations](https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/assembly_relations.PNG)

## Scene structure
blaalblaalb

## Classes
blaablaa