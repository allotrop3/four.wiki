> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; MeshLoader

A mesh loader is a mesh file parser that extracts the collections of vertices and faces that define a shape. It may also include data to shade the mesh, such as vertex colors, coordinates and per-vertex/face normals, depending on the mesh file format.

```javascript
new Four.MeshLoader({ name, path* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `mesh.loader` | Specifies the entities friendly name.
`path` | _`string`_ | | Specifies the relative path to the mesh file.

## Classes
- [OBJMeshLoader](/allotrop3/four/wiki/OBJMeshLoader)

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`request`** :`Promise`

The mesh loader xhr promise handler to help emulate synchronous behaviour (callback execution).

**`vertices`** :`Array`

The mesh vertex positions.

**`uvs`** :`Array`

The mesh vertex texture mapping coordinates.

**`normals`** :`Array`

The mesh vertex normals.

**`indices`** :`Array`

The indices used to construct the primitives.

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity).