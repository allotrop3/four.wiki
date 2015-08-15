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

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`put(mesh)`**

Add the given mesh to the scene.

Name | Type | Default | Description
--- | --- | --- | ---
`mesh ` | [_**`Mesh`**_](/allotrop3/four/wiki/Mesh) | | Specifies the mesh to add to the scene.