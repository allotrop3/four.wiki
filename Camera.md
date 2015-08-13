## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).Camera

A camera simplifies transforming the perspective of the view, including scaling, rotating and translating, thereby configuring projections into framebuffers or output display.

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `camera` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the camera is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['mat4 projectionMatrix', 'mat4 modelViewMatrix', 'mat3 normalMatrix']` | The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`background` | `vec4` | `[0, 0, 0, 1]` | Specifies the clear value for the color buffers.