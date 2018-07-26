# Setup Guide

The OneGame World Builder is a sandbox game that was made in Unity.

For Players:  

Refer to the [Game Instructions](../Game-Instructions) page for more info.

For Developers:
* Install Unity 2018.1.6 or above. [You can download it here](https://unity3d.com/get-unity/download)
* Fork and clone the repository
* Open Unity at the root folder
* Open the `Main.unity` scene

## The Scenes
The project consists of a single main scene (called `Main`), which handles basic asset loading as well as managing which additional scenes to load.

Each scene is a subset of a group that defines an overall behavior of the game. For example, **WorldBuilder.unity** and **WorldBuilder_UI.unity** combined makes an in-game sandbox builder and tester. The loading logic is handled by the `Scene Loader` script and can be seen by clicking on the *Scene Bootstrap* gameObject in the Main scene.

The primary reason for this system is to help isolate different areas in game development and to minimize potential conflicts. A person working on the UI should not have to touch the work made by another person working on a terrain or implementing the player.

Do note to always use `SceneLoader` to load new scenes.  Do NOT use `SceneManager.LoadScene(...)`.