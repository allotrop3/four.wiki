> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Camera](/allotrop3/four/wiki/Camera) &raquo; OrthographicCamera

An orthographic camera produces a two dimensional projection into framebuffers.

```javascript
new Four.OrthographicCamera({ name, program*, path, uniforms, background, left, right*, top, bottom*, near, far })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `orthographic.camera` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the camera is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['mat4 projectionMatrix', 'mat4 modelViewMatrix', 'mat3 normalMatrix']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`background` | `hexadecimal` | `0x000000` | Specifies the clear value for the color buffers.
`left` | `number` | `-1` | Specifies the left most boundary of the projection.
`right` | `number` | | Specifies the right most boundary of the projection.
`top` | `number` | `-1` | Specifies the top most boundary of the projection.
`bottom` | `number` | | Specifies the bottom most boundary of the projection.
`near` | `number` | `0.1` | Specifies the front most boundary of the projection.
`far` | `number` | `1` | Specifies the back most boundary of the projection.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Camera](/allotrop3/four/wiki/Camera).

**`left`** :`number`

The left most boundary of the projection.

**`right`** :`number`

The right most boundary of the projection.

**`top`** :`number`

The top most boundary of the projection.

**`bottom`** :`number`

The bottom most boundary of the projection.

**`near`** :`number`

The front most boundary of the projection.

**`far`** :`number`

The back most boundary of the projection.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Camera](/allotrop3/four/wiki/Camera).

## Shader usage

Refer to the [Camera](/allotrop3/four/wiki/Camera) class for the shader usage.
