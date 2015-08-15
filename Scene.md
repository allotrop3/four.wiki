## [Entity](/allotrop3/four/wiki/Entity).Scene

```javascript
new Four.Scene({ name })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `scene` | Specifies the entities friendly name.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`meshes`** :`Array`

All the meshes in the scene.

**`scale`** :`vec3`

The scale of the scene.

**`rotation`** :`number`

The rotation of the scene in degrees.

**`translation`** :`vec3`

The translation of the scene.

_`undefined`_ **`put(mesh)`**

Render the mesh to the active framebuffer object.

Name | Type | Default | Description
--- | --- | --- | ---
`mesh ` | [_**`Mesh`**_](/allotrop3/four/wiki/Mesh) | | Specifies the mesh to add to the scene.