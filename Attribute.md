# Entity.Attribute

This provides a wrapper to simplify locating, enabling and disabling generic vertex attributes. Vertex attributes are used to communicate from "outside" to the vertex shader. Unlike uniform variables, values are provided per vertex (and not globally for all vertices). Each generic vertex attribute array is initially disabled and isn't accessed when `gl[drawElements|drawArrays]` is called.

```javascript
new Four.Attribute({ name })
```

_optional_ `string` `name` - Specifies the entities friendly name.  
_required_ `program` **`Entity.Program`** - Specifies the program in which the generic vertex attribute is used.

Type | Parameter | Default | Description
--- | --- | --- | ---
_`string`_ | `name` | `attribute` | Specifies the entities friendly name.
_**`Entity.Program`**_ | `program` | | Specifies the program in which the generic vertex attribute is used.
_`string`_ | `attribute` | | Specifies the generic vertex attribute name as used in the shader.
_`number`_ | `length` | | Specifies the number of components per generic vertex attribute. Must be 1, 2, 3, 4.
_`number`_ | `format` | `gl.FLOAT` | Specifies the data type of each component in the array.
_`boolean`_ | `normalized` | `false` | Specifies whether fixed-point data values should be normalized (`true`) or converted directly as fixed-point values (`false`) when they are accessed.
_`number`_ | `offset` | `0` | Specifies the offset of the first component of the first generic vertex attribute in the array in the data store of the buffer currently bound to the `gl.ARRAY_BUFFER`. The initial value is `0`.