Project description
-------------------

The main purpose of this project is to create an open-source, multi-platform, efficient and universal 3D game engine. At the moment the engine is in early development state and is fully buildable on Windows platform only (with Direct3D 11 renderer). Detailed list of features can be found in a section below.

Features
--------

**Note:** the features marked in *italics* are planned.

**General:**

* Written in C++11
* Portability: Windows, *Linux, MacOS*
* Well tested
* Custom math library based on SSE
* *Advanced scripting (deep configuration, scene modification, resources generation, etc.)*

**Resources:**

* Multithreaded, asynchronous loading
* Virtual file system
* Supported resource types: Texture, Material, Mesh, Collision shape
* *Resource file modification detection*
* *Memory usage control, garbage collector*
* *Procedural generation and serialization*

**Scene management:**

* Component-Entity-System design
* Supported components: Transform, Mesh, Light, Body, Camera, *Sound Source, Particle Emitter*
* Rigid body physics
* *Infinite and seamless worlds support*
* *Scene serialization*
* *Multithreaded streaming & procedural generation*

**Rendering:**

* Switchable rendering backends: Direct3D 11, *OpenGL 4.4, Direct3D 12*
* Multithreaded pipeline
* Deferred shading
* Dynamic lights and shadows
* Advanced postprocess (motion blur, bloom, anit-aliasing, tone mapping, etc.)
* *Skeletal animations*
* *Virtual Reality support*

Directory structure
-------------------

The engine's root directory looks as follows:

* **Bin** - compiled binaries
* **Logs** - various logs
* **nfEngine** - main engine's code directory
    * **nfCommon** - common utilities library that could be used outside the engine
    * **nfCommonTest** - unit tests for nfCommon
    * **nfCommonPerfTest** - performance tests for nfCommon
    * **nfCore** - the engine's core
    * **nfCoreTest** - unit tests for nfCore
    * **nfRenderer** - renderer (Direct3D 11 implementation, legacy)
        * **Shaders** - HLSL shaders for Direct3D 11 renderer
    * **Tools**
        * **CollisionShapeConverter** - OBJ to engine's physics collision shape format converter
        * **FastMeshConverter** - OBJ to engine's model format converter
        * **PackerTool** - command line utility for PAK files creation
    * **Renderers** - directory containing low-level renderer backends and related stuff
        * **RendererInterface** - set of headers defining low-level renderer API
        * **nfRendererD3D11** - Direct3D 11 low-level renderer implementation
        * **nfRendererOGL4** - OpenGL 4 low-level renderer implementation
    * **nfRendererDemo** - demo application used for renderers testing
    * **nfRendererTest** - unit test for renderers
* **nfEngineDeps** - engine's dependencies directory. See "Dependencies" section for more information
* **nfEngineDemo** - demo application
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

To keep library versions constant throughout development, all dependent libraries are kept in our external [nfEngineDeps repo](http://www.github.com/nfprojects/nfenginedeps). Libraries are updated on the repo when such need occurs.

Building the project - Windows
------------------------------

To make the code compilable, the following requirements have to be met:

1. Installed Visual Studio 2015 with Windows SDK.
2. Pulled external dependencies from [here](http://www.github.com/nfprojects/nfenginedeps)
    * **"nfEngineDeps"** directory will be created by using git submodules inside repo - fetch its contents by using `git submodule update --init` command
    * **NOTE:** Dependencies need to be built separately from engine. See README.md inside nfEngineDeps repo for more info.
3. Downloaded resources from [here](http://drive.google.com/open?id=0B66mya2agFOEd0RJUWx1aDZ6Ym8)
    * **"Data"** directory created in **"nfEngineDemo"** with content copied from subfolder **nfEngineTestData**
    * **NOTE:** it is convenient to use Google Drive application to synchronize resources automatically (by adding this folder to your drive) and create symbolic link to them.

Example Batch code on Windows:

```
cd nfengine/nfEngineDemo // go to root of repository
mklink /J Data "path-to-nfEngineTestData"
```

Building the project - Linux
----------------------------

Currently, buildable parts of nfEngine are: nfCommon, nfCommonTest, nfCommonPerfTest, nfRendererOGL4 and nfRendererDemo. Requirements:

1. Installed a C++11-compatible compiler (right now the only compiler tested to work is GCC 4.7 and higher versions).
2. Installed CMake 2.6 or higher.
3. Pulled external dependencies from [here](http://www.github.com/nfprojects/nfenginedeps):
    * **"nfEngineDeps"** directory will be created by using git submodules inside repo - fetch its contents by using `git submodule update --init`
    * **NOTE:** Dependencies need to be built separately from engine. See README.md inside nfEngineDeps repo for more info.

To rebuild the entire project in one go, _Scripts/rebuild-all.sh_ script is available, which works similarly to "Batch Build" feature in Visual Studio. The script will call cleaning script and build the engine in all configurations possible. Unlike Windows platform, due to conflict between 32-bit and 64-bit versions of some packages, the Engine builds only in version which conforms Distros version.

Building without _Scripts/rebuild-all.sh_ script is done by explicitly calling CMake and Make. To build nfEngine with default settings (Release build, 64-bit platform), simply call on nfEngine repo root directory:

```
cmake .
make
```

CMake can be called only once, unless there is a need to recreate Makefiles, or to change build type/platform.

Changing build settings is done by defining CMake variables (all are optional - omitting one of them will use default setting mentioned above):
* **CMAKE_BUILD_TYPE** - specifies build type. Possible values: **Release**, **Debug**. Building nfEngine with **Debug** build type will turn off compiler optimization and generate debugging information for GDB.

Example - forcing Debug build:

```
cmake -DCMAKE_BUILD_TYPE=Debug .
make
```