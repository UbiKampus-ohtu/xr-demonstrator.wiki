# Tutorials

## Table of contents
* [Table of contents](#Table-of-contents)
  * [EventManagerin käyttö napeilla](#EventManagerin-käyttö-napeilla)

## EventManagerin käyttö napeilla

<p>
<img align="right" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_layout.jpg"  height="400" />

Aluksi lisää sceneen kriittiset komponentit, **World** ja **LocalPlayer**. *World* alustaa *EventManager* ja *NetworkManager* singletonit, sekä post-process pipelinen, kun taas *LocalPlayer* toimii käyttäjän rajapintana peliympäristössä.

Tämän jälkeen lisää sceneen lattia, jonka päälle pelaaja voi pudota ja jonkinlainen seinä. Seinään kiinnitetään kolme nappi-prefabia *Prefabs/PushButtons* kansiosta. 1,3-1,7m on hyvä korkeus käytettävyyden kannalta. Seinä ei ole välttämätön, mutta helpottaa nappien käyttöä (koska isompi collider johon käsi voi snäpätä)

Lisää sceneen vielä lopuksi kaksi *Light/Point Light* objektia, ja lisää lamppuobjekteihin skriptakomponentti *Debug/LightSwitch*
</p>
<br/><br/>
<p>
<img align="left" margin-top="10px" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_button_component.jpg"  height="400" />

Nimeä nappien Button-komponentteihin event nameksi "debug_room_lights", ja button nameiksi 0, 1 ja tyhjä string. Button triggeröi EventManagerissa callbackin tunnisteilla "debug_room_lights pressed" ja "debug_room_lights released", kun nappi painautuu alas ja kun se palautuu normiasentoon. Callbackille välitetään button name parametrina, mitä voi käyttää tapahtumien haarauttamiseen.
</p>

<br/><br/>

<p>
<img align="right" src="https://media.githubusercontent.com/media/UbiKampus-ohtu/xr-demonstrator/main/.docimgs/eventmanager_tutorial_lightswitch_component.jpg"  height="400" />

Lopuksi nimeä lamppujen Light Switch-komponentteihin event nameksi "debug_room_lights", ja light-id:ksi 0 ja 1. Kun scenen laittaa pyörimään, nappi jonka button name on 0 aktivoi valon 0, nappi jonka button name on 1 aktivoi valon 1 ja nappi jonka button name on tyhjä aktivoi molemmat valot.
</p>

