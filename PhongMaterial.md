> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Material](/allotrop3/four/wiki/Material) &raquo; PhongMaterial

A phong material uses the Blinn-Phong shading model.

```javascript
new Four.PhongMaterial({ name, path, uniforms, ambient, diffuse, specular, shading, shininess })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `phong.material` | Specifies the entities friendly name.
`path` | _`string`_ | `material` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | _`Array`_ | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'f shininess', 'i shading']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | _`hexdecimal`_ | `0xFFFFFF` | Specifies the ambient component of the material.
`diffuse` | _`hexdecimal`_ | `0x000000` | Specifies the diffuse component of the material.
`specular` | _`hexdecimal`_ | `0xFFFFFF` | Specifies the specular component of the material.
`shading` | _`string`_ | `smooth` | Specifies the applied method of shading.
`shininess` | _`numner`_ | `75` | Specifies the shininess of the material.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Material](/allotrop3/four/wiki/Material).

**`specular`** :`vec3`

The specular component of the material.

**`shininess`** :`vec3`

The shininess of the material.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Material](/allotrop3/four/wiki/Material).