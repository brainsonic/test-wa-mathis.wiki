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
 _layer : string => Layer where you can interact that you have set in Tiled

<img width="1020" alt="Capture d’écran 2024-01-31 à 12 39 08" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/01c75d94-dd42-405b-a32e-8bd89c178834">


_message : string => Text when you are in the layer

<img width="1176" alt="Capture d’écran 2024-01-31 à 12 42 43" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/cc57ac2c-4a35-47c5-b1d6-9311e8a3ffc0">


_dialog : array[string] (Each index is a page of the popup, it's to avoid a long text in one popup) => Text that will be display in the popup

<img width="835" alt="Capture d’écran 2024-01-31 à 11 52 40" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/a4f2c481-085e-4995-98b8-989485916a28">


 _object : string => Place that the popup will be displayed -> create with blue rectangle in the tiled and name it

<img width="1094" alt="Capture d’écran 2024-01-31 à 12 36 50" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/65d0427c-f7ee-4865-a9c5-39dd30e895b9">

_item => Name of the hint (set the variable in the player)

_category_tracker => Category of the tracker (here it's an interaction)

_type_tracker => Type of the tracker (here it's an interaction with a PNJ)

_name_tracker => Name of the tracker (here the tracker is the PNJ captain)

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
_dialog_condition : array[string] => Text when you do not have the condition to take the item

_condition : function => which should return true or false with the condition

<img width="1319" alt="Capture d’écran 2024-01-31 à 14 25 02" src="https://github.com/brainsonic/test-wa-mathis/assets/92047026/f1b23519-9995-4325-a2e0-f426686a375f">

