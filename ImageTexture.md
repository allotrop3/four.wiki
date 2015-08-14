## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).[Texture](/allotrop3/four/wiki/Texture).ImageTexture

A image texture is a container for images typically used to texture map mesh shapes.

```javascript
new Four.ImageTexture(name, image*, lod, components, format, magnification, minification, S, T, anisotropy)
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `texture` | Specifies the entities friendly name.
`image` | `Array` | | Specifies the default texture data.
`lod` | `number` | `0` | Specifies the level of detail.
`components` | `number` | `gl.RGBA` | Specifies the color format.
`format` | `number` | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | `number` | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | `number` | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.
`anisotropy` | `boolean|number` | `false` | Specifies the level of anisotropic filtering.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Texture](/allotrop3/four/wiki/Texture).

**`anisotropy`** :`boolean|number`
 
The level of anisotropic filtering to use to improve rendering quality of textures.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Texture](/allotrop3/four/wiki/Texture).