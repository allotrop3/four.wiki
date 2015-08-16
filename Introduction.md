# Introducing Four

Four is a slightly higher level WebGL-based graphics API that abstracts only what is necessary to simplify getting started whilst still exposing the flexibility you would have using the WebGL API directly. Notably the classes defined map directly to the concepts familiar to an OpenGL application, including Attributes, Uniforms, Structures, Shaders, Programs and more; all of which implement the basic functions associated to them, but with fewer function calls to the user. This allows you, as the developer, to focus on what is important: **getting something on the screen**.

## Multiple Abstractions

Fundamental to the framework is the multiple levels of abstractions as each one uses the one below to build more user-friendly interfaces. Developers can work at any one of these levels to suit their needs.

### Bedrock

At the lowest level, sitting closest to the WebGL API, are the basic scaffolding classes one would use to setup [Shaders](/allotrop3/four/wiki/Shader), link [Programs](/allotrop3/four/wiki/Program), and configure [Framebuffer](/allotrop3/four/wiki/Framebuffer) render targets for instance.

- [Shaders](/allotrop3/four/wiki/Shader)
- [Programs](/allotrop3/four/wiki/Program)
- [Attributes](/allotrop3/four/wiki/Attribute)
- [Uniforms](/allotrop3/four/wiki/Uniforms)
- [Framebuffers](/allotrop3/four/wiki/Framebuffer)
- [Renderbuffers](/allotrop3/four/wiki/Renderbuffer)
- [Textures](/allotrop3/four/wiki/Texture)
- [Vertex Array Objects](/allotrop3/four/wiki/VertexArrayObject)

### Masonry

Just above the Bedrock layer reside the Masons. These use the Bedrock layer to abstract new concepts to achieve various tasks. From rendering [Meshes](/allotrop3/four/wiki/Meshes) to architecting [Structures](/allotrop3/four/wiki/Structure).

- [Structures](/allotrop3/four/wiki/Structure)
- [Cameras](/allotrop3/four/wiki/Camera)
- [Lights](/allotrop3/four/wiki/Light)
- [Materials](/allotrop3/four/wiki/Material)
- [Meshes](/allotrop3/four/wiki/Mesh)
- [Mesh loaders](/allotrop3/four/wiki/MeshLoader)

#### Structures

[Structures](/allotrop3/four/wiki/Structure) are particularly noteworthy as they collate [Uniforms](/allotrop3/four/wiki/Uniform) specific to data constructs - e.g. [Lights](/allotrop3/four/wiki/Light) and [Cameras](/allotrop3/four/wiki/Camera). A [Camera](/allotrop3/four/wiki/Camera) has, among others, a projection matrix, modelview matrix and a normal matrix; all of which exist as uniforms in the shader to render meshes. A [Structure](/allotrop3/four/wiki/Structure) for a [Camera](/allotrop3/four/wiki/Camera), in this instance, would generate the given [Uniforms](/allotrop3/four/wiki/Uniform) and assume their values to exist within properties of the same name. Subsequently binding a [Structure](/allotrop3/four/wiki/Structure) would automate applying these values to the generated [Uniforms](/allotrop3/four/wiki/Uniform). What makes this appealing is the ability expose additional functionality through the [Camera](/allotrop3/four/wiki/Camera) [Structure](/allotrop3/four/wiki/Structure) for the eventual computation and update of its [Uniforms](/allotrop3/four/wiki/Uniform) at render time.

### Sentry

## Getting started

## Further work

The framework is still under development, with many more features to come. Here are just a few:

- Mesh defaults for basic geometries e.g. cube, tetrahederal, sphere etc.
- Reflection mapping
- Shadow mapping
- Normal mapping
- Additional mesh loaders
- Keyframe animation

> The framework is currently at version 1 alpha to allow for early usability feedback and address any bugs, which there probably are.