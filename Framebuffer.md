# [Entity](/allotrop3/four/wiki/Entity).Framebuffer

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

**`name`** :`string`

The entities` friendly name.

**`buffer `** :`null`

The framebuffer is set to `null` and thus references the default framebuffer as the destination for rendering.