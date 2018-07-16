# Entity

The base representation of a spawnable object.

## Properties 

| Name | Type | Description |
| -- | -- | -- |
| assetId | string | The entity's reference asset id |
| active | bool | Hides or unhides the entity in the game |
| forward | vec3 | The entity's forward vector |
| id | string | The entity's unique id |
| localPosition | vec3 | The entity's position in local space |
| localRotation | vec3 | The entity's rotaiton in local space | 
| name | string | The name of the entity |
| position | vec3 | The entity's position in world space |
| rotation | vec3 | The entity's rotation in world space |
| scale | vec3 | The entity's scale in world space |

## Functions

| Name | Description | 
| -- | -- | 
| AddComponent(Type componentType, string name) | Adds a component to the entity and assigns a name for the component
| AddScript(string script) | Adds a custom behavior to the entity. **Note** this will override any predefined script behavior on the entity. |
| Call(string function) | Calls a function on the script |


<br>  

[Back to API Home](/../api-home)