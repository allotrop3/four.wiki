<img src="http://allotrop3.github.io/four/images/four.jpg">

WebGL has been around for a good few years now and we have watched it mature into the reliable and widely supported graphics technology it is today. With advocates like Google and Firefox, and Microsoft as of late, it is difficult to imagine a web without it. 

Since its specification was finalised in 2011, it has gained an enormous following. With the help of frameworks like [ThreeJS](http://threejs.org/), [BabylonJS](http://www.babylonjs.com/) and [Play Canvas](https://playcanvas.com/), this area has become less daunting. Thanks to them it is much easier to pick up, but it still requires some study as it is a different discipline altogether.

Most of us have heard about WebGL, and some reading this, maybe not at all. This article will continue to introduce WebGL and how Four joins the ranks in helping to make WebGL more accessible, differently.

## What is WebGL?

WebGL is a graphics API based on the Open Graphics Library for Embedded Systems (OpenGL ES 2.0). This allows for three dimensional rendering in a supported web browser using the HTML `canvas` element. The OpenGL ES 2.0 specification was chosen in lieu of the fact it was a reputable open-standard for computer graphics and, more importantly, as the name suggests, it was designed to perform optimally on embedded devices, such as mobiles and tablets. This was crucial given the broad device accessibility of modern browsers.

The API itself is exposed through JavaScript (JS), the use of which can be repetitive and complex as the nature of typical OpenGL-based applications imposed programming design paradigms and data structures this language was not prepared for; from object-oriented programming; to unary operators that enabled fast matrix manipulation; to the multiple cores they executed on. This can be problematic for physical simulations dependent on the manipulation of large matrix structures. This is where Four comes in.

## Introducing Four

Over the past three years working in the realms of web-based physics simulations using WebGL, I have realised the lack of a web-based physics engine. And, as the latter issue above suggests, perhaps this was due to the limited resources available to JavaScript. The intention of Four, therefore, is to expose another resource, the powerful parallel multi-core processor architecture of the Graphics Processing Unit (GPU) using General Purpose computing on the Graphics Processing Unit (GPGPU) - read more about this [here](https://en.wikipedia.org/wiki/General-purpose_computing_on_graphics_processing_units).

GPU's today, on average, have hundreds of processors ripe for the manipulation of large data structures. This opens up the web to a world of performant three dimensional physical simulations not possible otherwise; a few of which will be coming soon out of the box. But before then, we need a firm foundation to support it and this is the foundation of Four.

## How Four is structured

Fundamental to the framework are the three levels of abstractions, namely Bedrock, Masonry and Rest. It begins by abstracting away the repetition and complexity to hasten and simplify getting started whilst still exposing the flexibility you would have using the WebGL API directly. Each one uses the one below to build more efficient programming interfaces. This allows you, as the developer, to focus on what is important: **getting something on the screen**.

### Bedrock

The Bedrock layer reflects, closely, the language of the WebGL API. Here lie the scaffolding classes one would use to setup shaders, link programs, and configure framebuffer render targets. Notably the classes defined map directly to the language of the WebGL API; including attributes; uniforms; structures; shaders; programs and more. A few are explained here: 

- **Shaders** are used used to maintain the source code that define the rendering routines.
- **Programs** are objects to which shader objects can be attached.
- **Attributes** maintain the variables defined in the shader source code with the `attribute` storage qualifier.
- **Uniforms** maintain the variables defined in the shader source code with the `uniform` storage qualifier.
- **Framebuffers** create render targets for your Four application. A generic framebuffer instance establishes a reference to the canvas viewport as the destination for rendering.
- **Textures** are storage containers for images usually mapped onto meshes to fake various details.
- **Vertex Array Objects** maintain the storage buffers for the vertex data to be processed in the shaders.

### Masonry

Above the Bedrock layer reside the Masonry classes. These use the Bedrock layer to abstract new concepts to achieve various tasks; from rendering meshes to architecting structures.

Structures are particularly noteworthy. They employ a similar “grouping” nature of the `struct` in shaders in that they collate uniforms - e.g. lights and cameras. A camera has, among others, a projection matrix, model view matrix and a normal matrix; all of which exist as uniforms in the shader to render meshes. A structure for a camera, in this instance, would generate the given uniforms and assume their values to exist within properties of the structure using the same name. Subsequently binding a structure would automate applying these values to the generated uniforms. What makes this appealing is the ability to expose additional functionality through the camera structure for the eventual computation and update of its uniforms at render time.

### Rest

At the topmost layer is the Rest abstraction. This uses the abstractions below to further simplify their use.

## Getting started with Four

Download [Four](http://allotrop3.github.io/four/demo/scripts/four.min.js) and include the script in your project.

> Four uses the gl-matrix library for matrix and vector manipulation; which is included in the framework. The documentation for the gl-matrix library can be found [here](http://glmatrix.net/docs/2.2.0/).

```javascript
<script type="text/javascript" src="path/to/four.min.js"></script>
```

### How to use it

There are three parts to scripting a Four application. Firstly, the canvas, secondly, the JavaScript, and thirdly, the shaders.

#### The canvas

The `canvas` is the viewport to which the final scene will be rendered. Include an HTML `canavs` element in your project. If no default `width` or `height` attributes are set, the framework assumes their respective window size.

```html
<canvas width=“500” height=“500”></canvas>
```

#### The script

A handler for the `canvas` viewport is created using a [framebuffer](/allotrop3/four/wiki/Framebuffer).
```javascript
var view = new Four.Framebuffer();
```
The program attaches the shaders that will be used to model and render the scene. The `selector` argument specifies a css class selector that points to the location of the shaders in the HTML.
```javascript
var program = new Four.Program({ selector: '.your-shader-class' });
```

We further construct a mesh shape to visualise; a light source to illuminate the scene; and a three dimensional perspective projection through which to view it.
```javascript
var camera = new Four.PerspectiveCamera({ program: program, location: [50, 50, 50] });
var light = new Four.Light({ program: program, location: [10, 10, 10] });
var mesh = new Four.Mesh({
    buffers: new Four.VertexArrayObject({ program: program, attributes: ['vec3 position'] }),
    vertices: […]
    material: new Four.Material({ program: program, diffuse: 0x9F8A60 })
});
```

The final snippet adds the mesh to a scene and renders it to the view. The pre-render execution routine of the scene 
rotates the scene around the mesh 0.25 degrees every frame.
```javascript
scene = new Four.Scene();

scene.put(mesh);
scene.render(view, camera, function() {
    program.bind();
    light.bind();

    scene.rotation += 0.25;
});
```

#### The other script

Alongside the canvas and JavaScript you need the shader scripts. These are programs that run on the GPU to model and render the data provided by the [mesh](/allotrop3/four/wiki/Mesh). This is developed using the [Graphics Library Shading Language (GLSL)](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) and requires both a [vertex](/allotrop3/four/wiki/VertexShader) and [fragment](/allotrop3/four/wiki/FragmentShader) shader.

The shaders should be included using “shader script tags” in the HTML file. Note their classes should have the same value as the selector passed to the program in the JavaScript above. Apply the same class to a combination of a vertex and fragment shader to link a program.

> The example below demonstrates the use of the [camera](/allotrop3/four/wiki/Camera) [structure](/allotrop3/four/wiki/Structure).

The vertex shader executes once for every vertex passed through the position attribute `a_position`. The output of the vertex shader is assigned to the built-in variable, `gl_Position`.
```javascript
<script class="your-shader-class" type="x-shader/x-vertex">
    #version 100
    precision lowp float;

    struct camera {
        mat4 projectionMatrix;
        mat4 modelViewMatrix;
        mat3 normalMatrix;
    }

    uniform camera u_camera;
    attribute vec3 a_position;    

    void main() {
        gl_Position = camera.projectionMatrix * camera.modelViewMatrix * vec4(a_position, 1.0);
    }
</script>
```
Between the vertex and fragment processors, there are two things that need to happen before the scene can be rendered. Firstly the vertices are connected to construct the mesh using the outputted vertices from the vertex processor, and secondly fragments are computed to be subsequently shaded with the colour outputted by the fragment processor in `gl_FragColor`.
```javascript
<script class="your-shader-class" type="x-shader/x-fragment">
	#version 100 
    precision lowp float;
    
    void main() {
        gl_FragColor = vec4(1.0);
    }
</script>
```
With our rendering pipeline completed, our scene can be rendered to the view.

## The future of Four

Four still needs some work before we move on to the physical simulations. So for now, let’s start with these:

- Mesh defaults for basic geometries e.g. cube, tetrahederal, sphere etc.
- Reflection mapping
- Shadow mapping
- Normal mapping
- Additional mesh loaders
- Keyframe animation
- Effects - bloom, cel…
- And more…

## Conclusion

Four hopes to serve as the goto physics engine for the web. It is also a great framework to start learning the fundamentals of graphics applications thanks to its various levels of abstractions as it encourages developers to breakdown into the abstractions to increase their understanding of how graphics applications function. 