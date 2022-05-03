# Developer Tutorials

## Instructions in this section
  * [How to update Unity scene?](#How-to-update-Unity-scene)
  * [Adding a new sensor](#adding-a-new-sensor)
  * [Testing the XR demonstrator](#Testing-the-XR-demonstrator)
  * [How to use buttons in EventManager (in Finnish)](#EventManagerin-käyttö-napeilla)
  * [How to add new button Prefabs? (in Finnish)](#Uusien-nappiprefabien-lisääminen)

## How to update Unity scene?
**Adding a new asset**
In the Project tab choose or create a suitable folder for the new asset. Select the folder and right click the mouse inside the folder and choose “import new asset”. Different types of files might allow specifying preferences for that file. 

**Importing a new 3D model into the project**
Unity can handle different types of 3D models, but in this project type FBX has been used. To change a 3D model to the FBX type, open the 3D model in a 3D modelling software by either using the software that it was made by or by importing the different filetype to the modelling software you are using. After the aforementioned the model can be then exported as an FBX type file. After this the file can be imported to Unity as explained above. To make the models materials changeable inside Unity, choosing the “Materials” tab on the "Inspector” tab and changing the “Material Creation Mode” to “Standard (Legacy)”

**Making a prefab of an asset**
The root of the prefab should be an empty game object. An empty gameobject can be added to the scene by right clicking the hierarchy tab and pressing “create empty”. The empty gameobject should then be named in a descriptive manner. A prefab can contain many different gameobjects and logic attached to them. After the empty gameobject contains all the assets and logic it requires, it can then be dragged and dropped in the “Prefabs” folder. Then the prefab can be used when needed in the scene from the Prefab folder by dragging and dropping it to the scene.

**Moving prefabs in the scene**
When making changes to a prefab’s position, it should always be made to the root empty gameobject. This way the prefab’s position is always correct in the scene.

## Adding a new sensor

### Background
The flow for data coming from MQTT to clients is following:
[MQTTManager](https://github.com/UbiKampus-ohtu/xr-demonstrator/blob/main/Assets/Scripts/Managers/MQTTManager.cs) listens to port 9000 for incoming UDP packets, coming from a separate [MQTT listener](https://github.com/UbiKampus-ohtu/arxrbackend) process. The UDP packets should contain a retransmitted MQTT packet in following json format (utf-8): {topic, data}, in which **topic** contains the topic that the MQTT listener listens to, and **data** contains the actual received payload.

Once MQTTManager (a static singleton message broker, that other classes can subscribe to) receives a valid packet, it parses it. If it recognizes the type of the message, it executes each callback method that subsribes to the room name listed in the **topic**. The callback will be supplied with a simplified generic object that contains relevant data for processing the event.

Currently [RoomNetworkListener](https://github.com/UbiKampus-ohtu/xr-demonstrator/blob/main/Assets/Scripts/Room/RoomNetworkListener.cs)is the only class that listens to the MQTTManager. Each room has it's on instance of it, and each listener listens to just that room name. It's callback method validates the payloads supplied by the MQTTManager, and if valid, they pass the event to EventManager, which is a separate static singleton message broker.

The data is next processed in [Room](https://github.com/UbiKampus-ohtu/xr-demonstrator/blob/main/Assets/Scripts/Room/Room.cs), which listens to a "server {0} eventType" style message. This type of message is only listened to when the game is in server mode. When the callback associated with the message is triggered, the method does some internal (server-side) processing and calls a special SyncHook method (inherited from Mirror) which causes the event to propagate to each client. The SyncHook method will also trigger one last EventManager event, which causes the actual effect of the event.

### Actually adding a new sensor
* Add parsing support to the message structure in MQTTManager, parseMessage method. Existing parsing structs can be found in MQTTDataTypes.
  * Messages can also be parsed just based on topic's second handle, if the message doesn't contain any data
* Parse the payload in RoomNetworkListener, and trigger EventManager server event
* Listen to the new EventManager server event in Room's OnStartServer method, supply valid callback
* Add a new SyncHook variable that should change when server event triggers
* Add a method for changing the SyncHook (SyncHook variable only syncs, if it's changed with the method the variable was initialized with)
* Trigger the SyncHook changing method on server event trigger
* Send a generic EventManager event (like EventManager.trigger("octave motionSensor", "1")), which will have an effect in each client
* Listen to the event, check [How to use buttons in EventManager (in Finnish)](#EventManagerin-käyttö-napeilla) on how to animate the scene using the EventManager

## Testing the XR demonstrator
The game currently features only playmode tests, which basically mean E2E testing. Only some portions of the movement are being tested at the time of writing.

As the tests run in a separate assembly, to test a feature, the feature to be tested should also be isolated into it's own assembly. As the game only tests some portions of the player movement code, the current Playmode assembly only requires Movement and Utils assemblies to run properly. Playmode tests can run in the actual game scene, but it can run in a separate test scene as well (this has to be included in build).

The code should be sufficiently modularized to make testing easier. Using the movement tests as an example again, the player receives inputs using the PlayerMovement class, while the Movement class (controlled by PlayerMovement) does the actual moving of the player. This means that the player inputs don't have to be mocked, and the Movement class can be controlled directly. This is also useful when later implementing bots, recordings, network players etc.

To write new tests, the tests should be placed in a separate folder in Assets/Tests. The existing Playmode folder can be used, but if the new test accesses assemblies not referenced by the Playmode assembly definition, they should be added to it. Writing all the tests to the Playmode folder might sound tempting and is doable, but do keep mind that each assembly will compile to it's own dll. This means, that when the references in the assembly definition keep piling up the larger the resulting library will be and compiling it might take a long time. This affects only tests done in standalone-mode, tests executed with Test Runner -> Run won't be affected.

## EventManagerin käyttö napeilla

<p align="center"><img src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_layout.jpg" /></p>


Aluksi lisää sceneen kriittiset komponentit, **World** ja **LocalPlayer**. *World* alustaa *EventManager* ja *NetworkManager* singletonit, sekä post-process pipelinen, kun taas *LocalPlayer* toimii käyttäjän rajapintana peliympäristössä.

Tämän jälkeen lisää sceneen lattia, jonka päälle pelaaja voi pudota ja jonkinlainen seinä. Seinään kiinnitetään kolme nappi-prefabia *Prefabs/PushButtons* kansiosta. 1,3-1,7m on hyvä korkeus käytettävyyden kannalta. Seinä ei ole välttämätön, mutta helpottaa nappien käyttöä (koska isompi collider johon käsi voi snäpätä)

Lisää sceneen vielä lopuksi kaksi *Light/Point Light* objektia, ja lisää lamppuobjekteihin skriptakomponentti *Debug/LightSwitch*

<p align="center"><img height="400" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_button_component.jpg"></p>

Nimeä nappien Button-komponentteihin event nameksi "debug_room_lights", ja button nameiksi 0, 1 ja tyhjä string. Button triggeröi EventManagerissa callbackin tunnisteilla "debug_room_lights pressed" ja "debug_room_lights released", kun nappi painautuu alas ja kun se palautuu normiasentoon. Callbackille välitetään button name parametrina, mitä voi käyttää tapahtumien haarauttamiseen.  

<p align="center"><img height="400" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_lightswitch_component.jpg"></p>

Lopuksi nimeä lamppujen Light Switch-komponentteihin event nameksi "debug_room_lights", ja light-id:ksi 0 ja 1. Kun scenen laittaa pyörimään, nappi jonka button name on 0 aktivoi valon 0, nappi jonka button name on 1 aktivoi valon 1 ja nappi jonka button name on tyhjä aktivoi molemmat valot.
