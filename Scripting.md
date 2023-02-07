All entities accept Lua scripts.

### Hook: On Draw / Per frame

For example, to move an entity forward when W is pressed:

```
if engine.isKeyPressed(87) then
z=z-1.0*2.5*deltaTime
end
```
