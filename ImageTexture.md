> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Texture](/allotrop3/four/wiki/Texture) &raquo; ImageTexture

A image texture is a container for images typically used to texture map meshes.

```javascript
new Four.ImageTexture(name, image*, lod, components, format, magnification, minification, S, T, anisotropy)
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `image.texture` | Specifies the entities friendly name.
`path` | `string` | | Specifies the relative path to the image file.
`lod` | `number` | `0` | Specifies the level of detail.
`components` | `number` | `gl.RGBA` | Specifies the color format.
`format` | `number` | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | `number` | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | `number` | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.
`anisotropy` | `boolean|number` | `false` | Specifies the level of anisotropic filtering.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).

**`image`** :`Image`

The texture image.

**`anisotropy`** :`boolean|number`
 
The level of anisotropic filtering.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).