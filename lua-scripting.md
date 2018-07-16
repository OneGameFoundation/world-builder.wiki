The World Builder allows players to manipulate objects ingame using Lua scripting. Its interpreter is powered by Moonsharp for both flexibility and reasonable performance.

Additionally, the project provides a small library that players can reference when writing scripts. These can be found in `Assets/Scripts/Lua Scripting/Library`

Please refer to the [manual here to learn about how to code in Lua](https://www.lua.org/manual/5.3/)

## How to Access Lua Scripting

In the game, all entities contain a Script instance that the player can freely edit. This is 
accessible in the game by the following.  

* Enter build mode
* Click on an entity 
* In the *Scripting* tab, click on **Edit**  

This will open a window to type in simple lua scripts. Each entity will have one and only one 
unique script instance. 

## The Structure  

Below is a quick overview on how the scripting structure works in OneGame.  

### Variables 
The scripting feature supports basic variable serialization that can be edited in the inspector, 
much like Unity's inspector. These variables should be located on the top of the script, and 
supports the following types:  

* float
* int 
* string 
* boolean 
* id 

Do note that while **id** is a string type, it follows a unique convention where it must begin 
with a prefix `id_` e.g. `id_enemyPrefab`. In the inspector, the id field will allow players to 
drag and drop an entity into the field to capture the entity's id instead of having to type the 
hex string.

### Events 
Events in the scripting environment are strictly functions, meaning that if an event is called, 
the function with a matching name is called. Here is an example:

  * Player calls an event called `OnGameStart`
      * This is done via calling `Game.FireEvent('OnGameStart')`
  * The game will check all scripts containing `function OnGameStart()...`
      * If said function exists, it will be invoked

Events are case-sensitive.

### Built-in Functions  
The scripting environment contains a number of functions that are automatically called: 

| Function | Description | 
| -- | -- |
| `start()` | Called after the entity was spawned |
| `update(dt)` | Called every frame, where `dt` is the time since the last frame.  **Note** For performance reasons, try to minimize the number of these calls |  

Note that if the function is not defined in the script, it will not be called.