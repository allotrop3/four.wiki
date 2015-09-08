> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Mesh

A mesh is a collection of vertices and faces that define the construction of a shape. It further includes data to shade the mesh, such as vertex colors, texture mapping coordinates and per-vertex/face normals.

```javascript
new Four.Mesh({ name, vao, loader, vertices, colors, uvs, normals, indices, usage, material* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `mesh` | Specifies the entities friendly name.
`vao` | [_**`VertexArrayObject`**_](/allotrop3/four/wiki/VertexArrayObject) | `undefined` | Specifies the vertex array object via which the mesh data is stored and sent to the shader.
`loader` | [_**`MeshLoader*`**_](/allotrop3/four/wiki/MeshLoader) | `undefined` | Specifies a mesh loader from which to get the vertex data for the mesh.
`vertices` | _`Array`_ | `[]` | Specifies the mesh vertex positions.
`colors` | _`Array`_ | `[]` | Specifies the mesh vertex colors.
`uvs` | _`Array`_ | `[]` | Specifies the mesh vertex texture mapping coordinates.
`normals` | _`Array`_ | `[]` | Specifies the mesh vertex normals.
`indices` | _`boolean|Uint16Array`_ | `false` | Specifies the indices used to construct the primitives if it uses an element array buffer object. If it does not, this value is set to `false`. The initial value is `false`.
`usage` | _`number`_ | `gl.STATIC_DRAW` | Specifies the expected usage pattern of the data store.
`material` | [_**`Material*`**_](/allotrop3/four/wiki/Material) | | Specifies the visual make-up of the mesh.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`vao`** :[_**`VertexArrayObject`**_](/allotrop3/four/wiki/VertexArrayObject)

The vertex array object via which the mesh data is stored and sent to the shader.

**`vertices`** :`Array`

The mesh vertex positions.

**`colors`** :`Array`

The mesh vertex colors.

**`uvs`** :`Array`

The mesh vertex texture mapping coordinates.

**`normals`** :`Array`

The mesh vertex normals.

**`indices`** :`boolean|Uint16Array`

The indices used to construct the primitives if it uses an element array buffer object. If it does not, this value is set to `false`. The initial value is `false`.

**`usage`** :`number`

The expected usage pattern of the data store.

**`material`** :[_**`Material*`**_](/allotrop3/four/wiki/Material)

The visual make-up of the mesh.

**`scale`** :`vec3`

The scale of the mesh.

**`rotation`** :`number`

The rotation of the mesh in degrees.

**`translation`** :`vec3`

The translation of the mesh.

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`draw({ primitive, offset, count })`**

Render the mesh to the active framebuffer object.

Name | Type | Default | Description
--- | --- | --- | ---
`primitive` | `number` | `gl.TRIANGLES` | Specifies what kind of primitives to render - `LINES | LINE_STRIP | LINE_LOOP | TRIANGLE_STRIP | TRIANGLE_FAN | POINTS`
`offset` | `number` | `0` | Specifies the starting index in the enabled arrays.
`count` | `boolean|number` | `this.count` | Specifies the number of vertices/indices to be rendered. The default value is the computed length of the bound vertex array buffers.