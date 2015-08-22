> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; [Light](/allotrop3/four/wiki/Light) &raquo; PointLight

A point light radiates light in all directions from the given location, however has a limited reach.

```javascript
new Four.PointLight({ name, program*, path, uniforms, ambient, diffuse, specular, attenuation*, intensity, location })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `point.light` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the light is used.
`path` | `string` | `light` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `['vec3 ambient', 'vec3 diffuse', 'vec3 specular', 'vec3 fade', 'f intensity', 'vec3 location']` | Specifies the uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.
`ambient` | `hexadecimal` | `0x000000` | Specifies the ambient component of the light source.
`diffuse` | `hexadecimal` | `0xFFFFFF` | Specifies the diffuse component of the light source.
`specular` | `hexadecimal` | `0XFFFFFF` | Specifies the specular component of the light source.
`attenuation` | `vec3` | | Specifies the coefficient, linear and quadratic elements of the light source.
`intensity` | `number` | `1` | Specifies the intensity of the light source.
`location` | `vec3` | `[0, 0, 0]` | Specifies the location of the light source.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).

**`attenuation`** :`vec3`

The coefficient, linear and quadratic elements of the light source.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Light](/allotrop3/four/wiki/Light).

## Shader usage

Below is the shader source code used to implement per-fragment point lighting in the fragment shader. Note that point lights are dependent on the existence of a material instance. Be sure to include this in the shader source code below – see [Material](/allotrop3/four/wiki/Material).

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

uniform material u_material;
uniform light u_light;

varying vec3 v_position;
varying vec3 v_normal;

vec3 pointLight(vec3 base)
{
    vec3 normal = normalize(v_normal);
    vec3 direction = normalize(u_light.location - v_position);
    float weight = max(dot(direction, normal), 0.0);
    vec3 color = vec3(0.0);
    float range = length(direction);
    float attenuation = 1.0 / (
        u_light.attenuation.x +
        u_light.attenuation.y * range +
        u_light.attenuation.z * pow(range, 2.0)
    );
    vec3 ambient = u_light.ambient * u_material.ambient;
    vec3 diffuse = u_light.intensity * u_light.diffuse *
        (u_material.diffuse + base) * weight;
    vec3 specular = vec3(0.0);
    
    // Phong material
    if (u_material.type == 1)
    {
        if (weight > 0.0)
        {
            specular = u_light.specular * u_material.specular *
                pow(max(dot(reflect(-direction, normal), normalize(-v_position)), 0.0), u_material.shininess);
        }
    }
    return (ambient + diffuse + specular) * attenuation;
}
```
