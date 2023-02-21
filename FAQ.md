# Why are my sprites' colors wrong?

You probably forgot to reset the pen to zero:

```js
setPen(0);
image(R.sprite, x, y);
```

# How do I make sprites transparent?

Use PNG transparency and make sure you have transparency enabled:

```js
setTransparent(true);
image(R.sprite, x, y);
```

# How do I see my game's frame rate?

```js
render() {
    // your code here

    setPen(200);
    text(1000 / FRAMETIME | 0, 10, getHeight() - 16);
}
```

# How do I import a project?

Create a new project, then drag-and-drop the zip into the file list.

# `array.push()` doesn't work! Is this a bug?

No, this is not a bug. Arrays only have `array.length` and `array.indexOf()` at the moment.
Methods that modify the size of the array (`push`, `pop`, `slice`, etc) will not be implemented
since changing an array's size would be extremely expensive. 
When you create an array, specify the maximum size you'll need: `const arr = new Array(10);`

Similarly, strings only have `string.length` and `string.charCodeAt(index)`.