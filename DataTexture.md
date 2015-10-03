> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Texture](/allotrop3/four/wiki/Texture) &raquo; DataTexture

A data texture is a container for images designed for General Purpose on the Graphics Processing Unit tasks, with a default component format of type `gl.FLOAT`. Since textures have to be completely filled to be considered valid, the image data is automatically filled with a `-1` null value per color channel per pixel.

```javascript
new Four.DataTexture({ name, image, lod, width*, height*, length, components, format, magnification, minification, S, T })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `data.texture` | Specifies the entities friendly name.
`image` | _`Array`_ | `[]` | Specifies the default texture data.
`lod` | _`number`_ | `0` | Specifies the level of detail.
`width` | _`number`_ | | Specifies the width of the texture.
`height` | _`number`_ | | Specifies the height of the texture.
`length` | _`number`_ | `4` | Specifies the number of components for the given color format.
`components` | _`number`_ | `gl.RGBA` | Specifies the color format.
`format` | _`number`_ | `gl.UNSIGNED_BYTE` | Specifies the data precision of the components.
`magnification` | _`number`_ | `gl.NEAREST` | Specifies the magnification sampling filter.
`minification` | _`number`_ | `gl.NEAREST` | Specifies the minification sampling filter.
`S` | _`number`_ | `gl.CLAMP_TO_EDGE` | Specifies the horizontal texture wrapping method.
`T` | _`number`_ | `gl.CLAMP_TO_EDGE` | Specifies the vertical texture wrapping method.

## Properties

> See inherited properties - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).

**`image`** :`Array`

The default texture data.

**`width`** :`number`

The width of the texture.

**`height`** :`number`

The height of the texture.

**`length`** :`number`

The number of components for the given color format.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity) and [Texture](/allotrop3/four/wiki/Texture).