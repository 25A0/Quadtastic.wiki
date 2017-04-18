
 - Load an image either by dragging the image into the app's window, or via the
   menu: "Image" -> "Open Image..."
 - Define new quads by dragging rectangles on your spritesheet, using the "Create" tool
 - Name your quads to make it easier to access them
 - Select, move and resize existing quads using the "Select" tool
 - Create groups of quads to organize them hierarchically
 - When you're done, export or save the generated quads. This will produce a
   quadfile; a `.lua` file containing the generated quads.
   It looks something like this:

```lua
  return {
    head = {x = 3, y = 3, w = 16, h = 16},
    torso = {x = 2, y = 22, w = 16, h = 32},
    legs = {x = 3, y = 58, w = 16, h = 16},
  }
```

 - As you expand your spritesheet, you can re-open this quadfile in Quadtastic
   to add or modify quads
 - Enable ![Turbo-Workflow](http://imgur.com/uYNOhGl.gif) to reload the
   spritesheet whenever it changes on disk, and to re-export the quads whenever
   you change them

