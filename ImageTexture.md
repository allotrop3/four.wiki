> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Texture](/allotrop3/four/wiki/Texture) &raquo; ImageTexture

A image texture is a container for images typically used to texture map meshes.

```javascript
new Four.ImageTexture(name, image*, lod, components, format, magnification, minification, S, T, anisotropy)
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `image.texture` | Specifies the entities friendly name.
`path` | _`string`_ | | Specifies the relative path to the image file.
`lod` | _`number`_ | `0` | Specifies the level of detail.
`components` | _`number`_ | `gl.RGBA` | Specifies the color format.
`format` | _`number`_ | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | _`number`_ | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | _`number`_ | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | _`number`_ | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | _`number`_ | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.
`anisotropy` | _`boolean|number`_ | `false` | Specifies the level of anisotropic filtering.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).

**`image`** :`Image`

The texture image.

**`anisotropy`** :`boolean|number`
 
The level of anisotropic filtering.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).