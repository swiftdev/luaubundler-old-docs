---
description: >-
  A macro that indicates whether the bundle is built in debug mode, allowing
  conditional debug-only code.
---

# LBN\_DEBUG

#### `LBN_DEBUG`

`LBN_DEBUG` is a build-time macro that indicates whether the current bundle is being built in **debug mode**. It expands to a boolean value that can be used to conditionally enable debugging logic during development.

This allows you to include debugging tools, logging, or development-only checks without affecting production builds.

For example:

```lua
if LBN_DEBUG then
    print("Debug mode enabled")
end
```

During a debug build, this might expand to:

```lua
if true then
    print("Debug mode enabled")
end
```

In a production build, it can expand to:

```lua
if false then
    print("Debug mode enabled")
end
```

Using `LBN_DEBUG` makes it easy to write code that behaves differently in development and production, while allowing bundlers or optimizers to remove unused debug code from the final output.
