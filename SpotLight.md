> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Light](/allotrop3/four/wiki/Light) &raquo; SpotLight

A spot light defines a directional cone-shaped radiation of light to illuminate a specific area.

```javascript
new Four.SpotLight({ name, path, uniforms, ambient, diffuse, specular, attenuation*, exponent*, cutoff*, intensity, location, direction })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `spot.light` | Specifies the entities friendly name.
`path` | _`string`_ | `light` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | _`Array`_ | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'f exponent', 'f cutoff', 'f intensity', _'vec3 location'_, 'vec3 direction']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | _`hexadecimal`_ | `0x000000` | Specifies the ambient component of the light source.
`diffuse` | _`hexadecimal`_ | `0xFFFFFF` | Specifies the diffuse component of the light source.
`specular` | _`hexadecimal`_ | `0XFFFFFF` | Specifies the specular component of the light source.
`attenuation` | _`vec3`_ | | Specifies the coefficient, linear and quadratic elements of the light source.
`exponent` | _`number`_ | | Specifies the fade intensity of the illuminated boundary.
`cutoff` | _`number`_ | | Specifies the cutoff angle between `0` and `90`.
`intensity` | _`number`_ | `1` | Specifies the intensity of the light source.
`location` | _`vec3`_ | `[0, 0, 0]` | Specifies the location of the light source.
`direction` | _`vec3`_ | `[0, 0, 0]` | Specifies the position at which the light aimed.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).

**`attenuation`** :`vec3`

The coefficient, linear and quadratic elements of the light source.

**`exponent`** :`number`

The intensity of the illuminated field boundary.

**`cutoff`** :`number`

The cutoff angle between `0` and `90`.

**`direction`** :`vec3`

The position at which the light is aimed.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).