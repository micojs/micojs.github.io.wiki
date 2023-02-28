Every MicoJS game should implement the following three functions:

```js
function init() {
  // initialize your variables here
}

function update(time) {
  // update the game's state here
}

function render() {
  // draw stuff here
}
```

- `init` is called once everything is loaded and ready to use. Resources and screen mode information might not be available before this point, so it is important to not use them before init is called.

- `update` is for updating game logic and physics. It can be called multiple times per frame, if frameskipping is necessary to keep up with the framerate specified with `setFPS`. It might also not be called at all, such as if the game is paused on systems that support pausing (32Blit). One must not draw anything (eg, using `image`, `rect` or `text`) here!

- `render` is only for drawing things to the screen. One must not update any game variables here.
