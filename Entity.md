# Entity

Entity is the base class from which all classes in the framework inherit.

```javascript
new Four.Entity({ name })
```

| Name | Type | Attributes | Default | Description
--- | --- | --- | --- | ---
| `name` | `string` | _optional_ | `entity` | Specifies the entities friendly name.

## Classes

- Attribute
- Fluid
- Framebuffer
- Mesh
- MeshLoader
- Program
- Renderbuffer
- Renderer
- Shader
- Structure
- Texture
- Uniform
- VertexArrayObject

## Members

**`basename`** :`string`

The entities' friendly name without the auto-generated index.

**`name`** :`string`

The entities` friendly name.

## Methods

**`index(name)`** → `{string}`

Auto-generate the entities index based on the number of instantiations of its basename.

Name | Type | Description
--- | --- | ---
`name` | `string` | Specifies the entities friendly name.

**`is(identity)`** → `{boolean}`

Validate the identity of an entity against the given identity.

Name | Type | Description
--- | --- | ---
identity | boolean | Specifies the entity name to check against.