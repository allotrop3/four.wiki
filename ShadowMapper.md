> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Structure](/allotrop3/four/wiki/Structure) &raquo; ShadowMapper

Coming soon...

```javascript
new Four.ShadowMapper({ name, program*, path, uniforms })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `camera` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) |  | Specifies the program in which the camera is used.
`path` | `string` | `camera` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `[]` | Specifies a collection of related uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).