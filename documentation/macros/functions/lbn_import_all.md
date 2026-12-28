---
description: A macro that imports all Lua/Luau modules from a directory.
---

# LBN\_IMPORT\_ALL

#### `LBN_IMPORT_ALL`

`LBN_IMPORT_ALL` is a compile-time macro that imports every `.lua` or `.luau` module from a specified directory and returns them as a table.

Each module is automatically required and added to the resulting table, allowing you to load entire directories of modules without manually requiring each file.

#### Parameters

* `directory` **(required)** — Directory containing modules to import.

Example usage:

```lua
local modules = LBN_IMPORT_ALL("Modules")
```

If the directory contains:

```
Modules/
  Player.luau
  Enemy.luau
  Inventory.luau
```

During bundling, this might expand to something like:

```lua
local modules = {
    Player = require("Modules/Player"),
    Enemy = require("Modules/Enemy"),
    Inventory = require("Modules/Inventory")
}
```

This macro is particularly useful for systems that automatically register modules, such as plugin loaders, feature registries, or modular architectures.
