# Four

Since the ratification of the WebGL in 2011, developers have since had access to the rendering capabilities of gaming consoles. However what this 

Most of us have heard about WebGL, and some reading this, maybe not at all. So to cover all basis: **What is WebGL?**

WebGL is a graphics API based on the [Open Graphics Library for Embedded Systems](https://www.khronos.org/opengles/) (OpenGL ES 2.0) specification that allows for three dimensional rendering in a supported web browser using the `canvas` HTML element. The API itself is exposed through JavaScript, the use of which can be tediously repetitive and complex due to its state machine architecture.

[Four](https://github.com/allotrop3/four) is a high level graphics API based on WebGL 1.0. It abstracts only what is necessary to simplify getting started whilst still exposing the flexibility you would have using the WebGL API directly. Notably the classes defined map directly to the concepts familiar to an OpenGL application, including Attributes, Uniforms, Structures, Shaders, Programs and more; all of which implement the basic functions associated to them, but with fewer function calls to the user. This allows you, as the developer, to focus on what is important: **getting something on the screen**.

---

## Multiple Abstractions

Fundamental to the framework is the multiple levels of abstractions as each one uses the one below to build more user-friendly programming interfaces. Developers can work at any one of these levels to suit their needs.

### Bedrock

At the lowest level, sitting closest to the WebGL API, are the basic scaffolding classes one would use to setup [shaders](/allotrop3/four/wiki/Shader), link [programs](/allotrop3/four/wiki/Program), and configure [framebuffer](/allotrop3/four/wiki/Framebuffer) render targets for instance.

- [Shaders](/allotrop3/four/wiki/Shader)
- [Programs](/allotrop3/four/wiki/Program)
- [Attributes](/allotrop3/four/wiki/Attribute)
- [Uniforms](/allotrop3/four/wiki/Uniforms)
- [Framebuffers](/allotrop3/four/wiki/Framebuffer)
- [Renderbuffers](/allotrop3/four/wiki/Renderbuffer)
- [Textures](/allotrop3/four/wiki/Texture)
- [Vertex Array Objects](/allotrop3/four/wiki/VertexArrayObject)

### Masonry

Above the Bedrock layer reside the Masonry classes. These use the Bedrock layer to abstract new concepts to achieve various tasks; from rendering [meshes](/allotrop3/four/wiki/Meshes) to architecting [structures](/allotrop3/four/wiki/Structure).

- [Structures](/allotrop3/four/wiki/Structure)
- [Meshes](/allotrop3/four/wiki/Mesh)
- [Mesh loaders](/allotrop3/four/wiki/MeshLoader)

#### Structures

[Structures](/allotrop3/four/wiki/Structure) are particularly noteworthy. They employ a similar "grouping" nature of the `struct` qualifier in shaders in that they collate [uniforms](/allotrop3/four/wiki/Uniform) - e.g. [Lights](/allotrop3/four/wiki/Light) and [cameras](/allotrop3/four/wiki/Camera). A [camera](/allotrop3/four/wiki/Camera) has, among others, a projection matrix, modelview matrix and a normal matrix; all of which exist as uniforms in the shader to render meshes. A [structure](/allotrop3/four/wiki/Structure) for a [camera](/allotrop3/four/wiki/Camera), in this instance, would generate the given [uniforms](/allotrop3/four/wiki/Uniform) and assume their values to exist within properties of the [structure](/allotrop3/four/wiki/Structure) using the same name. Subsequently binding a [structure](/allotrop3/four/wiki/Structure) would automate applying these values to the generated [uniforms](/allotrop3/four/wiki/Uniform). What makes this appealing is the ability to expose additional functionality through the [camera](/allotrop3/four/wiki/Camera) [structure](/allotrop3/four/wiki/Structure) for the eventual computation and update of its [uniforms](/allotrop3/four/wiki/Uniform) at render time.

### Sentry

Quite simply, everything else.

- [Cameras](/allotrop3/four/wiki/Camera)
- [Lights](/allotrop3/four/wiki/Light)
- [Materials](/allotrop3/four/wiki/Material)

## Getting started with Four

Download [Four](http://allotrop3.github.io/four/demo/scripts/four.min.js) and include the script in your project.

> [Four](https://github.com/allotrop3/four) uses the gl-matrix library for matrix and vector manipulation; which is included in the framework. The documentation for the gl-matrix library can be found [here](http://glmatrix.net/docs/2.2.0/).

```javascript
<script type="text/javascript" src="path/to/four.min.js"></script>
```

### How to use it

There are two parts to scripting a Four application. Firstly, the JavaScript, secondly, the shaders.

#### 1. The canvas

The `canvas` is the viewport to which the final scene will be rendered. Include an HTML `canavs` element in your project. If no default `width` or `height` attributes are set, the framework assumes their respective window size.

```html
<canvas width="500" height="500"></canvas>
```

#### 2. Scripting

The following example places a mesh into a scene. It further constructs a light source to illuminate the scene and a three dimensional perspective projection through which to view it. The pre-render execution routine of scene rotates the scene around the mesh 0.25 degrees every frame.

In this example, the `main` function will contain all the source code responsible for configuring and rendering the scene.
```javascript
<script>
   function main()
   {
```
The program attaches the shaders that will be used to model and render the scene on the Graphics Processing Unit (GPU). The `selector` argument specifies a css class selector that points to the location of the shaders in the HTML.
```javascript
      var view = new Four.Framebuffer();

      var program = new Four.Program({ selector: '.your-shader-class' });
   
      var camera = new Four.PerspectiveCamera({ program: program, location: [50, 50, 50] });

      var light = new Four.Light({
         program: program,
         location: [10, 10, 10]
      });

      var mesh = new Four.Mesh({
         buffers: new Four.VertexArrayObject({
            program: program,
            attributes: ['vec3 position']
         }),
         vertices: [...]
         material: new Four.Material({ program: program, diffuse: 0x9F8A60 })
      });
```
We create a scene, add the mesh to it, and render the scene to the view.
```javascript
      scene = new Four.Scene();
   
      scene.put(mesh);
   
      scene.render(view, camera, function()
      {
         program.bind();
         light.bind();

         scene.rotation += 0.25;
      });
   }
   
   setTimeout(main, 3000);
</script>
```

#### 3. Shaders

Alongside this you need shaders. These are programs that run on the Graphics Processing Unit (GPU) to model and render the data provided by the [mesh](/allotrop3/four/wiki/Mesh). This is developed using the [Graphics Library Shading Language (GLSL)](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) and requires both a [vertex](/allotrop3/four/wiki/VertexShader) and [fragment](/allotrop3/four/wiki/FragmentShader) shader.

The shaders should be included using "shader script tags" in the HTML file.

> The example given demonstrates the use of the [camera](/allotrop3/four/wiki/Camera) [structure](/allotrop3/four/wiki/Structure).

```javascript
<script class="your-shader-class" type="x-shader/x-vertex">
    #version 100

    struct camera
    {
        mat4 projectionMatrix;
        mat4 modelViewMatrix;
        mat3 normalMatrix;
    }

    uniform camera u_camera;

    attribute vec3 a_position;    

    void main()
    {
        gl_Position = camera.projectionMatrix * camera.modelViewMatrix * vec4(a_position, 1.0);
    }
</script>

<script class="your-shader-class" type="x-shader/x-fragment">
    void main()
    {
        gl_FragColor = vec4(1.0);
    }
</script>
```

## Further work

The intention of [Four](https://github.com/allotrop3/four) is to numerically integrate the *forth* dimension, that is time, to create a user-friendly platform for performant physical simulations using General Purpose computing on the Graphics Processing Unit (GPGPU) techniques - read more about this [here](https://en.wikipedia.org/wiki/General-purpose_computing_on_graphics_processing_units).

But before this, [Four](https://github.com/allotrop3/four) still needs some work. So for now, let's start with these:

- Mesh defaults for basic geometries e.g. cube, tetrahederal, sphere etc.
- Reflection mapping
- Shadow mapping
- Normal mapping
- Additional mesh loaders
- Keyframe animation
- Effects - bloom, cel...
- And more...

## Conclusion
