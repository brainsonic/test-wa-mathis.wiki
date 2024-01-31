# Welcome to the test-wa-mathis

## 1. How to create a simple touchpoint

### Class Dialog : Allow you to create a touchpoint with just a popup 

```javascript
let Captain = new Dialog(
   "Pnjs/pnj2", 
   "Appuyez sur espace pour discuter avec le Capitaine !",
   textCaptain,
   "pnj2text",
   "interact",
   "PNJ",
   "PNJ_Capitaine"
 );
```
 "Pnjs/pnj2" => Layer where you can interact that you have set in Tiled

 "Appuyez sur espace pour discuter avec le Capitaine !" => Text when you are in the layer

 "textCaptain" => Text that will be display in the popup

 "pnj2text" => Place that the popup will be displayed

 "interact" => Category of the tracker (here it's an interaction)

 "PNJ" => Type of the tracker (here it's an interaction with a PNJ)

 "PNJ_Capitaine" => Name of the tracker (here the tracker is the PNJ captain)

<img width="835" alt="Capture d’écran 2024-01-31 à 11 52 40" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/a4f2c481-085e-4995-98b8-989485916a28">


***
### Class Modal : Allow you to create a touchpoint with a
```javascript
let Vidéo = new Modal(
  "Zones/Vidéo",
  "Appuyez sur espace pour regarder la vidéo !",
  linkVideo,
  "center",
  "interact",
  "Video",
  "Video_Salle_Conf"
);
```
"Zones/Vidéo" => Same

"Appuyez sur espace pour regarder la vidéo !" => Same
 
linkVideo => Link where the modal goes

"center" => Modal position when you open

"interact" => Tracker_category

"Video" => Tracker_type

"Video_Salle_Conf" => Tracker_name

<img width="1496" alt="Capture d’écran 2024-01-31 à 12 09 55" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/f7d487e3-c951-428f-b00b-7cdb8723a61c">


