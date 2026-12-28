---
description: Build-time functions that generate code or data during the bundling process.
---

# Functions

The **Functions** section documents the built-in Luaubundler functions that run during the **bundling process**.

Unlike constants, which simply expand to values, these functions **perform operations at build time** and replace themselves with generated Luau code in the final bundle.

This allows you to perform tasks such as:

* Reading directories
* Loading JSON files
* Importing modules automatically

Because these functions execute during bundling, the resulting code contains **no runtime file system access or additional overhead**.

Each function has its own documentation page describing its parameters, behavior, and examples.
