# Introducing Four

Four is a slightly higher level WebGL graphics API that abstracts only what is necessary to simplify getting started, for now, whilst still exposing the flexibility you would have using the WebGL API directly. Noticeably the classes defined map directly to the concepts familiar to an OpenGL application, including Attributes, Uniforms, Structures, Shaders, Programs and more; all of which implement the basic functions associated to them, but with fewer function calls to the user. This allows you, as the developer, to focus on what is important: **getting something on the screen**.

## Concepts

Fundamental to the framework is the multiple levels of abstractions as each one uses the one below to build more user-friendly interfaces.

### Low-level

At the lowest level, sitting closest to the WebGL API, are the following:

- Shaders
- Programs
- Attributes
- Uniforms
- Framebuffer
- Renderbuffer
- Texture
- VertexArrayObject



> The framework is currently at version 1 alpha to allow for early community functional and usability feedback.