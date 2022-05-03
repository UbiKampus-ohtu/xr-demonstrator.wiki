# Development ideas

## In this section
  * [Known problems/flaws in the system](#Known-problemsflaws-in-the-system)
  * [What did we already try, but what did't work](#What-did-we-already-try-but-what-didnt-work)
  * [Development ideas for the future](#Development-ideas-for-the-future)

## Known problems/flaws in the system

  * MQTT messages coming from the sensors etc is not unified. Requires additional parsing.
  * Currently it is possible to move in areas that one is not supposed to be able to move in.
  * VR mode works only in ListeningServer mode. The built-in XR initializer might cause the client to initialize itself in wrong order. The built-in initializer could be replaced with a manual solution, which would also make cross-platform building easier. The built-in XR initializer is extremely poorly documented, and rewriting it isn't a trivial task.
  * Building to different platforms requires manually toggling certain options in project settings.
  * VR only works when using Oculus SDK. OpenXR build executes and displays image in headset, but it cannot for some reason access transforms in headset/controllers.

## What did we already try, but what didn't work

  * Possibility of players to speak with each other. It might be possible to built it from scratch, but it would take time and not guaranteed to work. Best option would probably be to buy a some ready component to make talking possible. 
    * WebRTC seemed like a promising alternative, but it requires developing a separate signaling server to initiate p2p connections between users. It also might not be performant, once the users keep piling up
    * Workflow for adding voice support could be: record a timeslice of incoming audio to buffer -> compress buffer with opus -> network magic -> have an audiosource playing an audioclip on loop -> decompress the incoming packet -> replace the audioclip in the audiosource
  * Ability to show e.g. Empathic Building data in screens via Webview. Possible, but would require buying an existing asset or developing it independently.
    * Based on chromium. What happens when the asset is no longer updated? 

## Development ideas for the future

Below you’ll find some development ideas we came up with but didn’t have the time or resources to build. 
We also do admit that probably not all ideas are worth doing. 
* Unifying MQTT messages. Currently additional parsing needed to exploit data send by different sensor types.
* arxrbackend is redundant, and is currently just retransmitting MQTT messages to the server. Receiving MQTT messages directly to the server is both possible, and would simplify adding a new sensor
* Ability for players to create/select avatars and be identified by other users.
* Sound support, ability to talk to other users. Would make virtual meetings possible. Note that this was already investigated.
* Room reservation calendar visible to room tablets. Possibility to make room reservations e.g. via room tablets.
* Room temperature / air quality data -sensors to send data to the system and visualizing the data for users.
* Developing Narnia. Alternative spaces to choose from, eg. desert, jungle with different sound worlds. Guided meditation.
* More games (e.g. piñata, golf range, darts...) 
* Texturing furniture and other elements to create more realistic view.