
## Quick start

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

## Tools

### ![](http://i.imgur.com/bzg7yki.png) Select and manipulate existing quads

 - Click on a quad with the left mouse button to select it. When you hover over
   a quad, it will be displayed with a rotating dashed outline to indicate that
   this quad will be selected when you click on it.

 - You can also drag a box around the quads you want to select, using the left
   mouse button.
   A blue highlight will indicate which quads will be selected when you release
   the left mouse button.

 - By default, the currently selected quads will be deselected when you select
   new quads. Hold <kbd>shift</kbd> to add to your existing selection instead
   of replacing it.

 - Selected quads are shown with a rotating dashed outline, and are highlighted
   in the quad list.

 - Drag with the left mouse button one or more _selected_ quads to move them
   around.

 - Resize one or more _selected_ quads by dragging form their edges with the
   left mouse button. This will resize all selected quads by the same number of
   pixels.

 - Hovering over an existing quad will show its name next to your mouse pointer.

### ![](http://i.imgur.com/5q2z1Sv.png) Create new quads

 - A white square indicates the pixel closest to your mouse pointer.

 - Drag the outline of the quad with the left mouse button.
   The current size of the new quad is displayed next to your mouse pointer.
   Release to create the quad. The newly created quad is selected and
   highlighted in the quad list.

 - Hovering over an existing quad will show its name next to your mouse pointer.

### ![](http://i.imgur.com/rWV1Pf6.png) Automatically create quads from opaque areas

This tool detects continuous opaque areas. Starting from the pixel under your
mouse pointer, it searches for horizontally or vertically adjacent opaque pixels.
Pixels are considered opaque if they have an alpha value that is not 0.

 - A white square indicates the pixel closest to your mouse pointer.

 - Hover over an opaque area of your sprite sheet. A rotating dashed outline
   will show the detected opaque area, and its size is displayed next to your
   mouse pointer.

 - Click on an opaque area with the left mouse button to create a quad with the
   outlined dimensions. The newly created quad is selected and
   highlighted in the quad list.

### ![](http://i.imgur.com/gJE7zv2.png) Automatically create quads by color

This tool detects continuous areas of the same color in a given rectangle, and
creates a quad for each of them. This is useful if your sprite sheet contains
a color palette.

 - A white square indicates the pixel closest to your mouse pointer.

 - Drag a rectangle using the left mouse button. A white line shows the outline
   of the dragged area. In addition to that, a dashed rotating outline is shown
   for each continuous area of the same color that was found in the dragged rectangle.
   The number of discovered areas in the dragged rectangle is shown next to your
   mouse cursor.
   Release the left mouse button to create the quads.

This tool works best if your color blobs are rectangular.

Keep in mind that lossy image compression (e.g. `jpg`) can alter colors. If this
tool detects different colors in areas you expected to have only a single color,
try using a lossless image format like `png`.

## Key bindings

|                         | Windows | macOS | Linux |
| ----------------------- |:-------:|:-----:|:-----:|
  Delete selected quad(s) |  <kbd>backspace</kbd>  |  <kbd>backspace</kbd>  |  <kbd>backspace</kbd>
  Rename selected quad    |  <kbd>F2</kbd>  |  <kbd>return</kbd>  |  <kbd>F2</kbd>
  Group selected quads    |  <kbd>ctrl+g</kbd>  |  <kbd>cmd+g</kbd>  |  <kbd>ctrl+g</kbd>
  Break up selected group |  <kbd>ctrl+shift+g</kbd>  |  <kbd>cmd+shift+g</kbd>  |  <kbd>ctrl+shift+g</kbd>
  Undo                    |  <kbd>ctrl+z</kbd>  |  <kbd>cmd+z</kbd>  |  <kbd>ctrl+z</kbd>
  Redo                    |  <kbd>ctrl+shift+z</kbd>  |  <kbd>cmd+shift+z</kbd>  |  <kbd>ctrl+shift+z</kbd>
  Open                    |  <kbd>ctrl+o</kbd>  |  <kbd>cmd+o</kbd>  |  <kbd>ctrl+o</kbd>
  Save                    |  <kbd>ctrl+s</kbd>  |  <kbd>cmd+s</kbd>  |  <kbd>ctrl+s</kbd>
  Save as                 |  <kbd>ctrl+shift+s</kbd>  |  <kbd>cmd+shift+s</kbd>  |  <kbd>ctrl+shift+s</kbd>
  New file                |  <kbd>ctrl+n</kbd>  |  <kbd>cmd+n</kbd>  |  <kbd>ctrl+n</kbd>
  Quit                    |  <kbd>alt+F4</kbd>  |  <kbd>cmd+q</kbd>  |  <kbd>ctrl+q</kbd>

 - When selecting quads in the editor, hold <kbd>shift</kbd> to add to the
   existing collection instead of replacing the selection.
 - When selecting quads in the quad list, hold <kbd>ctrl</kbd> to toggle
   the selection of the quad or group under the mouse pointer.
 - When selecting quads in the quad list, hold <kbd>shift</kbd> to create a
   range of quads in the current group.
