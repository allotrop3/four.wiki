## [Entity](/allotrop3/four/wiki/Entity).MeshLoader

A mesh loader is a mesh file parser that extracts the collections of vertices and faces that define a shape. It may also include data to shade the mesh, such as vertex colors, coordinates and per-vertex/face normals, depending on the mesh file format.

```javascript
new Four.MeshLoader({ name*, path })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | `string` | `mesh.loader` | Specifies the entities friendly name.
`path` | `string` | | Specifies the relative path to the mesh file.

## Classes
- [OBJMeshLoader](/allotrop3/four/wiki/OBJMeshLoader)

## Properties