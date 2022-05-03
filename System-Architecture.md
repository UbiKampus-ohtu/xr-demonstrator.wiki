# System Architecture

## Descriptions in this section
  * [File structure](#File-structure)
  * [Server](#Server)
  * [Assemblies](#Assemblies)
  * [Scene structure](#Scene-structure)
  * [Classes](#Classes)

## File structure
* `Assets`, the actual project
  * `Scripts`, Codebase. For more in-depth explanation, check [Assemblies](#Assemblies)
  * `Prefabs`, Reusable GameObject instances, divided into subfolders based on context
    * `Furniture`
    * `Handles`
    * `Minigames`
    * `Players`, Player and the prefabs it depends on
    * `PushButtons`
    * `RoomOccupancyDisplay`
    * `Rooms`
    * `Whiteboard`
  * `Resources`, Resources that need to be accessed mid-runtime
    * `Prefabs`, Mostly contains sensors instantiated by code
    * `Materials`, Contains materials for decals
  * `Models`, Contains imported models. Some model folders also have separate materials and textures here, but only if they are only used by said model
  * `Scenes`, All the scenes used by the application
  * `Tests`, Tests should be places here
    * `Playmode`, Current playmode tests
  * `Animators`, Contains animator controllers for various armatures
  * `Materials`, General use materials. 
  * `Mirror`, Imported Mirror dependency. Dependencies from the asset store are imported to Assets, instead of packages.
  * `Fonts`
  * `Sounds`
* `Packages`, external project dependencies

## Server
Instructions related to the server can be found [here](https://github.com/UbiKampus-ohtu/arxrbackend/blob/master/documentation/architecture.md)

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
![image depicting assembly relations](https://github.com/UbiKampus-ohtu/xr-demonstrator/blob/main/.docimgs/assembly_relations.PNG?raw=true)

## Scene structure
* `Scene`
  * `Level prefab` Contains level geometry, colliders etc.
  * `World prefab` Root for management singletons and game initializers
  * `Viewport prefab` Default camera when launching the game. Replaced with player viewport when the game initializes.
  * `Spawns` Root for player spawn locations, and network synced objects.
  * `Level Props` Root for scene specific objects
    * `Sections` Root for level segment prefabs. Each prefab contains all the rooms and furniture of the section.
      * `EmployeeHall prefab`
      * `MiddleHall prefab`
      * `StudentsHall prefab`
      * `NamedRooms prefab`
      * `Narnia prefab`
    * `Displays` Root for occupancy boards (another way to view the motion sensor icons)
    * `BigDisplay` Root for hallway monitor, displays top-down view from the scene
    * `lamps` Root for lamps
  * `TopDownView` Camera for hallway monitor

NamedRooms is the most dynamic of the sections, while the other sections are static. Structure of NamedRooms prefab: 
  * `NamedRooms` Root
    * `Kotlin` Room
      * `RoomWindowLabel` Displays the name of the room in the window. Name changed on runtime by room script.
      * `RoomRoofLabel` Displays the name of the room for the hallway monitor. Name changed on runtime by room script.
      * `MotionSensor` Spawned on runtime, controlled by motion sensor messages.
      * `UI label` Spawned on runtime.
      * `Curtain` Spawned on runtime, controlled by room reservations. There can be more than one. Defined with RoomEditor gizmo.
      * `Door` Spawned on runtime, controlled by room reservations. There can be more than one. Defined with RoomEditor gizmo.
      * furniture
    * ... rest of the rooms here
    * `Idris` final room

## Classes

### Management
* `EventManager`, message broker singleton that is used by pretty much everything in this project. Facilitates inter-object communication. check [here](https://github.com/UbiKampus-ohtu/xr-demonstrator/wiki/Developer-tutorials#eventmanagerin-k%C3%A4ytt%C3%B6-napeilla) for more in-depth explanation. 
* `MQTTManager`, another message broker singleton. Listens port 9000 for messages from arxrbackend, messages are retransmitted by EventManager.
* `MQTTDataTypes`, serialization classes for parsing mqttmessages
* `DecalGenerator` creates a circular buffer of quads. Each quad maps to the same material with the UV spanning the whole quad. This can be used to spawn semi-permanent flat markings in game world. Should not be used on it's own, but through **DecalManager**
* `DecalManager`, singleton for managing multiple decal generators. It's public static **addDecal** method takes in a material name (expected to be found in Resources/Materials/), position and a rotation for spawning the decal quad. Initializes a single DecalGenerator for each material.

### World
* `XRDemoLauncher`, should be the first script component that the scene runs when it loads. Takes in command line arguments and initializes active NetworkManager instance, which initializes rest of the scene.

### Inputs
* `MovementActions`, automatically generated class (Check MovementActions.inputactions in the same folder) that handles reading inputs
* `XRInputs`, reads XRInputs
* `XRDependant`, if assigned to an object, the object is destroyed if the game is not in XR mode
* `DebouncableTrigger`, reads analog values and reads a holding input as a single input (press -> hold -> release -> press = 2 keypresses, instead of a billion).

### Player/Hand
* `GenericHand`, initializes the player hand (left or right), controls the hand animator and can be used to set hand transform.
* `HandController`, reads player inputs, sets the hand transform (if XR) and sets the correct context in **HandContext** based on user inputs. Current hand contextes are grabbing, which grabs pickable objects and snapping, which snaps the hand to the nearest collidable surface if it's near enough.
* `HandContext`, does the actual logistics of snapping and grabbing.

### Player/Movement
* `Movement`, a controller class, that moves the player using **Translate**, **Turn** and **Tilt** components.
* `PlayerMovement`, initializes player movement (checks if the game is in XR mode, also prevents local player from controlling external players), reads user inputs, and controls movement class.
* `Tilt`, a component for tilting a game object (rotation around x-axis). Somewhat overtly modular way of doing things, but makes managing both flatscreen and XR versions for the same player object easier.
* `Turn`, a component for turning a game object (rotation around y-axis).
* `Translate`, a component for moving a game object, using a [CharacterController](https://docs.unity3d.com/ScriptReference/CharacterController.html)(=physics free movement with collisions).
* `PlayerSettings`, a class template for player settings. Inherits from [ScriptableObject](https://docs.unity3d.com/Manual/class-ScriptableObject.html)
* `Teleportation`, a component for managing both the teleportation (moving the player far away instantly) and the teleportation handle (where it can be places etc.). Still uses CharacterController for teleportation, meaning it can't pass obstacles (intended).
* `TeleporterHandle`, logic for controlling the TeleporterHandle prefabs animator 
* `PlayerPortal`, a component for teleporting the player absolutely anywhere. Handles portaling logistics on player end and works in conjunction with the **Portal** class.

### Player/Interactables
* `Button`, class for facilitating button mechanics, check [here](https://github.com/UbiKampus-ohtu/xr-demonstrator/wiki/Developer-tutorials#eventmanagerin-k%C3%A4ytt%C3%B6-napeilla) for more in-depth explanation.
* `Pickup`, gameobjects that have this class can be picked up with hands.
* `Portal`, links to another portal, used by PlayerPortal class to facilitate portal movement.
* `WhiteBoard`, has public methods for drawing to the rendertexture of it's gameobject's meshrenderer's material.
* `WhiteBoardPen`, tries to find WhiteBoard component from "UI" layer at a set distance. If it finds, it uses the WhiteBoard to draw on the object

### Player/Misc
* `LocalPlayerInitializer`, disables player menu if the player is not local (=network controlled player)
* `PlayerMenu`, class for player menu

### Room
* `Room`, initializes room: spawns sensors, listens for events and controls door and curtain animators. Also handles SyncVars that synchronize server-side **EventManager** events with other clients. One of the entrypoints for adding a new room specific sensor.
* `RoomLabelBillboardSpawner`, spawns RoomLabelBillboard prefab and initializes it. Could be refactored into a general use class.
* `RoomMotionSensorSpawner`, spawns RoomStatusIcon prefab.
* `RoomNetworkListener`, only run on server-side. Listens MQTTManager for events, then retransmits them to EventManager if they have an effect. One of the entrypoints for adding a new room specific sensor.
* `RoomWindowLabel`, checks the Room GameObject for objects with the "Label" tag. For each hit, it tries to change a TextMesh component's text value to the room name. Automatically sets the window and roof labels to display the correct room name in the scene (on scene launch).
* `Debug/RoomEditor`, editor code for quickly editing **Room** public parameters using inspector gizmos. Prevents Room from being it's own assembly due to circular dependency, **should be fixed**. Doesn't support undo, **should also be fixed**.

### SensorDisplay
* `Tablet`, assigned to a Tablet prefab. Listens to **EventManager** for "room reserved" messages, changes the tablets color from grey to red based on reservation status.
* `RoomStatusIcon`, assigned to a RoomStatusIcon prefab. Listens to **EventManager** for "room motionSensor" messages, sets icon color/light intensity to max on each trigger, which quickly degrades based on time. Uses **ChangeEmission** for degrading emission effect.

### Minigames/Nopeustesti
* `Nopeustesti`, recreation of [Nopeustesti](http://kair.us/projects/nopeustesti/index.html) and a platform for testing Button/EventManager logic
* `SegmentDisplay`, logic for driving a [segmented display](https://en.wikipedia.org/wiki/Seven-segment_display)
* `SegmentDisplaySegment`, logic for driving a single segment of a segmented display. Controls a multi-object mesh which each segment being a separate object. A dictionary determines which segments have to be active to display a number, could be used to show letters as well, but requires a lot of tedious work to do this.

### Utils
* `ChangeEmission`, component for a degrading emission. When triggered, it will raise the emission value of a GameObject's main material to max, then degrades it over time (the time this takes can be modified real-time).
* `CoroutineUtils`, currently consists of WaitForFrames IEnumerator. Works like the stock WaitForSeconds (except it uses drawn frames instead of seconds for yielding) method and can be used for yielding. Currently only used in tests.

### Utils/ColliderGenerator
* `CollidersList`, struct for parsing collider json, coming from [https://github.com/UbiKampus-ohtu/blender-collider-exporter](https://github.com/UbiKampus-ohtu/blender-collider-exporter)
* `Colliders`, substruct for parsing parts of the same json
* `CreateBoxColliders`, parses data coming from exported [colliders list](https://github.com/UbiKampus-ohtu/blender-collider-exporter) that contains positions and sizes of bounding boxes for should-be non-passable objects. Creates box-colliders based on this data. Data exported from [building_geometry.blend](https://github.com/UbiKampus-ohtu/asset-repository/tree/main/building).

### Utils/Debug
* `ConsoleToGUI`, a singleton for debugging. Has a static Log method that works the same way Debug.Log works. Rarely used, but useful for debugging builds

### Effects
* `FootPrintSpawner`, if added to a GameObject, the GameObject will spawn footprints after every 0.5 units of movement (0.5 meters). Uses **DecalManager**
