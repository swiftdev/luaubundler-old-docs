---
description: >-
  A compile-time constant that expands to the time it took to complete the
  bundling process.
---

# LBN\_TIME

#### `LBN_TIME`

`LBN_TIME` is a compile-time constant that expands to the total time, in **milliseconds**, it took for Luaubundler to complete the bundling process.

The value is calculated when the bundle is generated and replaced directly in the output code, meaning it introduces no runtime overhead.

Example usage:

```lua
print("Bundling completed in", LBN_TIME, "ms")
```

During bundling, this might expand to something like:

```lua
print("Bundling completed in", 184, "ms")
```

This constant is useful for debugging, performance tracking, or displaying build information in logs.
