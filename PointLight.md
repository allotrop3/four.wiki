> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Light](/allotrop3/four/wiki/Light) &raquo; PointLight

A point light radiates light in all directions from the given location, however has a limited reach.

```javascript
new Four.PointLight({ name, path, uniforms, ambient, diffuse, specular, attenuation*, intensity, location })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `point.light` | Specifies the entities friendly name.
`path` | _`string`_ | `light` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | _`Array`_ | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'vec3 fade', 'f intensity', 'vec3 location']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | _`hexadecimal`_ | `0x000000` | Specifies the ambient component of the light source.
`diffuse` | _`hexadecimal`_ | `0xFFFFFF` | Specifies the diffuse component of the light source.
`specular` | _`hexadecimal`_ | `0XFFFFFF` | Specifies the specular component of the light source.
`attenuation` | _`vec3`_ | | Specifies the coefficient, linear and quadratic elements of the light source.
`intensity` | _`number`_ | `1` | Specifies the intensity of the light source.
`location` | _`vec3`_ | `[0, 0, 0]` | Specifies the location of the light source.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).

**`attenuation`** :`vec3`

The coefficient, linear and quadratic elements of the light source.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).