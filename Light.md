> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; Light

A light source to globally illuminate the scene.

```javascript
new Four.Light({ name, program*, path, uniforms, ambient, diffuse, specular, intensity, location })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `light` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the light is used.
`path` | `string` | `light` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'f intensity', 'vec3 location']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | `hexadecimal` | `0x000000` | Specifies the ambient component of the light source.
`diffuse` | `hexadecimal` | `0xFFFFFF` | Specifies the diffuse component of the light source.
`specular` | `hexadecimal` | `0XFFFFFF` | Specifies the specular component of the light source.
`intensity` | `number` | `1` | Specifies the intensity of the light source.
`location` | `vec3` | `[0, 0, 0]` | Specifies the location of the light source.

## Classes

- [DirectionalLight](/allotrop3/four/wiki/DirectionalLight)
- [PointLight](/allotrop3/four/wiki/PointLight)
- [SpotLight](/allotrop3/four/wiki/SpotLight)

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

**`ambient`** :`vec3`

The ambient component of the light source.

**`diffuse`** :`vec3`

The diffuse component of the light source.

**`specular`** :`vec3`

The specular component of the light source.

**`intensity`** :`number`

The light intensity of the light source.

**`location`** :`vec3`

The location of the light source.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

## Shader usage

There are currently two forms of lights available in Four, namely, point lights and spot lights. Each light has a given type number that can be used to check against for different lighting. Have a look below at how this can be implemented in your fragment shader:

```glsl
void main()
{
    vec3 color = vec3(0.0);

    // Directional light
    if (u_light.type == 1)
    {
        // todo
    }

    // Point light
    if (u_light.type == 2)
    {
        color = pointLight(vec3(0.0));
    }

    // Spot light
    if (u_light.type == 3)
    {
        color = spotLight(vec3(0.0));
    }

    gl_FragColor = vec4(color, 1.0);
}
```