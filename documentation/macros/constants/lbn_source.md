---
description: >-
  A compile-time constant that expands to the absolute file path of the module
  currently being processed.
---

# LBN\_SOURCE

#### `LBN_SOURCE`

`LBN_SOURCE` is a compile-time constant that expands to the **absolute file path on disk** of the module currently being processed by Luaubundler.

This allows scripts to access their original source location without manually specifying file paths.

Example usage:

```lua
print("Source file:", LBN_SOURCE)
```

During bundling, this might expand to something like:

```lua
print("Source file:", "C:/projects/game/src/Player.luau")
```

This constant is useful for debugging, logging, and development tooling that needs access to source file information.
