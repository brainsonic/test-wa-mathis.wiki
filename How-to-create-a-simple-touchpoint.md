## 1. How to create a simple touchpoint

### Class Dialog : Allow you to create a touchpoint with just a popup 


```javascript

class Dialog extends Interaction {
    constructor(_layer, _message, _dialog, _object, _category_tracker, _type_tracker, _name_tracker) {
      super(_layer, _message, _category_tracker, _type_tracker, _name_tracker);
}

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
 "Pnjs/pnj2" : string => Layer where you can interact that you have set in Tiled

<img width="1020" alt="Capture d’écran 2024-01-31 à 12 39 08" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/01c75d94-dd42-405b-a32e-8bd89c178834">


 "Appuyez sur espace pour discuter avec le Capitaine !" : string => Text when you are in the layer

<img width="1176" alt="Capture d’écran 2024-01-31 à 12 42 43" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/cc57ac2c-4a35-47c5-b1d6-9311e8a3ffc0">


 "textCaptain" : array[string] (Each index is a page of the popup, it's to avoid a long text in one popup) => Text that will be display in the popup

<img width="835" alt="Capture d’écran 2024-01-31 à 11 52 40" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/a4f2c481-085e-4995-98b8-989485916a28">


 "pnj2text" => Place that the popup will be displayed -> create with blue rectangle in the tiled and name it

<img width="1094" alt="Capture d’écran 2024-01-31 à 12 36 50" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/65d0427c-f7ee-4865-a9c5-39dd30e895b9">


 "interact" => Category of the tracker (here it's an interaction)

 "PNJ" => Type of the tracker (here it's an interaction with a PNJ)

 "PNJ_Capitaine" => Name of the tracker (here the tracker is the PNJ captain)

***
### Class Modal : Allow you to create a touchpoint with a modal
```javascript

class Modal extends Interaction {
    constructor(_layer, _message, _modal, _position, _category_tracker, _type_tracker, _name_tracker) {
      super(_layer, _message, _category_tracker, _type_tracker, _name_tracker);
    }
}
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


***
### Class PopUpVideo : Allow you to create a touchpoint with a popup then the modal who appears

```javascript
class PopUpVideo extends Dialog {
    constructor(_layer, _message, _dialog, _object, _video, _category_tracker, _type_tracker, _name_tracker) {
      super(_layer, _message, _dialog, _object, _category_tracker, _type_tracker, _name_tracker);
    }
}

let ApprentiRobotVideo = new PopUpVideo(
  "Pnjs/MetierRoom/ApprentiRobot",
  "Appuyez sur espace pour regarder la vidéo !",
  [
    "Thomas est apprenti dans la robotique. Découvrez son métier en vidéo ! "
  ],
  "ApprentiRobot",
  apprentiRobotLink,
  "interact",
  "Video",
  "Video_Thomas"
)
```
  [ "Thomas est apprenti dans la robotique. Découvrez son métier en vidéo ! "  ] => Text in the Popup

  apprentiRobotLink => Link of the video

