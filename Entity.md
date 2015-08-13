# Entity

Entity is the base class from which all classes in the framework inherit. On instantiation of an Entity, an index is automatically generated to prevent naming conflicts e.g. `entity.01`.

```javascript
new Four.Entity({ name* })
```

Name | Type | Default | Description
--- | --- | --- | --- | ---
`name` | _`string`_ | `entity` | Specifies the entities friendly name.

## Classes

- [Attribute](/allotrop3/four/wiki/Attribute)
- [Fluid](/allotrop3/four/wiki/Fluid)
- [Framebuffer](/allotrop3/four/wiki/Framebuffer)
- [Mesh](/allotrop3/four/wiki/Mesh)
- [MeshLoader](/allotrop3/four/wiki/MeshLoader)
- [Program](/allotrop3/four/wiki/Program)
- [Renderbuffer](/allotrop3/four/wiki/Renderbuffer)
- [Renderer](/allotrop3/four/wiki/Renderer)
- [Shader](/allotrop3/four/wiki/Shader)
- [Structure](/allotrop3/four/wiki/Structure)
- [Texture](/allotrop3/four/wiki/Texture)
- [Uniform](/allotrop3/four/wiki/Uniform)
- [VertexArrayObject](/allotrop3/four/wiki/VertexArrayObject)

## Properties

**`basename`** :`string`

The entities' friendly name without the auto-generated index.

**`name`** :`string`

The entities` friendly name.

## Methods

_`string`_ **`index(name)`**

Auto-generate the entities index based on the number of instantiations of its basename.

Name | Type | Default | Description
--- | --- | --- | ---
`name` | `string` | | Specifies the entities friendly name.

---------

_`boolean`_ **`is(identity)`**

Validate the identity of an entity against the given identity.

Name | Type | Default | Description
--- | --- | --- | ---
`identity` | _`boolean`_ | | Specifies the entity name to check against.