## [Entity](/allotrop3/four/wiki/Entity).Program

```javascript
new Four.Program({ name*, vertexShader, fragmentShader })
```

A program is an object to which shader objects can be attached. This provides a mechanism to specify the shader objects that will be linked to create a program. It also provides a means for checking the compatibility of the shaders that will be used to create a program (for instance, checking the compatibility between a vertex shader and a fragment shader).