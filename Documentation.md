# Welcome to the test-wa-mathis

## How to create a touchpoint

1. Class Dialog : Allow you to create a touchpoint with just a popup 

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


