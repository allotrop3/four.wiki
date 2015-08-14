## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).[Material](/allotrop3/four/wiki/Material).PhongMaterial

A phong material uses the Blinn-Phong shading model.

```javascript
new Four.PhongMaterial({ name, program*, path, uniforms, ambient*, diffuse*, specular*, shading, shininess })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `phong.material` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the material is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'f shininess', 'i shading']` | The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | `vec3` | | Specifies the ambient component of the material.
`diffuse` | `vec3` | | Specifies the diffuse component of the material.
`specular` | `vec3` | | Specifies the specular component of the material.
`shading` | `string` | | Specifies the applied method of shading.
`shininess` | `numner` | `75` | Specifies the shininess of the material.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Material](/allotrop3/four/wiki/Material).

**`specular`** :`vec3`

The specular component of the material.

**`shininess`** :`vec3`

The shininess of the material.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Material](/allotrop3/four/wiki/Material).