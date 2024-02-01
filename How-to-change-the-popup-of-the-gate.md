## How to change the popup of the gate

<img width="759" alt="Capture d’écran 2024-02-01 à 15 07 16" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/5f8b008a-810c-42a8-b213-eefba72f5da3">

This is the written code in the src/js/script.js, to modify the content of the popup you have to modify the popup.html in the github **UIMM-WA-Extras** : https://github.com/brainsonic/UIMM-WA-Extras

```javascript
//ZONE OUTGATE INFO
const popupLink = "https://brainsonic.github.io/UIMM-WA-Extras/popup.html";
const textOutGate = "Vous êtes sorti de la gare";
let openInfoPopup = false; //Check if the popUp is already open
WA.room.onLeaveLayer("Zones/OutGate").subscribe(() => {
  if (openInfoPopup == false)
  {
    openInfoPopup = true;
    // open modal 
    WA.ui.modal.openModal({
      title: "Popup",
      src: popupLink,
      allow: "fullscreen; clipboard-read; clipboard-write",
      allowApi: !0,
      position: "center",
    });
  }
});
```
Same thing for the game

