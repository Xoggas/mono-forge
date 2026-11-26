# MonoForge

A framework that adds engine-style building blocks on top of MonoGame: a game base class, scenes, a scene graph, rendering with batching and shaders, input, keyframe animation and a content pipeline extension. It started under the name MonoGine, and some namespaces still use it.

The project is a work in progress. Several subsystems exist only as API and are not implemented yet (see [Status](#status)).

## Features

- **Game base**: `GameBase` wraps MonoGame's `Game` and exposes `Window`, `Time`, `Input`, `Cursor`, `ContentManager`, `SceneManager`, `AudioManager` and `Renderer`, with overridable `OnInitialize`, `OnStart`, `OnUpdate` and `OnDraw` hooks
- **Scene management**: `Scene` and `SceneManager.Load<TScene>(game, args)`, with a camera per scene
- **Scene graph**: `Node` hierarchy with `Transform`, plus `SpriteNode` for sprites and sprite atlases
- **Rendering**: render queue, dynamic batcher, `Camera`, `DynamicRenderTarget2D`, meshes, and a `Shader` wrapper with typed properties (bool, int, float, vectors, matrix, quaternion)
- **Window and viewport**: resolution, fullscreen, resizing and frame rate settings, with viewport scalers `FillWindow`, `FitAspectRatio`, `FitWidth` and `FitHeight`
- **Input**: keyboard, mouse and gamepad devices behind `IInput`
- **Keyframe animation**: `AnimationClip`, `Sequence`, `Keyframe` and easing functions, played by an `Animator` component
- **Content pipeline extension**: imports animation clips from JSON (`AnimationClipImporter` / `AnimationClipProcessor`)
- **Simple ECS**: `World`, `Entity` and `Component`

## Status

Implemented as API only, with no behaviour yet:

- Audio: `AudioManager` and channels exist, but `AudioSource` playback throws `NotImplementedException` and `AudioClip` is a stub
- UI: `Canvas` is an empty class
- `StaticBatcher` is an empty class

## Tech stack

- C#, .NET 6 (`net6.0`)
- MonoGame.Framework.DesktopGL 3.8.1.303, MonoGame.Content.Builder.Task 3.8.1.303, MonoGame.Framework.Content.Pipeline 3.8.1.303
- Newtonsoft.Json 13.0.3

## Building

Requires the .NET 6 SDK (or newer).

```sh
dotnet build MonoForge.Content.Pipeline.Extensions   # first: the test content references its Debug DLL
dotnet run --project MonoForge.Test
```

The test project runs `dotnet tool restore` before restore, but the repository has no `.config/dotnet-tools.json`. You may need to add a tool manifest with the MonoGame content builder (`dotnet-mgcb` 3.8.1.303) before `MonoForge.Test` builds.

In the test app, NumPad1 loads the rendering test scene, NumPad2 the audio test scene and Delete an empty scene.

## Project structure

```
MonoForge/                              The framework library
  Animation/ Audio/ Ecs/ Input/ Rendering/ SceneGraph/ SceneManagement/ UI/ Window/ Utilities/
MonoForge.Content.Pipeline.Extensions/  MGCB importer, processor and writer for animation clips
MonoForge.Test/                         Sample game used to try out the framework
```
