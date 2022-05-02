# Developer Tutorials

## Instructions in this section
  * [How to update Unity scene?](#How-to-update-Unity-scene)
  * [How to add a new sensor?](#How-to-add-a-new-sensor)
  * [Testing the XR demonstrator: What kind of tests exists and how to add new ones?](#Testing-the-XR-demonstrator-What-kind-of-tests-exists-and-how-to-add-new-ones)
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

## How to add a new sensor?

## Testing the XR demonstrator: What kind of tests exists and how to add new ones?

## EventManagerin käyttö napeilla

<p align="center"><img src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_layout.jpg" /></p>


Aluksi lisää sceneen kriittiset komponentit, **World** ja **LocalPlayer**. *World* alustaa *EventManager* ja *NetworkManager* singletonit, sekä post-process pipelinen, kun taas *LocalPlayer* toimii käyttäjän rajapintana peliympäristössä.

Tämän jälkeen lisää sceneen lattia, jonka päälle pelaaja voi pudota ja jonkinlainen seinä. Seinään kiinnitetään kolme nappi-prefabia *Prefabs/PushButtons* kansiosta. 1,3-1,7m on hyvä korkeus käytettävyyden kannalta. Seinä ei ole välttämätön, mutta helpottaa nappien käyttöä (koska isompi collider johon käsi voi snäpätä)

Lisää sceneen vielä lopuksi kaksi *Light/Point Light* objektia, ja lisää lamppuobjekteihin skriptakomponentti *Debug/LightSwitch*

<p align="center"><img height="400" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_button_component.jpg"></p>

Nimeä nappien Button-komponentteihin event nameksi "debug_room_lights", ja button nameiksi 0, 1 ja tyhjä string. Button triggeröi EventManagerissa callbackin tunnisteilla "debug_room_lights pressed" ja "debug_room_lights released", kun nappi painautuu alas ja kun se palautuu normiasentoon. Callbackille välitetään button name parametrina, mitä voi käyttää tapahtumien haarauttamiseen.  

<p align="center"><img height="400" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_lightswitch_component.jpg"></p>

Lopuksi nimeä lamppujen Light Switch-komponentteihin event nameksi "debug_room_lights", ja light-id:ksi 0 ja 1. Kun scenen laittaa pyörimään, nappi jonka button name on 0 aktivoi valon 0, nappi jonka button name on 1 aktivoi valon 1 ja nappi jonka button name on tyhjä aktivoi molemmat valot.

## Uusien nappiprefabien lisääminen

todo