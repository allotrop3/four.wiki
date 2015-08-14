## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).Texture

A texture is a container of one or more images. 

```javascript
new Four.Texture({ name, image*, lod, width*, height*, length*, components, format, magnification, minification, S, T })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `texture` | Specifies the entities friendly name.
`image` | `Array` | | Specifies the default texture data.
`lod` | `number` | `0` | Specifies the level of detail.
`width` | `number` | | Specifies the width of the texture.
`height` | `number` | | Specifies the height of the texture.
`length` | `number` | | Specifies the number of components for the given color format.
`components` | `number` | `gl.RGBA` | Specifies the color format.
`format` | `number` | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | `number` | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | `number` | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.

## Classes

- [DataTexture](/allotrop3/four/wiki/DataTexture)
- [ImageTexture](/allotrop3/four/wiki/ImageTexture)

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

**`buffer`** :`WebGLTexture`
 
The texture buffer.
 
**`image`** :`Array|HTMLImageElement`
 
The default texture data.
 
**`lod`** :`number`
 
The level of detail.

**`components`** :`number`

The color format.

**`format`** :`number`

The data precision of the components.

**`magnification`** :`number`

The magnification sampling filter.

**`minification`** :`number`

The minification sampling filter.

**`S`** :`number`

The horizontal texture wrapping method.

**`T`** :`number`

The vertical texture wrapping method.

**`unit`** :`number`

The texture unit. This is automatically generated on instantiation of a texture object.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Structure](/allotrop3/four/wiki/Structure).

_`undefined`_ **`bind(sampler*)`**

Bind the texture.

Name | Type | Default | Description
---- | --- | --- | ---
`sampler ` | [_**`Uniform`**_](/allotrop3/four/wiki/Uniform) | | Specifies the sampler uniform to which to associate the texture for access in the shader.

_`undefined`_ **`unbind()`**

Unbind the texture.