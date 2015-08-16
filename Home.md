# <img src="https://github.com/allotrop3/four/blob/master/public/images/four-icon.png" alt="Four" height="30px"> Four

Four is a WebGL framework that abstracts the low-level API to a quickly usable interface.

It uses the gl-matrix library, which is also included in the framework. The documentation for the gl-matrix librabry can be found [here](http://glmatrix.net/docs/2.2.0/).

<iframe src="https://github.com/allotrop3/four/blob/master/public/index.html"></iframe>

## Getting started

Simply download [Four](https://github.com/allotrop3/four/tree/master/public/scripts/four.min.js) and include the script in your project.

```javascript
<script type="text/javascript" src="path/to/four.min.js"></script>
```

Also be sure to include an HTML `canavs` element in your project. If no default `width` or `height` attributes are set, the framework assumes their respective window dimension.

```html
<canvas width="500" height="500"></canvas>
```

### Example

The following example assumes an OBJ mesh file loader to import a mesh into the scene. It further constructs a point light source and a three dimensional perspective projection to illuminate and visualise the scene, respectively. The scenes pre-render execution routine simply rotates the scene around the mesh.

```javascript
<script>
   var meshLoader = new Four.OBJMeshLoader({ path: '../path/to/mesh.obj' });

   function main()
   {
      var program = new Four.Program({ selector: '.class-to-shaders' });
   
      var pointLight = new Four.PointLight({ program: program, attenuation: [0.025, 0.01, 0.00025], location: [10, 15, 10] });
   
      var view = new Four.Framebuffer();
   
      var camera = new Four.PerspectiveCamera({ program: program, location: [40, 30, 40] });
      
      var mesh = new Four.Mesh({
         buffers: new Four.VertexArrayObject({ program: program, attributes: ['vec3 position', 'vec3 normal'] }),
         vertices: meshLoader.vertices,
         normals: meshLoader.normals,
         material: new Four.Material({ program: program, diffuse: 0x9F8A60 })
      });
   
      scene = new Four.Scene();
   
      scene.put(mesh);
   
      scene.render(view, camera, function()
      {
         scene.rotation += 0.25;
      });
   }
   
   setTimeout(main, 3000);
</script>
```