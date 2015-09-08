> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Renderbuffer

A renderbuffer is a data storage object containing a single image of a renderable internal format.

```javascript
new Four.Renderbuffer({ name, width*, height* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `renderbuffer` | Specifies the entities friendly name.
`width`	| _`number`_ | | Specifies the width of the renderbuffer.
`height` | _`number`_ | | Specifies the height of the renderbuffer.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`buffer`** :`WebGLRenderbuffer`

The renderbuffer object.

**`width `** :`number`

The width of the renderbuffer.

**`height `** :`number`

The height of the renderbuffer.

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`bind()`**

Bind the renderbuffer.



_`undefined`_ **`unbind()`**

Unbind the renderbuffer.