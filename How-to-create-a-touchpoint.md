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
 _layer : string => Layer where you can interact that you have set in Tiled

<img width="1020" alt="Capture d’écran 2024-01-31 à 12 39 08" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/01c75d94-dd42-405b-a32e-8bd89c178834">


_message : string => Text when you are in the layer

<img width="1176" alt="Capture d’écran 2024-01-31 à 12 42 43" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/cc57ac2c-4a35-47c5-b1d6-9311e8a3ffc0">


_dialog : array[string] (Each index is a page of the popup, it's to avoid a long text in one popup) => Text that will be display in the popup

<img width="835" alt="Capture d’écran 2024-01-31 à 11 52 40" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/a4f2c481-085e-4995-98b8-989485916a28">


 _object : string => Place that the popup will be displayed -> create with blue rectangle in the tiled and name it

<img width="1094" alt="Capture d’écran 2024-01-31 à 12 36 50" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/65d0427c-f7ee-4865-a9c5-39dd30e895b9">


 _category_tracker : string => Category of the tracker (here it's an interaction)

 _type_tracker : string => Type of the tracker (here it's an interaction with a PNJ)

_name_tracker : string => Name of the tracker (here the tracker is the PNJ captain)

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
_modal => Link where the modal goes

_position => Modal position when you open

<img width="1496" alt="Capture d’écran 2024-01-31 à 12 09 55" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/f7d487e3-c951-428f-b00b-7cdb8723a61c">


***
### Class PopUpVideo : Allow you to create a touchpoint with a popup then the modal who appears

```javascript
class PopUpVideo extends Dialog {
    constructor(_layer, _message, _dialog, _object, _video, _category_tracker, _type_tracker, _name_tracker, _position = 'center') {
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
_video => Link of the video
_position => Position of the modal

***
## 2. How to create a touchpoint with an action 

### Class InteratAction : Allow you to make an action in the map with a touchpoint (teleport/openDoor ..)

```javascript
class InteractAction extends Dialog {
    constructor(_layer, _message, _dialog, _dialog_condition, _object, _function_action, _category_tracker, _type_tracker, _name_tracker) {
      super(_layer, _message, _dialog, _object, _category_tracker, _type_tracker, _name_tracker);
}

let doorTrappedRoom = new InteractAction(
  "InteractAction/TrappedRoom/FinalDoor",
  "Appuyez sur espace pour insérer la carte d'accès",
  ["La porte est ouverte"],
  ["Vous devez avoir la carte d'accès"],
  'doorTrappedRoomText',
  () => {
    if (WA.player.state["cardAccess"] != null && WA.player.state["cardAccess"] == true)
    {
      WA.room.hideLayer('beforePlayer/TrappedRoom/DoorFinal');
      WA.room.hideLayer('beforePlayer/TrappedRoom/CollideDoorFinal');
      WA.room.showLayer('beforePlayer/TrappedRoom/DoorFinalOpen');
      
      WA.player.state.saveVariable("cardAccessStep3", true, {
        public: true,
        persist: true,
        ttl: 720 * 3600,
        scope: "world"
      });
      console.log('ACCESS STEP 3', WA.player.state["cardAccessStep3"]);
      return true;
    }
    else
    {
      console.log('KO_2');
      return false;
    }
  },
  "interract",
  "InteractAction",
  "Object_doorTrappedRoom"
);

```
_function_action : function => It's here where you write your function to apply when interract with the touchpoint



<img width="1304" alt="Capture d’écran 2024-01-31 à 14 41 48" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/404effdc-0afa-48ca-a9c6-46da518d3a8d">


<img width="1454" alt="Capture d’écran 2024-01-31 à 14 42 28" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/a42ea4fe-1e12-4871-b956-efa9b911da37">


***

### Class ModalAction : Allow you to make an action in the map with a touchpoint modal 

```javascript
class ModalAction extends Modal {
    constructor(_layer, _message, _modal, _position, _function_action, _category_tracker, _type_tracker, _name_tracker) {
      super(_layer, _message, _modal, _position, _category_tracker, _type_tracker, _name_tracker);
    }
}

let YumiTrappedBot = new ModalAction(
  "Pnjs/TrappedRoom/YumiDepart_1",
  "Appuyez sur espace pour discuter avec Yumi !",
  YumiLabBotLink,
  "right",
  () => {
      var variable = "TalkToYumiTrappedRoom";
      if (WA.player.state[variable] == null)
      {
        console.log('VARIABLE YUMMI');
        WA.player.state.saveVariable(variable, true, {
          public: true,
          persist: true,
          ttl: 720 * 3600,
          scope: "world"
        })
      }
      return true;
  },
  "interact",
  "PNJ",
  "PNJ_YumiDepartTrappedRoom",
);

```

Same thing than above

Case you can use it : 

* When you need to talk to a BOT before taking an item for exemple

<img width="1400" alt="Capture d’écran 2024-01-31 à 14 59 07" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/517aa72e-33c2-430d-8913-91bb9e46c50c">


<img width="1474" alt="Capture d’écran 2024-01-31 à 14 59 17" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/850be945-9d68-47e8-aab7-b5fd6a1ac63f">


<img width="966" alt="Capture d’écran 2024-01-31 à 14 59 24" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/46f1d55e-a413-4541-b5fa-5bf526fb669b">


***

### Class PopUpVideoAction : Allow you to make an action in the map with a touchpoint popUpVideo
```javascript
class PopUpVideoAction extends InteractAction {
  constructor(_layer, _message, _dialog, _object, _video, _function_action, _category_tracker, _type_tracker, _name_tracker) {
    super(_layer, _message, _dialog, "Erreur dialogue", _object, _function_action, _category_tracker, _type_tracker, _name_tracker);
  }
}

let redButtonForm = new PopUpVideoAction(
  "Step4/Last/Redbutton",
  "Appuyez sur espace pour ouvrir le formulaire !",
  [
    "Bravo ! Tu viens de sauver le monde Yumi !!"
  ],
  "redButtonTxt",
  formLink,
  () => {
    WA.room.hideLayer('Step4/Last/ButtonNotPressed_1');
    WA.room.hideLayer('Step4/Last/ButtonNotPressed_2');
    WA.room.hideLayer('Step4/Last/ButtonNotPressed');
    return true;
  },
  "right",
  "interact",
  "Form",
  "Formulaire_final"
);

```
Same thing than above.

Case you can use it : 

* When you want to open a form and make an action in addition

<img width="1365" alt="Capture d’écran 2024-01-31 à 15 08 09" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/e88b98f2-0d6e-472f-96f7-3d48960aaeb1">

<img width="1408" alt="Capture d’écran 2024-01-31 à 15 08 24" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/9266da6d-07ca-496b-ab27-a9c0b72662d1">

<img width="1323" alt="Capture d’écran 2024-01-31 à 15 08 31" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/8c83e554-db16-4c75-b9d6-e74f54204a78">


