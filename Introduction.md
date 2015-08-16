# Introducing Four

Four is a slightly higher level WebGL-based graphics API that abstracts only what is necessary to simplify getting started – for now – whilst still exposing the flexibility you would have using the WebGL API directly. Notably the classes defined map directly to the concepts familiar to an OpenGL application, including Attributes, Uniforms, Structures, Shaders, Programs and more; all of which implement the basic functions associated to them, but with fewer function calls to the user. This allows you, as the developer, to focus on what is important: **getting something on the screen**.

## Multiple Abstractions

Fundamental to the framework is the multiple levels of abstractions as each one uses the one below to build more user-friendly interfaces. Developers can work at any one of these levels to suit their flexibility needs.

### Bedrock

At the lowest level, sitting closest to the WebGL API, are the basic scaffolding classes one would use to setup shaders, link programs, configure render targets and so on.

- [Shaders](/allotrop3/four/wiki/Shaders)
- [Programs](/allotrop3/four/wiki/Programs)
- [Attributes](/allotrop3/four/wiki/Attributes)
- [Uniforms](/allotrop3/four/wiki/Uniforms)
- [Framebuffer](/allotrop3/four/wiki/Framebuffer)
- [Renderbuffer](/allotrop3/four/wiki/Renderbuffer)
- [Texture](/allotrop3/four/wiki/Texture)
- [VertexArrayObject](/allotrop3/four/wiki/VertexArrayObject)

### Masonry

### Sentry

## Further work

The framework is still under development, with many more features to come. Here are just a few:

- Mesh defaults for basic geometries e.g. cube, tetrahederal, sphere etc.
- Reflection mapping
- Shadow mapping
- Normal mapping
- Additional mesh loaders
- Keyframe animation

> The framework is currently at version 1 alpha to allow for early usability feedback and address any bugs, which there probably are.