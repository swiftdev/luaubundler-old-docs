---
description: A macro that returns metadata about a file at bundle time.
---

# LBN\_METADATA

`LBN_METADATA` is a compile-time macro that reads information about a file and expands it into a Luau table containing useful metadata. The information is gathered during the bundling process and embedded directly into the output script.

This allows you to inspect file properties such as its path, size, extension, and dependencies without performing any file system operations at runtime.

#### Parameters

* **path (required)** — The relative or absolute path of the file to retrieve metadata for.

#### Example usage

```
local data = LBN_METADATA("./utils/print.luau")
```

#### During bundling, this might expand to something like:

```
local data = {
	['AbsolutePath'] = 'C:\\Users\\swift\\Desktop\\projects\\node.js\\luaubundler\\example\\utils\\print.luau',
	['RelativePath'] = 'utils\\print.luau',
	['FileName'] = 'print.luau',
	['Extension'] = 'luau',
	['Size'] = 120,
	['LastModified'] = 'Tue Mar 31 2026 20:59:18 GMT+0100 (British Summer Time)',
	['Dependencies'] = {
		'utils/print'
	}
}
```

#### Returned fields

* **AbsolutePath** — The full absolute path of the file on disk.
* **RelativePath** — The file path relative to the project root.
* **FileName** — The name of the file including its extension.
* **Extension** — The file's extension.
* **Size** — The size of the file in bytes.
* **LastModified** — The timestamp of the last modification to the file.
* **Dependencies** — An array of modules that this file depends on.

#### Usage

This macro is useful for:

* Generating build metadata
* Debugging module dependencies
* Creating asset registries
* Tracking file information inside bundled projects

Because the data is generated at **bundle time**, the final program does not require any runtime file system access.
