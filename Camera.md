> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; Camera

A camera simplifies transforming the perspective of the view, including scaling, rotating and translating, thereby configuring projections into framebuffers or output display.

```javascript
new Four.Camera({ name, program*, path, uniforms, background })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `camera` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the camera is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['mat4 projectionMatrix', 'mat4 modelViewMatrix', 'mat3 normalMatrix']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`background` | `hexadecimal` | `0x000000` | Specifies the clear value for the color buffers.

## Classes

- [OrthographicCamera](/allotrop3/four/wiki/OrthographicCamera)
- [PerspectiveCamera](/allotrop3/four/wiki/PerspectiveCamera)

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

**`background`** :`vec3`

The clear value for the color buffers.

**`modelViewMatrix`** :`mat4`

The modelview matrix contains modeling and viewing transformations, which transform object space coordinates into eye space coordinates.

**`projectionMatrix`** :`mat4`

The projection matrix contains the transformation calls it needs to transform eye space coordinates into clip coordinates.

**`normalMatrix`** :`mat4`

The normal matrix is the transpose of the modelview matrix. It is used to orient vertex normals correctly based on the on the transformation of its governing mesh.

**`stack`** :`Array`

The view transformation stack to retain saved modelview states.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

_`undefined`_ **`save()`**

Save the current state of the camera into the view transformation stack.



_`undefined`_ **`restore()`**

Revert the current view state to the previously saved state in view transformation stack.



_`undefined`_ **`scale(scaleX*, scaleY*, scaleZ*)`**

Zoom the camera by a given multiplier.

Name | Type | Default | Description
--- | --- | --- | ---
`scaleX` | `number` | | Specifies the scale multiplier along the x axis.
`scaleY` | `number` | | Specifies the scale multiplier along the y axis.
`scaleZ` | `number` | | Specifies the scale multiplier along the z axis.



_`undefined`_ **`scaleX(scale*)`**

Zoom the camera by a given multiplier along the x axis.

Name | Type | Default | Description
--- | --- | --- | ---
`scale` | `number` | | Specifies the scale multiplier along the x axis.



_`undefined`_ **`scaleY(scale*)`**

Zoom the camera by a given multiplier along the y axis.

Name | Type | Default | Description
--- | --- | --- | ---
`scale` | `number` | | Specifies the scale multiplier along the y axis.



_`undefined`_ **`scaleZ(scale*)`**

Zoom the camera by a given multiplier along the z axis.

Name | Type | Default | Description
--- | --- | --- | ---
`scale` | `number` | | Specifies the scale multiplier along the z axis.



_`undefined`_ **`rotate(rotation*, pivot)`**

Rotate the camera by a given amount around the given axis.

Name | Type | Default | Description
--- | --- | --- | ---
`rotation` | `number` | | Specifies the rotation in degrees around the given pivot.
`pivot` | `string` | `y` | Specifies the axis around which to rotate.



_`undefined`_ **`rotateX(rotation*)`**

Rotate the camera by a given amount around the x axis.

Name | Type | Default | Description
--- | --- | --- | ---
`rotation` | `number` | | Specifies the rotation in degrees around the x axis.



_`undefined`_ **`rotateY(rotation*)`**

Rotate the camera by a given amount around the y axis.

Name | Type | Default | Description
--- | --- | --- | ---
`rotation` | `number` | | Specifies the rotation in degrees around the y axis.



_`undefined`_ **`rotateZ(rotation*)`**

Rotate the camera by a given amount around the z axis.

Name | Type | Default | Description
--- | --- | --- | ---
`rotation` | `number` | | Specifies the rotation in degrees around the z axis.



_`undefined`_ **`translate(translateX, translateY, translateZ)`**

Translate the camera by given translation units.

Name | Type | Default | Description
--- | --- | --- | ---
`translateX` | `number` | | Specifies the translation along the x axis.
`translateY` | `number` | | Specifies the translation along the y axis.
`translateZ` | `number` | | Specifies the translation along the z axis.



_`undefined`_ **`translateX(translate)`**

Translate the camera by given translation units along the x axis.

Name | Type | Default | Description
--- | --- | --- | ---
`translate` | `number` | | Specifies the translation along the x axis.



_`undefined`_ **`translateY(translate)`**

Translate the camera by given translation units along the y axis.

Name | Type | Default | Description
--- | --- | --- | ---
`translate` | `number` | | Specifies the translation along the y axis.



_`undefined`_ **`translateZ(translate)`**

Translate the camera by given translation units along the z axis.

Name | Type | Default | Description
--- | --- | --- | ---
`translate` | `number` | | Specifies the translation along the z axis.

## Shader usage

Below is the shader source code used to implement a camera projection in the vertex shader:

```glsl
struct camera
{
    mat4 projectionMatrix;
    mat4 modelViewMatrix;
    mat3 normalMatrix;
}

uniform camera u_camera;

void main()
{
    gl_Position =
        u_camera.projectionMatrix *
        u_camera.modelViewMatrix *
        {your vertex position attribute};
}
```