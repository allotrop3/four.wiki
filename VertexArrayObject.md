> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; VertexArrayObject

A vertex array object (VAO) stores all of the state needed to supply vertex data (with one minor exception noted below). It stores the format of the vertex data as well as the buffer objects providing the vertex data arrays. Note that VAO's do not copy, freeze or store the contents of the referenced buffers - if you change any of the data in the buffers referenced by an existing VAO, those changes will be seen by users of the VAO.

```javascript
new Four.Camera({ name, program*, indexed, view, attributes })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `vertex.array.object` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) | | Specifies the program in which the attributes should be located.
`indexed` | `boolean` | `false` | Specifies the usage of an element array buffer.
`view` | `ArrayBuffer` | `Float32Array` | Specifies a reference to an array buffer view.
`attributes` | `Array` | `[]` | Specifies a collection of generic vertex attributes as is declared in the shader. The names imply the `a_` namespace is used as per the attribute variable naming convention.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`primary`** :`WebGLBuffer`

The vertex array buffer object.

**`secondary`** :`WebGLBuffer`

The vertex element array buffer object.

**`indexed`** :`boolean`

Specifies the usage of an element array buffer.

**`stride`** :`number`

The collective byte count per vertex attributes.

**`view`** :`ArrayBuffer`

The reference to an array buffer view.

**`attributes`** :`Array`

The collection of attributes.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`bind()`**

Bind and enable the vertex buffer objects and attributes, respectively.



_`undefined`_ **`unbind()`**

Unbind and disable the vertex buffer objects and attributes respectively.