---
description: A macro that returns a list of files from a directory at bundle time.
---

# LBN\_LSDIR

#### `LBN_LSDIR`

`LBN_LSDIR` is a compile-time macro that returns an array of file paths from a specified directory. The result is generated during the bundling process and expanded directly into the output code.

This macro behaves similarly to `fs.readdirSync`, but runs at **bundle time**, meaning no file system access is required at runtime.

#### Parameters

* `directory` **(required)** — The directory to read files from.
* `includesubdir` **(optional, default: false)** — If `true`, subdirectories will also be included.
* `includextension` **(optional, default: false)** — If `true`, file extensions will be included in the result.

Example usage:

```lua
local files = LBN_LSDIR("Utilities")
```

During bundling, this might expand to something like:

```lua
local files = {
    "Utilities/Aim",
    "Utilities/Math",
    "Utilities/Vector"
}
```

Example including subdirectories:

```lua
local files = LBN_LSDIR("Utilities", true)
```

Example including file extensions:

```lua
local files = LBN_LSDIR("Utilities", true, true)
```

This macro is useful for automatically discovering modules, loading plugin systems, or building registries based on directory contents.
