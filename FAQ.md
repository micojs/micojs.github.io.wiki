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

# How do I import a project?

Create a new project, then drag-and-drop the zip into the file list.

