> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Shader

A shader is used to maintain the source code strings that define a shader. Two types of shader are supported. A shader of type `gl.VERTEX_SHADER` is a shader that is intended to run on the programmable vertex processor. A shader of type `gl.FRAGMENT_SHADER` is a shader that is intended to run on the programmable fragment processor.

```javascript
new Four.Shader({ name, selector* }, type*)
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `shader` | Specifies the entities friendly name.
`selector` | _`string`_ | | Specifies a css class selector that points to the location of the shader in the HTML.
`type` | _`number`_ | | Specifies the type of shader.

## Classes

- [VertexShader](/allotrop3/four/wiki/VertexShader)
- [FragmentShader](/allotrop3/four/wiki/FragmentShader)

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`buffer`** :`WebGLShader`

The shader object.

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity).

_`undefined|Error`_ **`check()`**

Validates the compile status of the shader.