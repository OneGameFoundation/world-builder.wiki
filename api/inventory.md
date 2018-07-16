# Inventory 

A container of entities that the player can use or equip.

## Functions

| Name | Description |
| -- | -- |
| void Add ( Entity entity, int amount ) | Adds an entity of a specified quantity | 
| void Add ( string name, int amount ) | Adds an entity with a matching string of a specified quantity | 
| int Count ( Entity entity ) | Counts the quantity of a certain entity | 
| int Count ( string entity ) | Counts the quantity of a certain entity with a matching name | 
| void Equip ( Entity entity, BodyPart bodyPart, EquipType type ) | Equips an entity onto a certain body part. The type defines what animation group the animator should play. | 
| void GetEquipment ( BodyPart bodyPart ) | Gets an equipped entity that is attached to said body part | 
| void Remove ( Entity entity, int amount ) | Removes an entity with a specified amount from the inventory |
| void Remove ( string name, int amount ) |  Removes an entity of a matching name with a specified amount from the inventory |
| void Unequip ( Entity entity ) | Unequips an entity from the player | 
| void UnequipFromBodySlot ( BodyPart bodyPart ) | Unequips an entity from a specified body part | 
| void Use ( Entity entity ) | "Uses" an entity. (This is done by calling `onUse()` on the script ) | 

<br>  

[Back to API Home](/../api-home)