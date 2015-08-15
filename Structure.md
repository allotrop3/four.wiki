## [Entity](/allotrop3/four/wiki/Entity).Structure

A structure, at a high-level, is a concept that groups a collection of related uniforms and their values. Alternatively, it is an abstraction layer to link client-side properties with their uniform counter-part, thereby simplifying the process of updating uniforms on the shader. Extensions, however, may introduce functionality bespoke to a particular concept.

```javascript
new Four.Structure({ name, program*, path, uniforms })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `shader` | Specifies the entities friendly name.
`program` | [_**`Program`**_](/allotrop3/four/wiki/Program) | | Specifies the program in which the uniforms should be located.
`path` | `string` | `undefined` | Specifies the shader `struct` path to the uniforms, if required.
`uniforms` | `Array` | `[]` | Specifies a collection of related uniform variables as is declared in the shader. The names imply the `u_` namespace is used as per the uniform variable naming convention. If the `struct` path is defined, the `u_` namespace is implied on the `path` instead.

## Classes

- [Camera](/allotrop3/four/wiki/Camera)
- [Light](/allotrop3/four/wiki/Light)
- [Material](/allotrop3/four/wiki/Material)

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`path`** :`string`

The shader `struct` path to the uniform, if required.

**`uniforms`** :`Array`

The collection of related uniforms.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`bind()`**

Bind the structure.



_`undefined`_ **`unbind()`**

Unbind the structure. This does not do anything by default, however is provided for those structures that dependent on unbinding functionality to extend.