---
description: >-
  A compile-time constant that expands to the total number of modules included
  in the bundle.
---

# LBN\_MODULE\_COUNT

#### `LBN_MODULE_COUNT`

`LBN_MODULE_COUNT` is a compile-time constant that expands to the total number of modules that were included during the bundling process.

This value is determined at bundle time and replaced directly in the generated code.

Example usage:

```lua
print("Total modules bundled:", LBN_MODULE_COUNT)
```

During bundling, this might expand to something like:

```lua
print("Total modules bundled:", 12)
```

This constant can be useful for debugging, analytics, or providing insight into the size and structure of a bundled project.
