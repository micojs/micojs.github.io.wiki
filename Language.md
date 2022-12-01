MicoJS is a growing subset of JavaScript.

# Unsupported features

While the goal is to support as much of standard JS as possible, the priority is lower for features
that would be particularly inefficient on microcontrollers with limited memory.

An example of this is `for(v in obj)`. Object keys are stored as small raw buffers, but iterating
through them would require instantiating a proper string object. At the moment, each iteration of the
loop would instance a new object, which would be really slow.

Another example is that objects' sizes are currently fixed. Dynamically adding new properties to an
object would require relocating that object once it becomes full. Support will be added for this
in the future, but for now it is best to create objects with all of the necessary properties at
once. The same applies to arrays.

## Planned features

- `for (v in someObject)` - would be pretty inefficient. We do have `for (v of someArray)`, though.
- `import` use `"include /path/to/file.js";` instead.
- `class C { property = 1; }` - Use a constructor to define properties for now. Private properties currently not supported.
- `a = b ? c : d`
- `a = b?.c`

## Won't Do

- `try{ ... } catch(error){}` - shouldn't be needed, MCUs typically abort on exceptions.
- `async` and `await`, shouldn't be needed.
- coroutines - shouldn't be needed.
- Browser-compatible API (Math.*, console.*, Array.*, Object.*, etc.) - inefficient on MCUs.