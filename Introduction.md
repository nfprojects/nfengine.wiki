Project description
-------------------

The main purpose of this project is to create an open-source, multi-platform, efficient and universal 3D game engine. At the moment the engine is in early development state and supports Windows platform only (with Direct3D 11 renderer). Detailed list of features can be found in a section below.

Features
--------

**Note:** the features marked in *italics* are planned.

**General:**

* Written in C++
* Portability: Windows, *Linux, MacOS*
* Verbose logging
* Custom math library based on SSE
* *Advanced scripting (deep configuration, scene modification, resources generation, etc.)*

**Resources:**

* Multithreaded, asynchronous loading
* Virtual file system
* Supported resource types: Texture, Material, Mesh, Collision shape
* *Resource file modification detection*
* *Memory usage control, garbage collector*

**Scene management:**

* Infinite worlds
* Component-entity design
* Supported components: Mesh, Light, Body, Camera, *SoundSource, Particle Emitter*
* Scene serialization
* Rigid body physics
* *Multithreaded streaming & procedural generation*

**Rendering:**

* Switchable renderers: Direct3D 11, *OpenGL 4.4*
* Multithreaded pipeline
* Deferred shading
* Dynamic lights and shadows
* Advanced postprocess

Directory structure
-------------------

The engine's root directory looks as follows:

* **Bin** - compiled binaries
* **Logs** - various logs
* **nfEngine** - main engine's code directory
    * **nfCommon** - common utilities library that could be used outside the engine
    * **nfCommonTest** - unit tests for nfCommon
    * **nfCore** - the engine's core
    * **nfCoreTest** - unit tests for nfCore
    * **nfRendererD3D11** - Direct3D 11 renderer implementation
        * **Shaders** - HLSL shaders for Direct3D 11 renderer
    * **Tools**
        * **CollisionShapeConverter** - OBJ to engine's physics collision shape format converter
        * **FastMeshConverter** - OBJ to engine's model format converter
        * **PackerTool** - command line utility for PAK files creation
* **nfEngineDeps** - engine's dependencies directory. See "Dependencies" section for more information
* **nfEngineTest** - demo application
* **Obj** - temporary compilation objects
* **Scripts** - miscellaneous batch and bash scripts
* **ShaderCache** and **ShaderCache_Debug** - compiled shaders

Dependencies
------------

The engine is dependent on following libraries:

- [AntTweakBar](http://anttweakbar.sourceforge.net/doc/) - simple, temporary GUI
- [Bullet Physics Library](http://bulletphysics.org/wordpress/) - physics engine
- [FreeType](http://www.freetype.org/freetype2/) - fonts rendering
- [libpng](http://www.libpng.org/pub/png/libpng.html) - PNG files decoding
- [jpgd](https://code.google.com/p/jpgd/) - JPEG decoding
- [RapidXml](http://rapidxml.sourceforge.net/) - XML parsing
- [rapidjson](https://code.google.com/p/rapidjson/) - JSON parsing
- [zlib](http://www.zlib.net/) - libpng and FreeType dependency, will be used to compress/decompress files in the future
- [model_obj](http://www.dhpoware.com/demos/glObjViewer.html) - OBJ model files parsing
- [Google Test](https://code.google.com/p/googletest/) - unit tests framework

To make the code compileable, the following requirements have to be met:

1. Installed Visual Studio 2013.
2. Installed DirectX SDK.
3. Downloaded external dependencies from [here](http://drive.google.com/open?id=0B66mya2agFOEd0RJUWx1aDZ6Ym8)
    * **"Deps"** directory created in repository root with content copied from subfolder **nfEngineDeps**
    * **"Data"** directory created in **"nfEngineTest"** with content copied from subfolder **nfEngineTestData**
    * **NOTE:** it is convenient to use Google Drive application to synchronize these folders automatically (by adding this folder to your drive) and create symbolic links to them:
            - on Windows: "mklink /J <dest> <src>"
            - on Linux: "ln -s <src> <dest>"

Example code on Windows:

```
cd nfengine // go to root of repository
mklink /J Deps "path-to-nfEngineDeps"
cd nfEngineTest
mklink /J Data "path-to-nfEngineTestData"
```