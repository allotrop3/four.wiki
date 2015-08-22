> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Camera](/allotrop3/four/wiki/Camera) &raquo; PerspectiveCamera

An perspective camera produces a three dimensional projection into framebuffers.

```javascript
new Four.PerspectiveCamera({ name, program*, path, uniforms, background, width, height, fov, near, far, direction, location*, up* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `perspective.camera` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the camera is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['mat4 projectionMatrix', 'mat4 modelViewMatrix', 'mat3 normalMatrix']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`background` | `hexadecimal` | `0x000000` | Specifies the clear value for the color buffers.
`width` | `number` | `gl.canvas.width` | Specifies the projection width. The initial value is set to the width of the canvas.
`height` | `number` | `gl.canvas.height` | Specifies the projection height. The initial value is set to the height of the canvas.
`fov` | `number` | `45` | Specifies the field of view of the projection.
`near` | `number` | `0.1` | Specifies the front most boundary of the projection.
`far` | `number` | `1000` | Specifies the back most boundary of the projection.
`direction` | `vec3` | `[0, 0, 0]` | Specifies the position at which the projection is aimed.
`location` | `vec3` | | Specifies the position of the projection.
`up` | `vec3` | `[0, 1, 0]` | Specifies the orientation of the projection.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Camera](/allotrop3/four/wiki/Camera).

**`width`** :`number`

The projection width. The initial value is set to the width of the canvas.

**`height`** :`number`

The projection height. The initial value is set to the height of the canvas.

**`fov`** :`number`

The field of view of the projection.

**`ratio`** :`number`

The aspect ratio of the projection. The initial value is the division of the width and height of the projection.

**`near`** :`number`

The front most boundary of the projection.

**`far`** :`number`

The back most boundary of the projection.

**`direction`** :`vec3`

The position at which the projection is aimed.

**`location`** :`vec3`

The position of the projection.

**`up`** :`vec3`

The orientation of the projection.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Camera](/allotrop3/four/wiki/Camera).

## Shader usage

Refer to the [Camera](/allotrop3/four/wiki/Camera) class for the shader usage.