## [Entity](/allotrop3/four/wiki/Entity).Program

A program is an object to which shader objects can be attached. This provides a mechanism to specify the shader objects that will be linked to create a program. It also provides a means for checking the compatibility of the shaders that will be used to create a program (for instance, checking the compatibility between a vertex shader and a fragment shader).

```javascript
new Four.Program({ name, vertexShader*, fragmentShader* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | `string` | `program` | Specifies the entities friendly name.
`vertexShader` | [_**`VertexShader`**_](/allotrop3/four/wiki/VertexShader) | | Specifies the vertex shader.
`fragmentShader` | [_**`FragmentShader`**_](/allotrop3/four/wiki/FragmentShader) | | Specifies the fragment shader.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`buffer`** :`WebGLProgram`

The program to which the vertex and fragment shader will be attached.

**`vertexShader`** :[_**`VertexShader`**_](/allotrop3/four/wiki/VertexShader)

The vertex shader.

**`fragmentShader`** :[_**`FragmentShader`**_](/allotrop3/four/wiki/FragmentShader)

The fragment shader.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`link()`**

Links the program by creating executables for the vertex and fragment shader to run on the vertex and fragment processors, respectively.



_`undefined`_ **`bind()`**

Installs the program as part of the current rendering state.



_`undefined|Error`_ **`check()`**

Validates the link status of the program.