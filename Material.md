> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; Material

A material defines the shading of the mesh.

```javascript
new Four.Material({ name, program*, path, uniforms, pattern ambient, diffuse, shading })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `material` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the material is used.
`path` | `string` | `material` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['vec3 ambient', 'vec3 diffuse', 'i shading']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`pattern` | [_**`Texture*`**_](/allotrop3/four/wiki/Texture) | | Specifies the pattern of the material.
`ambient` | `hexdecimal` | `0xFFFFFF` | Specifies the ambient component of the material.
`diffuse` | `hexdecimal` | `0x000000` | Specifies the diffuse component of the material.
`shading` | `string` | `smooth` | Specifies the applied method of shading.

## Classes

- [PhongMaterial](/allotrop3/four/wiki/PhongMaterial)

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

**`image`** :`number`

The sampler unit for the material pattern.

**`ambient`** :`vec3`

The ambient component of the material.

**`diffuse`** :`vec3`

The diffuse component of the material.

**`shading`** :`vec3`

The applied method of shading.

**`pattern`** :[_**`Texture*`**_](/allotrop3/four/wiki/Texture)

The pattern of the material.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

## Shader usage

Below is the shader source code used to implement materials in the vertex shader:

```glsl
struct material
{
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
    int shading;
    float shininess;
    int type;
};

uniform material u_material;
```