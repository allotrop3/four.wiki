## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).[Texture](/allotrop3/four/wiki/Texture).DataTexture

A data texture is a container of one or more images. It is, however specifically designed for General Purpose on the Graphics Processing Unit tasks, with a default component format of type `gl.FLOAT`.

```javascript
new Four.DataTexture({ name, image*, lod, width*, height*, length*, components, format, magnification, minification, S, T })
```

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