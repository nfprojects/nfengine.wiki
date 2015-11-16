#nfEngineDemo

Our main application for testing Core functionalities of the Engine is nfEngineDemo. Similarly to [nfRendererDemo](https://github.com/nfprojects/nfengine/wiki/nfRendererDemo---Description), the application consists of different scenes. Each of these uses different resources and tests the Engine under different circumstances.

##Prerequisites

nfEngineDemo heavily relies on large-file resources, which are by default not available inside our repository. The resources can be downloaded from [here](http://drive.google.com/open?id=0B66mya2agFOEd0RJUWx1aDZ6Ym8). Read through [Introduction page](https://github.com/nfprojects/nfengine/wiki/Introduction) to get more information about how to build nfEngineDemo.

##Controls

* Scene selection controls:
  * 0 - Basic Scene
  * 1 - Performance Scene
  * 2 - Sponza
  * 3 - Minecraft
* Movement controls (enabled when Left Mouse Button is held):
  * W/S - move forward/backward
  * A/D - strafe left/right
  * R/F - strafe up/down
  * Left Shift - move faster
  * Left Control - move slower
* Utility controls:
  * O - Place white Omni Light at current camera position
  * T - Place orange Spot Light at current camera position and orientation
  * V - Switch secondary view on/off
  * C - Match secondary view camera transform to primary view camera transform
  * N - Open new window

##Design

nfEngineDemo is divided into separate scenes, each consisting of different resources and using different Engine systems. By default, all scenes should be available and fully functional.

##Scenes

Following describes specific scenes available in nfEngineDemo.

###Basic (0)

The first scene to launch. It should consist of simple room with a lot of boxes and four entry halls, one on each wall.

###Performance (1)

Similar to Basic Scene, however the room mentioned above is multiplied and set in 10x10 grid. Keep in mind, this scene might make nfEngineDemo unusable on slower PCs due to a lot of entities being spawned.

###Sponza (2)

The common Sponza scene, also known as The Atrium Sponza Palace. The scene was modeled by Crytek and is available for free download [on Crytek website](http://www.crytek.com/cryengine/cryengine3/downloads). Used mainly for more balanced performance testing (lower load than Performance Scene, however much higher than Basic Scene).

###Minecraft (3)

Map from video game [Minecraft](http://www.minecraft.net), ripped from the game using [jMc2Obj Project](https://github.com/jmc2obj/j-mc-2-obj). Right now it contains no lighting at all, however in the future it will be used to test open-world scenes and mechanisms related to them.