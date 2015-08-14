## [Entity](/allotrop3/four/wiki/Entity).[Structure](/allotrop3/four/wiki/Structure).Texture

A light source to globally illuminate the scene.

```javascript
new Four.Texture({ name, image*, lod, components, format, magnification, minification, S, T })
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
