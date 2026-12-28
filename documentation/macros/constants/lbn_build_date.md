---
description: A compile-time constant that expands to the build date and time of the bundle.
---

# LBN\_BUILD\_DATE

#### `LBN_BUILD_DATE`

`LBN_BUILD_DATE` is a compile-time constant that expands to the exact date and time when the bundle was created. The value is formatted as **`DD/MM/YYYY HH:mm:SS`**.

Because the constant is replaced during the bundling process, it introduces no runtime overhead and allows build information to be embedded directly into your Luau scripts.

Example usage:

```lua
print("Build date:", LBN_BUILD_DATE)
```

During bundling, this might expand to something like:

```lua
print("Build date:", "16/03/2026 21:34:12")
```

This constant is useful for logging, debugging, version tracking, or displaying build metadata within your application.
