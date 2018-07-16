# Lua API

Below is a collection of exposed Lua calls.

* [Anim](##Anim)
* [Database](##Database)
* [Entity](##Entity)
* [Game](##Game)
* [Input](##Input)
* [Inventory](##Inventory)
* [Item](##Item)
* [Player](##Player)
* [Score](##Score)
* [SpawnManager](##SpawnManager)
* [Timer](##Timer)
* [Vec3](##Vec3)

## Anim 

A Lua representation of the Animator in Unity. Controls the animations through the use of 
animation parameters.

### Functions

| Name | Return Type | Description |
| -- | -- | -- | 
| `GetBoolean ( string name )` | `bool` | Gets the boolean value of an animation parameter | 
| `GetFloat ( string name )` | `float` | Gets a floating point value of an animation parameter |
| `GetInt ( string name )` | `int` | Gets an integer value of an animation parameter | 
| `ResetTrigger ( string name )` | `nil` | Resets an animation trigger | 
| `SetBoolean ( string name, bool value )` | `nil` | Sets a boolean value in the animator | 
| `SetFloat ( string name, float value )` | `nil` | Sets a floating point value in the animator | 
| `SetInt ( string name, float value )` | `nil` | Sets an integer value in the animator | 
| `SetTrigger ( string name )` | `nil` | Activates a trigger in the animator |

[Back To Top](#lua-api)


## Database

A utility for finding assets and scripts in the game.

### Functions 

| Name | Return Type | Description |
| -- | -- | -- | 
| `FindComponent( string name )` | `Type` | Finds a built-in component with a matching name |
| `FindItem (uint id)` | `Item` | Finds an item with a matching id | 
| `FindItem (string name)` | `Item` | Finds an item with a matching name or hex id | 
| `FindScript (uint id)` | `string` | Finds a predefined Lua script with a matching id | 
| `FindScript (string name)` | `string` | Finds a predefined Lua script with a matching name or hex id | 

[Back To Top](#lua-api)


## Entity

The base representation of a spawnable object.

### Properties  
| Name | Type | Description |
| -- | -- | -- |
| `assetId` | `string` | The entity's reference asset id |
| `active` | `bool` | Hides or unhides the entity in the game |
| `forward` | `vec3` | The entity's forward vector |
| `id` | `string` | The entity's unique id |
| `localPosition` | `vec3` | The entity's position in local space |
| `localRotation` | `vec3` | The entity's rotaiton in local space | 
| `name` | `string` | The name of the entity |
| `position` | `vec3` | The entity's position in world space |
| `rotation` | `vec3` | The entity's rotation in world space |
| `scale` | `vec3` | The entity's scale in world space |

### Functions  
| Name | Return Type | Description | 
| -- | -- | -- | 
| `AddComponent ( Type componentType, string name )` | `nil` | Adds a component to the entity and assigns a name for the component
| `AddScript ( string script )` | `nil` | Adds a custom behavior to the entity. **Note** this will override any predefined script behavior on the entity. |
| `Call ( string function )` | `nil` | Calls a function on the script |

[Back To Top](#lua-api)


## Game 

A utility for defining a game state and various generic game functions.

### Properties 
| Name | Type | Description |
| -- | -- | -- |
| `currentState` | `string` | The current state of the game | 

### Functions 
| Name | Return Type | Description |
| -- | -- | -- | 
| `Alert ( string message )` | `nil` | Alerts the player with a message | 
| `Alert ( string message, float duration )` | `nil` |  Alerts the player with a message for a set duration | 
| `ChangeState ( string state )` | `nil` |  Changes the state of the game and notifies all scripts of the change |
| `FireEvent ( string eventName )` | `nil` |  Propagates an event to call to all Lua Scripts. Use this to perform a global function call | 
| `FireEvent ( string eventName, DynValue value )` | `nil` |  Propagates an event to call on all Lua Scripts, with a value as a payload. This value can be of any type. | 
| `FireEventDelayed ( string eventName, float delay)` | `nil` |  Propagates an event to all Lua scripts, after a defined delay | 
| `Message ( string message )` | `nil` |  Logs a message to the chat box ingame | 

[Back To Top](#lua-api)


## Input 

A utility for detecting input commands in the game.  

### Functions 
| Name | Return Type | Description |
| -- | -- | -- |
| `bool GetKey ( string key )` | `bool` | Checks if the key is pressed or held down | 
| `bool GetKeyDown ( string key )` | `bool` |  Checks if the key is held down | 
| `bool GetKeyUp ( string key )` | `bool` |  Checks if the key was released | 
| `bool GetMouse ( int button )` | `bool` |  Checks if the mouse button was pressed or held down | 
| `bool GetMouseDown ( int button )` | `bool` |  Checks if the mouse button was recently pressed | 
| `bool GetMouseUp ( int button )` | `bool` |  Checks if the mouse button was recently released | 

[Back To Top](#lua-api)


## Inventory 

A container of entities that the player can use or equip.

### Functions
| Name | Return Type | Description |
| -- | -- | -- |
| `Add ( Entity entity, int amount )` | `nil` | Adds an entity of a specified quantity | 
| `Add ( string name, int amount )` | `nil` | Adds an entity with a matching string of a specified quantity | 
| `Count ( Entity entity )` | `int` | Counts the quantity of a certain entity | 
| `Count ( string entity )` | `int` | Counts the quantity of a certain entity with a matching name | 
| `Equip ( Entity entity, BodyPart bodyPart, EquipType type )` | `nil` | Equips an entity onto a certain body part. The type defines what animation group the animator should play. | 
| `GetEquipment ( BodyPart bodyPart )` | `nil` | Gets an equipped entity that is attached to said body part | 
| `Remove ( Entity entity, int amount )` | `nil` | Removes an entity with a specified amount from the inventory |
| `Remove ( string name, int amount )` | `nil` |  Removes an entity of a matching name with a specified amount from the inventory |
| `Unequip ( Entity entity `) | `nil` |  Unequips an entity from the player | 
| `UnequipFromBodySlot ( BodyPart bodyPart )` | `nil` | Unequips an entity from a specified body part | 
| `Use ( Entity entity )` | `nil` | "Uses" an entity. (This is done by calling `onUse()` on the script ) | 

[Back To Top](#lua-api)


## Item

A container representing a relationship between an id and its name.

### Fields 
| Name | Type | Description |
| -- | -- | -- |
| `id` | `uint` | The id of the item |
| `name` | `string` | The name of the item |

[Back To Top](#lua-api)


## Player

Represents the player in the game.

### Properties
| Name | Type | Description |
| -- | -- | -- |  
| `health` | `Health` | The player's health component |
| `inventory` | `Inventory` | The player's inventory |
| `isAlive` | `bool` | Is the player alive (health > 0)?
| `isMoving` | `bool` | Should the player move?
| `position` | `vec3` | The player's current position | 
| `rotation` | `vec3` | The player's current rotation in world space |
| `scale` | `vec3` | The player's scale in world space |

[Back To Top](#lua-api)


## Score 

Represents a simple scoring system in Lua.  

### Accessors 
| Name | Return Type | Description | 
| -- | -- | -- | 
| `this [ string scoreName ]` | `float` | Gets or sets the score value of a particular name.  Ex. `score["zombie"] = 5` |  

### Functions 
| Name | Return Type | Description | 
| -- | -- | -- |
| `Clear ()` | `nil` | Clears the scoreboard | 
| `Remove ( string scoreName )` | `nil` | Removes a score from the scoreboard | 

[Back To Top](#lua-api)


## SpawnManager

Utility for spawning objects ingame.  
Note: This object is reference via an alias: `spawner`.

### Functions 
| Name | Return Type | Description | 
| -- | -- | -- |
| `CreateEmpty ( string name )` | `Entity` | Creates an empty entity with a given name | 
| `Destroy ( Entity entity )` | `nil` | Destroys an entity in the game  |
| `Find ( string name )` | `Entity` | Finds an entity with a matching name or hex id |
| `Spawn ( Item item, vec3 position, vec3 rotation, vec3 scale )` | `Entity` | Spawns an entity at a given position, rotation, and scale | 

[Back To Top](#lua-api)


## Timer 

A utility for keeping track of time 

### Functions  
| Name | Return Type | Description | 
| -- | -- | -- |
| `Clear ()` | `nil` | Clears all timers from the game | 
| `GetElapsedTime ( string name )` | `float` | Gets the elapsed time since the timer was started | 
| `isTimerRunning ( string name )` | `bool` | Is a timer currently running? | 
| `StartTimer ( string name )` | `nil` | Starts a new timer |
| `StopTimer ( string name )` | `float` | Stops the timer and returns the elapsed time since it was started | 

[Back To Top](#lua-api)


## Vec3

Represents a Vector3 in Lua.

### Fields 
| Name | Type | Description |
| -- | -- | -- |  
| `x` | `float` | The length of the x component |
| `y` | `float` | The length of the y component |
| `z` | `float` | The length of the z component |

### Properties 

| Name | Type | Description |
| -- | -- | -- |  
| `normalized` | `vec3` | A normalized (max length = 1) form of the vector

### Static Functions  
| Name | Return Type | Description |
| -- | -- | -- | 
| `Distance ( vec3 lhs, vec3 rhs )` | `vec3` | Finds the distance between the two points |

[Back To Top](#lua-api)