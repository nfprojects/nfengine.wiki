# Systems
System is an object that performs specific actions on entities with appropriate components attached. It uses Entity Manager to iterate through and access component tuples.
There are following systems specified:

## TransformSystems
Responsible for updating entity transform (position and orientation) and managing parent-child structure.

Used components: Transform.

## PhysicsSystems
Responsible  for physics simulation.

Used components: Transform, Body, Collidable, ForceField.

## RendererSystems
Responsible for handling all renderable components and communicating with high level renderer.

Used components: Transform, Mesh, Light, Camera.

## EventSystems
Responsible for handling, filtering and dispatching events.

Used components: Trigger, Body.

## SoundSystems
Responsible for audio playback.

Used components: Transform, SoundSource, SoundListener.

## ParticleSystems
Responsible for spawning and managing particles.

Used components: Transform, Emitter.

## SegmentSystems
Responsible for scene segments management:
* monitoring camera positions,
* loading new segments / unloading not needed segments,
* translating all entities in case of scene segment switch.

Used components: Transform, Camera, SceneSegment.