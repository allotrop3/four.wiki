# Entity.Attribute

This provides a wrapper to simplify locating, enabling and disabling generic vertex attributes. Vertex attributes are used to communicate from "outside" to the vertex shader. Unlike uniform variables, values are provided per vertex (and not globally for all vertices). Each generic vertex attribute array is initially disabled and isn't accessed when `gl[drawElements|drawArrays]` is called.

```javascript
new Four.Attribute({ name })
```

Name | Type | Attributes | Default | Description
--- | --- | --- | --- | ---
`name` | `string` | _optional_ | attribute | Specifies the entities friendly name.
`program` | **Entity.Program** | _required_ | | Specifies the program in which the generic vertex attribute is used.
`attribute` | `string` | _required_ | | Specifies the generic vertex attribute name as used in the shader.
`length` | `number` | _required_ | | Specifies the number of components per generic vertex attribute. Must be 1, 2, 3, 4.
`format` | `number` | _optional_ | `gl.FLOAT` | Specifies the data type of each component in the array.
`normalized` | `boolean` | _optional_ | `false` | Specifies whether fixed-point data values should be normalised (`true`) or converted directly as fixed-point values (`false`) when they are accessed.
`offset` | `number` | _optional_ | `0` | Specifies the offset of the first component of the first generic vertex attribute in the array in the data store of the buffer currently bound to the `gl.ARRAY_BUFFER`. The initial value is `0`.