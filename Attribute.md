## [Entity](/allotrop3/four/wiki/Entity).Attribute

A attribute is a GLSL variable declared with the `attribute` storage qualifier. This provides a wrapper to simplify locating, enabling and disabling generic vertex attributes. Vertex attributes are used to communicate from "outside" to the vertex shader. Unlike uniform variables, values are provided per vertex (and not globally for all vertices). Each generic vertex attribute array is initially disabled and isn't accessed when `gl[drawElements|drawArrays]` is called.

> [Attribute.js](https://github.com/allotrop3/four/blob/master/src/scripts/Attribute.js)

```javascript
new Four.Attribute({ name, program*, attribute*, length, format, normalize, offset })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `attribute` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) | | Specifies the program in which the generic vertex attribute is used.
`attribute` | _`string`_ | | Specifies the generic vertex attribute variable as is declared in the shader. The name implies the `a_` namespace is used as per the attribute variable naming convention.
`length` | _`number`_ | | Specifies the number of components per generic vertex attribute. Must be 1, 2, 3, 4.
`format` | _`number`_ | `gl.FLOAT` | Specifies the data type of each component in the array.
`normalized` | _`boolean`_ | `false` | Specifies whether fixed-point data values should be normalized (`true`) or converted directly as fixed-point values (`false`) when they are accessed.
`offset` | _`number`_ | `0` | Specifies the offset of the first component of the first generic vertex attribute in the array in the data store of the buffer currently bound to the `gl.ARRAY_BUFFER`. The initial value is `0`.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`attribute`** :`string`

The generic vertex attribute variable as is declared in the shader.

**`location`** :`number`

The index of the generic vertex attribute.

**`length`** :`number`

The number of components per generic vertex attribute. Must be 1, 2, 3, 4.

**`format`** :`number`

The data type of each component in the array.

**`normalized`** :`number`

Specifies whether fixed-point data values should be normalized (`true`) or converted directly as fixed-point values (false) when they are accessed.

**`offset`** :`number`

The offset of the first component of the first generic vertex attribute in the array in the data store of the buffer currently bound to the `gl.ARRAY_BUFFER`. The initial value is `0`.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`number`_ **`getByteCount(bytes)`**

Compute and return the number of occupying bytes.

Name | Type | Default | Description
--- | --- | --- | ---
`bytes` | `number ` | | Specifies the number of bytes per component.



_`undefined`_ **`enable(stride)`**

Enable the generic vertex attribute and define an array of generic vertex attribute data.

Name | Type | Default | Description
--- | --- | --- | ---
`stride` | `number ` | `0` | Specifies the byte offset between consecutive generic vertex attributes. If `stride` is `0`, the generic vertex attributes are understood to be tightly packed in the array. The initial value is `0`.



_`undefined`_ **`disable()`**

Disable the generic vertex attribute array.