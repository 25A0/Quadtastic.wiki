When the default save format is not useful to you, you can use the pre-defined
exporters to export your quad definitions to a different format.
Open 'File' -> 'Export as...' to see which export formats are available.

There are currently two exporters available by default:

- The **JSON** exporter produces output that looks something like this:
    ```json
    {
      "liquid": {"x":0, "y": 32, "w": 3, "h": 3},
      "lid": {"x":16, "y": 7, "w": 16, "h": 15},
      "base": {"x":16, "y": 27, "w": 16, "h": 8},
      "stand": {"x":32, "y": 32, "w": 16, "h": 16},
      "_META": {
        "image_path": "\/Users\/moritz\/Projects\/Quadtastic\/example\/res\/sheet.png",
        "version": "v0.5.3-49-g733f66f"
      },
      "bubbles": [
        {"x":2, "y": 18, "w": 5, "h": 5},
        {"x":1, "y": 25, "w": 3, "h": 4},
        {"x":10, "y": 18, "w": 5, "h": 3},
        {"x":7, "y": 24, "w": 7, "h": 6},
        {"x":3, "y": 8, "w": 5, "h": 4},
        {"x":10, "y": 11, "w": 4, "h": 3},
        {"x":7, "y": 3, "w": 6, "h": 4}
      ]
    }
    ```
 - The **XML** exporter produces output that looks something like this:
    ```xml
    <?xml encoding='UTF-8'?>
    <quad_definitions>
      <quad key="liquid", x="0", y="32", w="3", h="3" />
      <quad key="lid", x="16", y="7", w="16", h="15" />
      <quad key="base", x="16", y="27", w="16", h="8" />
      <quad key="stand", x="32", y="32", w="16", h="16" />
      <group key="_META">
        <string key="image_path">/Users/moritz/Projects/Quadtastic/example/res/sheet.png</string>
        <string key="version">v0.5.3-49-g733f66f</string>
      </group>
      <group key="bubbles">
        <quad key="1", x="2", y="18", w="5", h="5" />
        <quad key="2", x="1", y="25", w="3", h="4" />
        <quad key="3", x="10", y="18", w="5", h="3" />
        <quad key="4", x="7", y="24", w="7", h="6" />
        <quad key="5", x="3", y="8", w="5", h="4" />
        <quad key="6", x="10", y="11", w="4", h="3" />
        <quad key="7", x="7", y="3", w="6", h="4" />
      </group>
    </quad_definitions>
    ```

## Custom exporters

You can write your own exporter if the provided exporters don't fit your needs.

Choose 'File' -> 'Export as...' -> 'Manage exporters' to open the directory that
contains custom exporters. Any Lua module in this directory that qualifies as an
exporter will be listed in Quadtastic.

### Exporter structure

You can use the provided template (`exporter_template.lua`) to get started. Be
sure to uncomment the last line so that the module is actually recognized as an
exporter.

A valid exporter module must return a table that contains the following fields:

 - a string `name` that contains the name of the exporter,
 - a string 'ext' that contains the default file extension of the exported file, and
 - a function `export(write, project, info)` that exports the quad definitions.

There are also some optional fields you might find useful:

 - a function `can_export(project)` that you can use to define which projects
   can be exported by your exporter, and
 - a table `test_cases` that you can use if you want to test your exporter
   semi-automatically (see [Testing](#testing) below).

So, an exporter can look like this:

```lua
local exporter = {

  name = "Dummy format",

  ext = "txt",

  export = function(write, project, info)
    write("This does not actually export anything. What a disappointment!")
  end,

  -- optionally:
  can_export = function(project)
    return true -- This exporter can export all projects
  end,

  -- optionally:
  test_cases = {
    ["A simple test case"] = {
      -- input table
      {["a quad"] = {x = 4, y = 12, w = 8, h = 8}},
      -- expected output
      [[a quad: 4, 12, 8, 8]],
    },
  }

}

return exporter
```

The individual fields are explained in more detail below.

#### Name `name`

This is the name under which the exporter will be listed in Quadtastic.

Use a name that represents what kind of file this exporter produces. For
example, if this produces a sprite sheet in a format that can be used in game
engine X, then "X sprite sheet" would be a good name.

The name will be displayed in Quadtastic in the menu 'File' -> 'Export as...',
so your name should make sense if it is read as "Export as..." + your name.
Thus, "exporter for X sprite sheets" is a bad name since it would be displayed
as "Export as... exporter for X sprite sheets".

#### Extension `ext`

This is the default file extension that will be used when the user does not
specify one.

#### The `export` function

This is the function that exports the quad definitions in the way you want.

The function must have the signature `export(write, project, info)`. Here,
`write` is a function that accepts varargs that can be converted to string and
appends them to the output file. You can treat it like the `print(...)` function
in the standard library, with the exception that this function does not append
line breaks automatically. `project` is the table that contains the quads you
defined, as well as  the metatable under the '_META' key. You can ignore the
metatable if you don't need it. Finally, `info` is a table that contains
additional information that might be useful for the exporter. Currently it only
contains `filepath` -- the full path and filename of the file that the exported
quad definitions will be written to. It might be expanded in the future.

#### The `can_export` function

Not all export formats are as flexible as Lua tables. For example, JSON cannot
handle tables that have both, numeric and string keys.

In case your exporter cannot handle arbitrary projects, you can define a
function `can_export(project)` to check the project before it is passed to the
`export` function. This function should return `true` if your exporter is able
to process the project, and `false` otherwise.

If `false` is returned, a string can be returned as the second return value that
will be displayed as the reason why your exporter cannot handle the project. You
can use this to explain how users can alter their quad definitions so that they
can be exported.

### Testing

You should test your exporter (duh!), especially if you plan to share it with
others. When you run TODO, a few projects will be thrown at your
exporter to make sure that it does not crash when it encounters things like
empty projects, non-ASCII characters, tables with both numeric and string
keys and so on. When your exporter does not support certain projects by
design, you can check for those projects in `can_export`, and provide an
appropriate error message that helps the user understand why your exporter
does not support that.

You can use the table `test_cases` to provide additional test cases. Each table
entry should be a table. The first element of that table is the project to
be exported, and the second element is the string you expect your exporter
to produce for that project. If you omit the second element, the test will
merely check that the exporter does not crash when exporting your test
project.

## Sharing

If you think that your custom exporter could be useful for others, consider
adding it to the GitHub repo with a pull request.

