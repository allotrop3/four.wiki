> ## [Entity](/allotrop3/four/wiki/Entity) &raquo; [Framebuffer](/allotrop3/four/wiki/Framebuffer) &raquo; DeferredFramebuffer

A deferred framebuffer is a user-created framebuffer object that can be used as the destination for rendering. Framebuffer objects require a color and, optionally, depth attachment to retain the rendered content.

```javascript
new Four.DeferredFramebuffer({ name, colorAttachment*, depthAttachment* })
```

Name | Type | Default | Description
--- | --- | --- | ---
`name` | _`string`_ | `deferred.framebuffer` | Specifies the entities friendly name.
`colorAttachment` | [_**`DataTexture`**_](/allotrop3/four/wiki/DataTexture) | | Specifies the framebuffer color attachment.
`depthAttachment` | [_**`Renderbuffer`**_](/allotrop3/four/wiki/Renderbuffer) | | Specifies the framebuffer depth attachment.

## Properties

> See inherited properties – [Entity](/allotrop3/four/wiki/Entity) and [Framebuffer](/allotrop3/four/wiki/Framebuffer).

**`buffer`** :`WebGLFramebuffer`

The framebuffer object used as the destination for rendering.

**`colorAttachment`** :[_**`DataTexture`**_](/allotrop3/four/wiki/DataTexture)

The framebuffer color attachment.

**`depthAttachment`** :[_**`Renderbuffer`**_](/allotrop3/four/wiki/Renderbuffer)

The framebuffer depth attachment.

## Methods

> See inherited methods – [Entity](/allotrop3/four/wiki/Entity) and [Framebuffer](/allotrop3/four/wiki/Framebuffer).