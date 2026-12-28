---
description: >-
  A compile-time constant that expands to the version of Luaubundler used to
  create the bundle.
---

# LBN\_VERSION

#### `LBN_VERSION`

`LBN_VERSION` is a compile-time constant that expands to the version of **Luaubundler** used to generate the current bundle.

The value is inserted during the bundling process and does not require any runtime computation.

Example usage:

```lua
print("Bundled with Luaubundler version:", LBN_VERSION)
```

During bundling, this might expand to something like:

```lua
print("Bundled with Luaubundler version:", "1.2.0")
```

This constant can be useful for debugging, reporting build information, or verifying compatibility between builds.
