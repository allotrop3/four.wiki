> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Uniform

A uniform is a global GLSL variable declared with the `uniform` storage qualifier. These act as parameters that the user of a shader program can pass to that program. They are stored in a program object. Uniforms are so named because they do not change from one execution of a shader program to the next within a particular rendering call. This makes them unlike shader stage inputs and outputs, which are often different for each invocation of a program stage. Supported types include `i`, `vec2i`, `vec3i`, `vec4i`, `f`, `vec2f`, `vec3f`, `vec4f`, `mat2`, `mat3`, and `mat4`.

```javascript
new Four.Uniform({ name, path, uniform*, format* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `uniform` | Specifies the entities friendly name.
`path` | _`string`_ | `undefined` | Specifies the `struct` path in which this uniform can be found.
`uniform` | _`string`_ | | Specifies the uniform variable as is declared in the shader. The name implies the `u_` namespace is used as per the uniform variable naming convention.
`format` | _`number`_ | | Specifies the data format of the uniform - `i | vec2i | vec3i | vec4i | f | vec2f | vec3f | vec4f | mat2 | mat3 | mat4`.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`path`** :`string`

The `struct` path in which this uniform can be found.

**`uniform`** :`string`

The uniform variable as is declared in the shader.

**`location`** :`WebGLUniformLocation`

The location of the uniform in the shader.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`set(program*, value*)`**

Assigns the given value to the uniform.

Name | Type | Default | Description
--- | --- | --- | ---
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) | | Specifies the program in which the uniform is used.
`value` | _`number`_ | | Specifies the value of the uniform.