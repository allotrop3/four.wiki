> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Scene

A scene retains all the meshes in the scene and conducts the rendering routines.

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

_`undefined`_ **`put(mesh*)`**

Add the given mesh to the scene.

Name | Type | Default | Description
--- | --- | --- | ---
`mesh` | [_**`Mesh`**_](/allotrop3/four/wiki/Mesh) | | Specifies the mesh to add to the scene.



_`undefined`_ **`render(target*, camera*, prestep, poststep)`**

Renders the scene and its contents. Notably the last two arguments are pre and post rendering execution routines that run before and after the meshes in the scene have been drawn, respectively.

Name | Type | Default | Description
--- | --- | --- | ---
`target` | [_**`Framebuffer*`**_](/allotrop3/four/wiki/Framebuffer) | | Specifies the render destination of the scene.
`camera` | [_**`Camera*`**_](/allotrop3/four/wiki/Camera) | | Specifies the camera of the scene.
`prestep` | _`boolean|function`_ | `false` | Specifies a pre-rendering execution routine.
`poststep` | _`boolean|function`_ | `false` | Specifies a post-rendering execution routine.