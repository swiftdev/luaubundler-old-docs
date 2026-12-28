---
description: >-
  A compile-time constant that expands to the name of the current module being
  bundled.
---

# LBN\_MODULE\_NAME

#### `LBN_MODULE_NAME`

`LBN_MODULE_NAME` is a compile-time constant that expands to the name of the current module being processed by Luaubundler.

During the bundling process, this constant is replaced with the module’s resolved name, allowing your scripts to reference their own module identity without hardcoding it manually.

Example usage:

```lua
print("Module:", LBN_MODULE_NAME)
```

During bundling, this might expand to something like:

```lua
print("Module:", "PlayerController")
```

This constant can be useful for debugging, logging, or building systems that depend on module identification, such as registries or plugin loaders.
