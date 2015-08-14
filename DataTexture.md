## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).[Texture](/allotrop3/four/wiki/Texture).DataTexture

A data texture is a container for images designed for General Purpose on the Graphics Processing Unit tasks, with a default component format of type `gl.FLOAT`. Since texture images have to be completely filled to be considered valid, the image data is automatically filled with a `-1` null value per color channel per pixel.

```javascript
new Four.DataTexture({ name, image, lod, width*, height*, length, components, format, magnification, minification, S, T })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `data.texture` | Specifies the entities friendly name.
`image` | `Array` | `[]` | Specifies the default texture data.
`lod` | `number` | `0` | Specifies the level of detail.
`width` | `number` | | Specifies the width of the texture.
`height` | `number` | | Specifies the height of the texture.
`length` | `number` | `3` | Specifies the number of components for the given color format.
`components` | `number` | `gl.RGB` | Specifies the color format.
`format` | `number` | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | `number` | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | `number` | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | `number` | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Texture](/allotrop3/four/wiki/Texture).

**`width`** :`number`

The width of the texture.

**`height`** :`number`

The height of the texture.

**`length`** :`number`

The number of components for the given color format.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity), [Structure](/allotrop3/four/wiki/Structure) and [Texture](/allotrop3/four/wiki/Texture).