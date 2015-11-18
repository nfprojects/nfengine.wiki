# Introduction
nfCore is the most important library in the project. It is responsible for resources, scenes and entities management. It also contains high-level renderer.

The code of nfCore is located here: https://github.com/nfprojects/nfengine/tree/devel/nfEngine/nfCore

# Dependencies
* Internal:
 * nfCommon
 * Low-level renderer
* External:
 * Bullet Physics
 * FreeType2
 * RapidXML and RapidJSON
 * ImGui

# Structure
* [Resources and Resource Manager](https://github.com/nfprojects/nfengine/wiki/nfCore-Resources)
* Scene Manager containing:
 * Entity Manager
 * [Components](https://github.com/nfprojects/nfengine/wiki/nfCore-Components)
 * [Systems](https://github.com/nfprojects/nfengine/wiki/nfCore-Systems)
* [Renderer](https://github.com/nfprojects/nfengine/wiki/nfCore-Renderer)
* Utilities