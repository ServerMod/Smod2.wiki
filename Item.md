## Methods
#### Item.Remove() `void`
If the item is InWorld, removes the Item from the world. If it is part of an inventory, it removes the item from the inventory.

#### Item.Drop() `void`
Drops the item as if a player has dropped it from their inventory. Will only drop the item if InWorld is `false`.

## Getting
#### Item.GetPosition() `Vector`
Gets the position of the Item. If it is an inventory item, gets the position of the Player that holds it.

#### Item.GetKinematic() `bool`
Gets the [kinematic](https://docs.unity3d.com/ScriptReference/Rigidbody-isKinematic.html) value of the Item. If InWorld is false, will always return false.

#### `static` Item.GetItems(`ItemType` type = ItemType.NULL, `bool` world_only = false) `List<Item>`
Gets **all** of the items in the world. If world_only is false, will also search through player inventories to find items. The `type` parameter can be used to filter the type of item to find.

## Setting
#### Item.SetPosition(`Vector` pos) `void`
Sets the position of the Item.

#### Item.SetKinematic(`bool` kinematic) `void`
Sets the [kinematic](https://docs.unity3d.com/ScriptReference/Rigidbody-isKinematic.html) value of the Item.

## Properties
#### Item.InWorld `bool`
Returns if the item is in the world. Read only.

#### Item.ItemType `ItemType`
Returns the [ItemType](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#itemtype) of the item. Read only.