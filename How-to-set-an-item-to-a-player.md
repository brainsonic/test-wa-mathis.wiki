## 2. How to set an item to a player

### Class ItemOnLayer : Set an item to player

```javascript
let coatRackHint = new ItemOnLayer(
  "Items/LabIndustry/CoatRackHint",
  "Appuyez sur espace pour ramasser l'indice",
  ["Vous avez récuperé l'indice"],
  "coatRackText",
  "coatRackHint",
  "interract",
  "Object",
  "Object_coatRackItem"
); 
```
"Items/LabIndustry/CoatRackHint" : string => Layer where you can interact that you have set in Tiled

"Appuyez sur espace pour ramasser l'indice" : string => Text when you are in the layer

["Vous avez récuperé l'indice"] : array[string] => Text when you pickup the item

"coatRackText" => Place that the popup will be displayed -> create with blue rectangle in the tiled and name it

"coatRackHint" => Name of the hint (set the variable in the player)

"interract" => Category of the tracker (here it's an interaction)

"Object" => Type of the tracker (here it's an interaction with a PNJ)

"Object_coatRackItem" => Name of the tracker (here the tracker is the PNJ captain)

<img width="1504" alt="Capture d’écran 2024-01-31 à 13 24 47" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/10baf512-8f5a-4d7f-9943-3dd4397195f7">

