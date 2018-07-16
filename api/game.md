# Game 

A utility for defining a game state and various generic game functions.

## Properties 
| Name | Type | Description |
| -- | -- | -- |
| currentState | string | The current state of the game | 

## Functions 
| Name | Description |
| -- | -- | 
| Alert ( string message ) | Alerts the player with a message | 
| Alert ( string message, float duration ) | Alerts the player with a message for a set duration | 
| ChangeState ( string state ) | Changes the state of the game and notifies all scripts of the change |
| FireEvent ( string eventName ) | Propagates an event to call to all Lua Scripts. Use this to perform a global function call | 
| FireEvent ( string eventName, DynValue value ) | Propagates an event to call on all Lua Scripts, with a value as a payload. This value can be of any type. | 
| FireEventDelayed ( string eventName, float delay) | Propagates an event to all Lua scripts, after a defined delay | 
| Message ( string message ) | Logs a message to the chat box ingame | 

<br>  

[Back to API Home](/../api-home)