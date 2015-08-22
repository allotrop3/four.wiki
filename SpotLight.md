> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Light](/allotrop3/four/wiki/Light) &raquo; SpotLight

A spot light defines a directional cone-shaped radiation of light to illuminate a specific area.

```javascript
new Four.SpotLight({ name, program*, path, uniforms, ambient, diffuse, specular, attenuation*, exponent*, cutoff*, intensity, location, direction })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `spot.light` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the light is used.
`path` | `string` | `light` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'f exponent', 'f cutoff', 'f intensity', 'vec3 location', 'vec3 direction']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | `hexadecimal` | `0x000000` | Specifies the ambient component of the light source.
`diffuse` | `hexadecimal` | `0xFFFFFF` | Specifies the diffuse component of the light source.
`specular` | `hexadecimal` | `0XFFFFFF` | Specifies the specular component of the light source.
`attenuation` | `vec3` | | Specifies the coefficient, linear and quadratic elements of the light source.
`exponent` | `number` | | Specifies the fade intensity of the illuminated boundary.
`cutoff` | `number` | | Specifies the cutoff angle between `0` and `90`.
`intensity` | `number` | `1` | Specifies the intensity of the light source.
`location` | `vec3` | `[0, 0, 0]` | Specifies the location of the light source.
`direction` | `vec3` | `[0, 0, 0]` | Specifies the position at which the light aimed.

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

## Shader usage

Below is the shader source code used to implement per-fragment spot lighting in the fragment shader. Note that spot lights are dependent on the [PointLight](/allotrop3/four/wiki/PointLight) implementation . Include the [PointLight](/allotrop3/four/wiki/PointLight) shader usage as part of the source code below.

```glsl

struct light
{
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
    vec3 attenuation;
    float intensity;
    vec3 location;
    int type;
};

uniform light u_light;

varying vec3 v_position;
varying vec3 v_normal;

vec3 spotLight(vec3 base)
{
    vec3 normal = normalize(v_normal);
    vec3 direction = normalize(u_light.location - v_position);
    vec3 aim = normalize(u_light.direction);
    float angle = acos(dot(-direction, aim));
    float cutoff = radians(clamp(u_light.cutoff, 0.0, 90.0));

    if (angle < cutoff)
    {
        return
            pointLight(base) *
            pow(dot(-direction, aim), u_light.exponent) *
            u_light.intensity;
        }
        else
        {
            return vec3(0.0);
        }
    }
}
```