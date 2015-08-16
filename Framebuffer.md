> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; Framebuffer

A framebuffer is a collection of buffers that can be used as the destination for rendering. There are two kinds of framebuffers: the default framebuffer, which refers to the canvas element, and user-created framebuffers called framebuffer objects - see [DeferredFramebuffer](/allotrop3/four/wiki/DeferredFramebuffer).

```javascript
new Four.Framebuffer({ name })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `attribute` | Specifies the entities friendly name.

## Classes

- [DeferredFramebuffer](/allotrop3/four/wiki/DeferredFramebuffer)

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity).

**`buffer `** :`null`

The framebuffer is set to `null` and thus references the default framebuffer as the destination for rendering.

## Methods

> See inherited methods - [Entity](/allotrop3/four/wiki/Entity).

_`undefined`_ **`bind(flush)`**

Bind the framebuffer as the destination for rendering until it is deleted or another framebuffer is bound.

Name | Type | Default | Description
--- | --- | --- | ---
`flush ` | `boolean ` | `true` | Specifies the whether to flush the contents of the active framebuffer. The initial value is set to `true`.



_`undefined`_ **`unbind()`**

Restore the default framebuffer as the destination for rendering.



_`undefined`_ **`flush()`**

Flush the contents of the active framebuffer.



_`undefined|Error`_ **`check()`**

Validates the compile status of the active framebuffer.