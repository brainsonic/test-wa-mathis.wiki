## 2. How to set an item to a player

### Class ItemOnLayer : Set an item to player

```javascript
class ItemOnLayer extends Interaction{
    constructor(_layer, _message, _dialog, _object, _item, _category_tracker, _type_tracker, _name_tracker)
    {
      super(_layer, _message, _category_tracker, _type_tracker, _name_tracker);
    }
}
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


***

### Class ItemPickUpOnCondition : Set an item to player on condition

```javascript
class ItemPickUpOnCondition extends ItemOnLayer{
    constructor(_layer, _message, _dialog, _dialog_condition, _object, _item, _condition, _category_tracker, _type_tracker, _name_tracker)
    {
      super(_layer, _message, _dialog, _object, _item, _category_tracker, _type_tracker, _name_tracker);
    }
}

let cardAccess = new ItemPickUpOnCondition(
  "Items/TrappedRoom/CardAccess",
  "Appuyez sur espace pour ramasser la carte d'accès",
  ["Vous avez récuperé la carte d'accès"],
  ["Vous devez d'abord parler à Yumi avant de le ramasser"],
  "cardAccessText",
  "cardAccess",
  () => {
      return  WA.player.state["TalkToYumiTrappedRoom"] != null ? true : false;
  },
  "interract",
  "Object",
  "Object_cardAccess"
);
```


